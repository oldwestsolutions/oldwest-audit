# OldWest Audit & Transparency

Immutable audit logs and transparency reports for OldWest funding and governance.

## Purpose

Provide public accountability for:
- Treasury transactions
- Reward disbursements
- Donation flows
- Governance decisions
- Security audit results

## Reports

| Report | Frequency | Location |
|--------|-----------|----------|
| Treasury balance | Real-time | [oldwest.dev/transparency](https://oldwest.dev/transparency) |
| Monthly financial | Monthly | [reports/monthly/](reports/monthly/) |
| Reward disbursements | Weekly | [reports/rewards/](reports/rewards/) |
| Governance votes | Per vote | [reports/governance/](reports/governance/) |
| Security audits | Per audit | [reports/security/](reports/security/) |

## Audit Log Format

```json
{
  "id": "audit_abc123",
  "timestamp": "2026-07-09T12:00:00Z",
  "actor": "maintainer:alice-dev",
  "action": "reward.approved",
  "resource": "contribution:uuid",
  "details": {
    "amount": "0.05",
    "currency": "ETH",
    "recipient": "bob-builder"
  },
  "signature": "ed25519:..."
}
```

## Verification

Audit logs are:
1. Append-only in PostgreSQL
2. Hashed and signed daily
3. Published to this repository weekly
4. Verifiable via `scripts/verify-audit-log.sh`

## Contributing

Transparency report contributions welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).
