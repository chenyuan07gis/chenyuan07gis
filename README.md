### Corey

Security research and manual code review, mostly around authorization boundaries, multi-tenant isolation, and request parsing bugs in Go, Python, Java, and Solidity backends.

#### Public Advisories & Fixes

| Date | Project | Summary | Reference |
| :--- | :--- | :--- | :--- |
| 2026-12 | [TencentBlueKing/bk-bscp][bscp] | Cross-project KV configuration read via project-key precedence mismatch in feed-server, fixed in v2.5.38 | [GHSA-7vjx-v5vm-x493][bscp-ghsa], High |
| 2026-12 | [jumpserver/jumpserver][jms] | Shared public Playbook ownership overwrite via missing object-level check on collection bulk update | [jumpserver#18412][jms-pr] |

Additional confirmed reports are added after upstream releases ship.

[bscp]: https://github.com/TencentBlueKing/bk-bscp
[bscp-ghsa]: https://github.com/TencentBlueKing/bk-bscp/security/advisories/GHSA-7vjx-v5vm-x493
[jms]: https://github.com/jumpserver/jumpserver
[jms-pr]: https://github.com/jumpserver/jumpserver/pull/18412#issuecomment-7689073027
