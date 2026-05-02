# DEPOSITUM — Architecture Notes

## Layering

```
                 +-------------------------+
   teller UI --> | EWDRAW    (online NSP)  |
                 +-----------+-------------+
                             |
                 +-----------v-------------+   +------------------+
                 |  PENALTY / ACCRUAL /    |-->| POSTGL  --> FNGL |
                 |  ROLLOVR (CALLNATs)     |   +------------------+
                 +-----+----------+--------+
                       |          |
            +----------v---+   +--v---------+
            |  DAYCNT      |   | RATELKP    |
            |  INTRSTC     |   | FXCONV     |
            |  TAXWHLD     |   | DATEADD    |
            |  ROUND       |   | AUDITLG    |
            +--------------+   +------------+
                       \          /
                        \        /
                         v      v
                       ADABAS files
                  DEPOSIT, DEPHIST, RATESHT,
                  FXRATE, CUSTOMER, OPERATOR
```

## Transaction model

ADABAS unit of work is bracketed by `END OF TRANSACTION` (ET). Each
batch driver checkpoints every 100 records; online programs commit per
business operation. The audit chain is updated in the same ET as the
data change so that DEPHIST cannot diverge from DEPOSIT under a crash.

## Restart strategy

* `ACRBATCH` is idempotent on `#BUSINESS-DATE` because `ACCRUAL`
  short-circuits when `LAST-ACCR-DATE = #BUSINESS-DATE`. A re-run
  after a crash is therefore safe.
* `MATPROC` is also idempotent: a deposit that has rolled over has
  its `MATURITY-DATE` advanced past `#BUSINESS-DATE` and a deposit
  that matured has its `STATUS` flipped to `M`.
* Mid-job ABENDs leave the audit chain consistent because we update
  `#LAST-CHAIN-HASH` after `STORE HIST` succeeds.

## Currency precision

Internal computations carry full precision (`P11.4` for amounts,
`P3.5` for rates). Booking amounts are rounded by `ROUND` using the
currency's minor unit. Carrying the unrounded interest on the master
prevents systematic rounding drift on long-dated deposits.

## Day-count conventions

`DAYCNT` is the single source of truth. All callers must pass the
convention code from the `RATESHT` row, never hard-code one. The two
historical pitfalls (off-by-one on the start date, and incorrect
leap-year split for ACT/ACT-ISDA) are covered by `TESTACR`.

## Security

* Operator credentials are validated by `AUTHCHK` against the
  `OPERATOR` ADABAS file.
* The audit chain (`PREV-HASH` / `THIS-HASH`) makes silent
  modification of `DEPHIST` detectable by replaying the chain.
* PII (TIN, customer name) is not written to the audit narrative.

## External dependencies

* `GLPOST` (library `FNGL`) — GL posting facade, R8.x.
* `SHA1HEX`, `MD5HEX` — small CALLNAT shims around the
  ICSF/HASH-library on z/OS, OpenSSL on LUW.
