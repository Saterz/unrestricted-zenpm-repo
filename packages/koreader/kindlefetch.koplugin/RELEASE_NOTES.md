# v0.10.2 · 2026-11-22

Community marketplace support for kindlefetch 0.10.2.

- Discover through KOReader App Store using the `koreader-plugin` GitHub topic, or install directly from `https://github.com/seshakiran/kindlefetch.koplugin`.
- README includes catalogue refresh, installation, restart, and Match with URL/update instructions.
- Stable folder and plugin identity avoid duplicate installations. Metadata is checked in CI before packaging.

Adds explicit metadata version tracking while retaining automatic BookOrbit login renewal. Older copies without a metadata version may need one explicit Reinstall/current-release selection after repository matching. BookOrbit server/account setup is optional.

Validation: plugin regression/syntax and package checks passed in CI. Fresh-install and previous-release/source-archive upgrade checks passed using App Store archive detection/extraction, directory resolution and version comparison from upstream commit `2a9577b414fc9da63606784c71a7f9b6098df73d` with filesystem/archive adapters. These are automated compatibility checks; this release has not been installed through the marketplace UI on physical hardware.

# v0.10.1 · 2026-11-21

## Automatic BookOrbit login renewal

Kindle Fetch now renews its saved native BookOrbit session about every six hours while KOReader is awake and connected, including when no upload is waiting. Startup, wake and network reconnection check whether renewal is due. Explicit BookOrbit imports can renew with standalone automatic uploads switched off.

- Saves rotated tokens using the existing private, atomic queue store; passwords are not stored.
- Retries temporary renewal connection/server failures with backoff instead of misreporting them as expired credentials.
- Adds **Login renewal: Automatic / Waiting for connection/retry / Sign in required** under **Settings → BookOrbit uploads**.
- Keeps upload/account operations serialized and leaves interrupted uploads held for review.

A session revoked by the server, or a reader left offline beyond the server’s refresh-token lifetime, still needs a fresh sign-in. This update does not turn on Wi-Fi or Tailscale and does not change server session-lifetime settings.

## Install

Extract **kindlefetch.koplugin.zip**, merge the included folder into `koreader/plugins/kindlefetch.koplugin/`, and fully restart KOReader. Existing accounts, library selection and upload jobs remain in KOReader’s settings directory. If your upload session is currently valid, no new sign-in is needed.

The existing BookOrbit dashboard-search patch continues to work without changes. PageScribe, DogEarBooks and Dictionary Audio are independent of this fix.

## Validation

Syntax, regression and package checks passed on Lua 5.1 and Lua 5.4. New tests cover idle renewal, saved token rotation, refresh-network errors, offline/wake handling, suspend during renewal, revoked-session pause, destination binding and resuming retained files after sign-in. Runtime renewal on the Viwoods remains a separate device check.
