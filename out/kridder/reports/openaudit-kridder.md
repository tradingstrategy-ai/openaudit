# OpenAudit Security Review — KRID

## Preface

| Field | Details |
|---|---|
| Contract Address | EQCzrzXy-CRTA6-A_WMgWaRjCu8xvS9SW7AhiwvavxLBfvHP |
| Contract Name | JettonMinter |
| Project Name | Kridder ($KRID) |
| Chain | TON Mainnet |
| Audit Date | 2026-08-03 |
| Audit Type | AI-assisted OpenAudit review |
| Auditor | OpenAudit |
| Total Supply | 1,000,000,000 KRID |
| Decimals | 9 |
| Mintable | False |
| Admin Address | Locked |
| Metadata Name | Kridder |
| Metadata Symbol | KRID |

---

# Executive Summary

This review analyzed the KRID TON Jetton implementation using automated security checks, contract source review, generated ABI inspection, deployment verification, and TON Jetton protocol compliance validation.

The reviewed implementation consists of:

- Jetton Minter contract
- Jetton Wallet contract
- TEP-74 compatible transfer flows
- Wallet discovery functions
- Burn handling
- Administrative governance controls
- Metadata management

Verified deployment state:

TOTAL_SUPPLY=1000000000000000000

MINTABLE=false

ADMIN_ADDRESS=EQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAM9c

No Critical, High, or Medium severity vulnerabilities were identified.

---

# Issues Found

| Severity | Finding | Status |
|---|---|---|
| None | No exploitable security issues identified | PASS |

---

# Security Review Summary

## Jetton Wallet Validation

PASS

Incoming transfers validate sender origin through Jetton wallet derivation and minter verification.

## Burn Validation

PASS

Burn notifications validate the originating Jetton wallet before reducing supply.

## Access Control

PASS

Administrative functions require proper authorization.

Reviewed:
- Change admin
- Claim admin
- Drop admin
- Change metadata
- Upgrade contract code

## Supply Integrity

PASS

Minting is disabled and the admin address is locked.

## Wallet Discovery

PASS

Wallet addresses are deterministically calculated using owner address, minter address, and wallet code.

---

# Testing Review

Reviewed test categories:

- Admin authorization tests
- Wallet transfer validation
- Burn handling
- Wallet discovery
- State initialization
- Bounce handling
- Protocol validation

---

# Final Assessment

The KRID Jetton deployment follows TON Jetton architecture and demonstrates appropriate security controls.

Verified:

- Fixed supply
- Minting disabled
- Admin permanently removed
- Transfer validation
- Burn protection
- Wallet integrity
- Access control protection

No Critical, High, or Medium vulnerabilities were identified.

---

# OpenAudit AI-assisted methodology

This report was generated using automated analysis pipelines combined with contract source review, ABI inspection, deployment verification, and TON Jetton security checks.
