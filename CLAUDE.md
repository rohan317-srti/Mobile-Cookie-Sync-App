# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single static page (`index.html`) — a fake "DemoStore" e-commerce site — that serves as a **test harness for Securiti Cookie Consent Management (CCM)** and, more specifically, for syncing native mobile consent (MCM) into the WebView's CCM SDK. It is deployed as-is via **GitHub Pages** at `https://rohan317-srti.github.io/mobile-cookie-consent-sync/`. There is no build step, package manager, or test suite — editing `index.html` and pushing to `main` is the entire deploy pipeline.

`MOBILE_CONSENT_SYNC.md` is the authoritative design doc. Read it before changing consent logic — it documents the native Android (Kotlin) and iOS (Objective-C) counterparts that live in *separate* repos (`SecuritiMobileCookieSync`, `ConsentTestApp`) and are **not present here**. This repo is only the web side of that contract.

## How to run / test

- **Local:** open `index.html` directly, or serve it (`python3 -m http.server`) and visit with a `?subjectId=<uuid>` query param to exercise Layer 1.
- **Deploy:** commit to `main`; GitHub Pages publishes automatically.
- **Verify consent sync:** use Chrome DevTools / Safari Web Inspector inside the mobile app WebView and watch for the `[MCM-Sync]` console logs. The verification matrix at the bottom of `MOBILE_CONSENT_SYNC.md` lists the concrete scenarios.

## Architecture: the two-layer consent bridge

Native apps collect consent via the Securiti Mobile CMP SDK; this page loads the same tenant's CCM SDK in a WebView. Two independent mechanisms carry the native decision into the web SDK:

- **Layer 1 (durable, backend restore):** the native app appends `?subjectId=<uuid>` to the URL. In the CCM `beforeLoad` hook, `bareSdk.setUuid(uuid)` links the web session to the native subject so the backend auto-restores stored consent. `beforeLoad` fires *before* the SDK loader script runs, so the URL param is the only injection point available at that moment.
- **Layer 2 (immediate, JS bridge):** the native app calls `evaluateJavascript("window.onMobileConsentSync(<json>)")`. The handler calls `sdk.acceptAll()` or `sdk.rejectAll()` based on the pre-computed `allNonEssentialGranted` boolean in the payload.

### Ordering and timing invariants (do not break these)

- `window.SecuritiDataLayer` and the `beforeLoad` / `beforeRenderBanner` pushes **must** stay in the first `<head>` script, *before* the SDK loader `<script>`. The loader consumes these hooks at load time.
- `window.onMobileConsentSync` **queues** into `window._pendingMobileSync` if the SDK isn't ready, and a drain block replays it on `SecuritiSDK.onReady`. This race guard exists because Layer 2 can fire before the CDN script finishes; keep both halves in sync if you touch either.
- The native side **debounces ~300 ms** because accept-all emits one `onConsentChanged` per purpose; the web side must remain idempotent under repeated calls.
- The web side only reads `allNonEssentialGranted`; the per-purpose split (excluding `disableOptOut`/essential purposes) is computed natively. Don't reimplement that logic here.

### Mobile banner suppression

On mobile (`_isMobileView`: UA sniff OR `innerWidth <= 768`) the visual CCM banner is suppressed via `bareSdk.stopShowingBanner()` in `beforeLoad`, with `sdk.closeBanner()` in `beforeRenderBanner` as a race-condition safety net. The SDK still fully loads — only the UI is hidden, since consent is driven natively. The `@media (max-width: 768px)` CSS block hiding banner selectors is a belt-and-suspenders fallback, not the primary mechanism.

## Environment config (staging)

The SDK loader in `<head>` is wired to Securiti **dev/staging** (`cdn-dev-intg-9.securiti.xyz`, `data-securiti-staging-mode="true"`) with hard-coded `data-tenant-uuid` and `data-domain-uuid`. These values, the tenant/app IDs, and the GitHub Pages base URL are shared across the web page and both native repos — changing one means updating the others.

## Dummy content

The product grid, plus the ~20 `setCookie(...)` calls spanning all four CCM categories (Strictly Necessary / Functional / Analytics / Marketing), exist purely so the Securiti scanner and banner have realistic cookies to classify. The `.cmp-revoke-consent` "Manage Cookie Preferences" button is the SDK's standard consent-reopen trigger.
