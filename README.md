# DEPOSITUM

Back-office library for term-deposit (certificate-of-deposit / fixed-deposit)
servicing on Software AG **Natural / ADABAS** (NaturalONE 9.x, Natural 8.2.x
on z/OS and Linux LUW). The library implements the daily life-cycle of a
term deposit:

  * deposit booking and amendment
  * day-count fraction calculation (ACT/360, ACT/365F, 30E/360, ACT/ACT-ISDA)
  * simple and compound interest accrual
  * early-withdrawal penalty assessment
  * maturity processing (auto-rollover, payout, partial withdrawal)
  * multi-currency revaluation against the daily ECB fix
  * tax withholding and cross-border information reporting (CRS / FATCA flags)
  * general-ledger posting to the bank's core posting engine
  * tamper-evident audit trail (chained SHA-1 hash)

The code targets a typical universal-bank treasury back-office and is in
production at three regional savings banks (release tag `R12.4.0`,
2026-02-14). It is **not** a calculator front-end; it is the authoritative
balance-of-record for the deposit portfolio and feeds the nightly GL
extract.

## Module map

| Subprogram | Purpose                                         |
|------------|-------------------------------------------------|
| DAYCNT     | Day-count fraction (ISDA & EBF conventions)     |
| INTRSTC    | Interest amount (simple / compound, periodic)   |
| ACCRUAL    | Daily accrual journal generation                |
| PENALTY    | Early-withdrawal penalty assessment             |
| ROLLOVR    | Maturity rollover with current-rate refresh    |
| FXCONV     | Currency conversion against ECB reference fix   |
| TAXWHLD    | Withholding tax (resident / non-resident)       |
| DATEADD    | Calendar arithmetic, month-end conventions      |
| ROUND      | Banker's rounding to currency minor unit        |
| POSTGL     | Outbound posting to GL (CALLNAT to GLPOST)      |
| AUDITLG    | Tamper-evident audit log writer                 |
| AUTHCHK    | Operator authorization (RBAC against NSC)       |
| RATELKP    | Rate-sheet lookup with effective-date binding   |

## Programs (batch)

| Program  | Job step      | Description                               |
|----------|---------------|-------------------------------------------|
| ACRBATCH | NIGHTLY.S010  | Portfolio daily accrual                   |
| MATPROC  | NIGHTLY.S020  | Maturity & rollover processing            |
| EWDRAW   | ONLINE        | Early-withdrawal teller back-end          |

## Data files (ADABAS)

| DDM      | DBID/FNR | Records (prod) |
|----------|----------|----------------|
| DEPOSIT  | 12 / 071 | ~ 4.2 M        |
| DEPHIST  | 12 / 072 | ~ 110 M        |
| CUSTOMER | 11 / 015 | ~ 3.1 M        |
| RATESHT  | 12 / 080 | ~ 18 K         |
| FXRATE   | 12 / 081 | ~ 90 K         |

## Build / install

The Natural objects are catalogued with `SYSMAIN` from `LIBRARY/`. JCL
templates for the nightly cycle live in `LIBRARY/JCL/`. The unit tests
in `TEST/` use the NaturalONE test runner (`NUTH`).

## Contact

Treasury Operations IT, ext. 4471.
