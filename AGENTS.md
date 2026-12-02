# Agent guidance

Follow the [shared engineering standards](https://github.com/hackelia-micrantha/.github/blob/main/docs/standards/README.md).

## Project-specific requirements

- Follow [README.md](README.md) and [modern/VALIDATION.md](modern/VALIDATION.md). Modern development belongs in `modern/` on `main`; preserve the legacy `master` archive and use `swift test --package-path modern`, not the legacy root package.
- Preserve deterministic host-authoritative gameplay and bounded nearby networking; simulator and portable tests do not substitute for the required two-physical-device qualification.
