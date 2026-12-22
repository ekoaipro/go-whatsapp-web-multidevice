# GOWA Blast — Project foundation

## Product direction

GOWA Blast is a Windows 10 desktop application built on the GOWA WhatsApp multi-device backend. The UI is being rebranded and redesigned while preserving the existing API and WebSocket contracts.

## Repositories

- Desktop/backend: https://github.com/ekoaipro/go-whatsapp-web-multidevice
- Dashboard: https://github.com/ekoaipro/gowa-ui

## Delivery principles

- Keep the Go backend and WhatsApp protocol implementation intact unless a verified product requirement demands a change.
- Preserve Basic Auth, device scoping, `X-Device-Id`, `/app/info`, WebSocket authentication, and capability-gated features.
- Bind the desktop service to loopback only; never expose the local API on all network interfaces by default.
- Store databases and media in the user's application-data directory, not beside the installed executable.
- Produce a self-contained dashboard build for the backend's existing single-file UI delivery mechanism.
- Publish signed/checksummed Windows releases through GitHub Actions; verify update assets before installation.

## Planned milestones

1. **Foundation:** branch strategy, product identity, CI baseline, backend/UI integration contract.
2. **Dashboard redesign:** navigation, dashboard, account/device flows, messaging, Blast, settings, responsive states.
3. **Windows shell:** Wails host, managed backend lifecycle, local health checks, app-data paths.
4. **Release engineering:** Windows installer, versioned GitHub Releases, update verification and rollback-safe install.
5. **Hardening:** end-to-end tests, upgrade/data-preservation tests, signing and release checklist.

## Branch strategy

- `main`: stable releases.
- `develop`: integration branch.
- `feature/*`: isolated product work.
- `fix/*`: targeted corrections.

## Current implementation notes

The dashboard build must remain a single `dist/index.html`. Keep `HashRouter` and all existing API/authentication/device-scope behavior. Generated `dist/` output is produced by CI, not edited by hand.
