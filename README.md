# CE-Net Diary Capability Cell (Pure Blood 0.0.26) (`ce-diary-blood`)

- **Canonical URI:** `ce://diary`
- **License:** Dual-licensed under `MIT OR Apache-2.0`

## Overview

Pure Blood 0.0.26 cell:ce.diary@1.0.0 serving ce://diary with CE-SCOPE-20 capability auth, pure ce:// URI enforcement, and 10-family secret scrubbing.

## Security Guarantees

- **CE-SCOPE-20 Default-Deny:** Capability-gated access with pure `ce://` addressing and zero loopback router leaks.
- **4 Hardware Personal-Signature Passkey Locks:** `Pay`, `SignLegal`, `PermanentDelete`, and `ExternalSend` strictly route to `ce://approve`.
- **Zero Secrets:** Fail-closed 10-family secret scrubbing enforced.
