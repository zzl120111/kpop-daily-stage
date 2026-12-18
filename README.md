# K-POP DAILY · Stage

Stage is the integration and preview environment for the Next architecture. It mirrors the board repository's `v2/` assets and consumes the same versioned data contracts.

- Preview UI: `v2/index.html`
- Keep synthetic fixtures visibly labelled and isolated from production data.
- Validate mobile and desktop layouts, data decryption, generation assignment, empty/error states and chart interactions before promotion.
- Promote the exact tested commit to the production board; do not maintain a long-lived divergent implementation.

## Time-series preview
The Stage Next interface mirrors the board chart view and reads the same observation manifest. It displays empty states until real platform observations exist; no synthetic chart values are permitted.
