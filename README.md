# CIPP-API (WYRE fork)

This is WYRE Technology's fork of [CIPP-API](https://github.com/KelvinTegelaar/CIPP-API) — the Azure Functions backend for [CIPP](https://cipp.app/) (CyberDrain Improved Partner Portal), the open-source Microsoft 365 tenant management platform for MSPs.

WYRE runs CIPP for its own MSP operations at `cipp.wyretechnology.com`. This fork tracks upstream and carries WYRE-specific deployment configuration on top — currently a dedicated Azure Function App deployment workflow (`.github/workflows/`) for WYRE's own instance.

## Upstream docs

For everything about what CIPP does, how the API is structured (`CIPPHttpTrigger`, `CIPPOrchestrator`, `CIPPTimer`, etc.), and how to develop against it, see the [upstream CIPP-API repo](https://github.com/KelvinTegelaar/CIPP-API) and the [CIPP documentation site](https://docs.cipp.app/). This fork intentionally does not duplicate that documentation — only WYRE-specific deployment differences are noted here.

## Syncing with upstream

This fork should be kept current with `KelvinTegelaar/CIPP-API`'s `main` branch. Merge upstream regularly rather than accumulating drift, and keep WYRE-specific changes (deployment workflows, environment config) isolated from upstream application code to minimize merge conflicts.

## License

AGPL-3.0, inherited from upstream — see [`license.md`](license.md).
