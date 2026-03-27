# FNB Banking Platform

Architecture overview of the FNB legacy banking modernisation platform — seven repositories spanning COBOL mainframe systems, a Java gateway, Kafka event streaming, a React frontend, a Python notification service, and infrastructure-as-code.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Legacy Mainframe (COBOL)                        │
│                                                                         │
│  ┌─────────────────────────────┐   ┌─────────────────────────────────┐  │
│  │   legacy-accounts-cobol     │   │     legacy-loans-cobol          │  │
│  │   ACCTPROC · ACCTBAL        │   │     LOANPROC · LOANRATE         │  │
│  │   ACCTOPEN · ACCTVAL        │   │     LOANPYMT                    │  │
│  │                             │   │                                 │  │
│  │   ACCOUNT-NUMBER PIC 9(10)  │   │   LOAN-ACCOUNT-NUMBER PIC 9(10)│  │
│  └──────────────▲──────────────┘   └──────────────▲──────────────────┘  │
│                 │                                 │                     │
└─────────────────│─────────────────────────────────│─────────────────────┘
                  │  COBOL flat-file                 │  COBOL flat-file
                  │  bridge (dual-write)             │  bridge (dual-write)
                  │                                 │
┌─────────────────│─────────────────────────────────│─────────────────────┐
│                 │       Java Gateway (Spring Boot)│                     │
│  ┌──────────────┴─────────────────────────────────┴──────────────────┐  │
│  │                    banking-java-gateway                            │  │
│  │     AccountController · LoanController                            │  │
│  │     AccountCobolAdapter · LoanCobolAdapter                        │  │
│  │     @Size(min=10, max=10) · openapi.yaml maxLength: 10            │  │
│  └──────────┬──────────────────────────────────────┬─────────────────┘  │
│             │                                      │                    │
└─────────────│──────────────────────────────────────│────────────────────┘
              │ Avro events                          ▲ REST API
              ▼                                      │ /api/v1/accounts/{acctNo}
┌─────────────────────────────────┐   ┌──────────────┴──────────────────┐
│    Kafka Event Backbone         │   │     banking-web-ui              │
│                                 │   │     React / TypeScript          │
│    banking-kafka-schemas        │   │     maxLength={10}              │
│    AccountTransactionEvent      │   │     Zod .length(10)             │
│    LoanApplicationEvent         │   │     ACCOUNT_NUMBER_LENGTH = 10  │
│    BalanceInquiry                │   └─────────────────────────────────┘
│    LoanCalculationResult        │
│                                 │
└────────────┬────────────────────┘
             │ account.transactions
             │ loan.applications
             ▼
┌─────────────────────────────────┐   ┌─────────────────────────────────┐
│ banking-notifications-service   │   │   banking-infrastructure        │
│ Python · Pydantic               │   │   Terraform · Helm · Flyway     │
│ len(account_number) != 10       │   │   CHAR(10)                      │
│ ACCOUNT_NUMBER_LENGTH = 10      │   │   accountNumberLength: 10       │
└─────────────────────────────────┘   │   default = 10                  │
                                      └─────────────────────────────────┘
```

## Repositories

| Repository | Language | Role |
|---|---|---|
| [legacy-accounts-cobol](https://github.com/legacy-banking-app/legacy-accounts-cobol) | COBOL | Account master file processing — batch transactions, balance inquiries, account opening |
| [legacy-loans-cobol](https://github.com/legacy-banking-app/legacy-loans-cobol) | COBOL | Loan origination, payment calculation, amortisation schedules |
| [banking-kafka-schemas](https://github.com/legacy-banking-app/banking-kafka-schemas) | Avro/JSON | Canonical Avro and JSON schemas for all Kafka topics |
| [banking-java-gateway](https://github.com/legacy-banking-app/banking-java-gateway) | Java | Spring Boot gateway — REST API, COBOL bridge adapters, Kafka producers/consumers |
| [banking-web-ui](https://github.com/legacy-banking-app/banking-web-ui) | TypeScript | Customer-facing React web application |
| [banking-notifications-service](https://github.com/legacy-banking-app/banking-notifications-service) | Python | Kafka consumer microservice for email/SMS notifications |
| [banking-infrastructure](https://github.com/legacy-banking-app/banking-infrastructure) | HCL/SQL | Terraform, Helm charts, and Flyway database migrations |

## The Account Number Blast Radius

The account number field — `ACCOUNT-NUMBER PIC 9(10)` — is defined once in a COBOL copybook but referenced across **all seven repositories** in different languages and formats:

| Location | File | Constraint |
|---|---|---|
| COBOL copybook (source of truth) | `legacy-accounts-cobol/copybooks/ACCOUNT.CPY` | `PIC 9(10)` |
| COBOL copybook (cross-repo) | `legacy-loans-cobol/copybooks/LOAN.CPY` | `LOAN-ACCOUNT-NUMBER PIC 9(10)` |
| COBOL program (hardcoded!) | `legacy-accounts-cobol/programs/ACCTVAL.CBL` | `WS-ACCOUNT-NO PIC 9(10)` |
| Java adapter | `banking-java-gateway/.../AccountCobolAdapter.java` | `ACCOUNT_NUMBER_LEN = 10` |
| Java model | `banking-java-gateway/.../AccountTransaction.java` | `@Size(min=10, max=10)` |
| Java model | `banking-java-gateway/.../LoanApplication.java` | `@Size(min=10, max=10)` |
| OpenAPI spec | `banking-java-gateway/.../openapi.yaml` | `maxLength: 10` |
| Spring config | `banking-java-gateway/.../application.yml` | `number-length: 10` |
| Avro schema | `banking-kafka-schemas/avro/AccountTransactionEvent.avsc` | `accountNumber` (string) |
| TypeScript schema | `banking-web-ui/src/schemas/accountSchemas.ts` | `.length(10)` |
| TypeScript util | `banking-web-ui/src/utils/accountUtils.ts` | `ACCOUNT_NUMBER_LENGTH = 10` |
| React component | `banking-web-ui/src/components/TransactionForm.tsx` | `maxLength={10}` |
| React component | `banking-web-ui/src/components/AccountLookup.tsx` | `maxLength={10}` |
| Python model | `banking-notifications-service/app/models/account.py` | `len(v) != 10` |
| Python util | `banking-notifications-service/app/utils/account_utils.py` | `ACCOUNT_NUMBER_LENGTH = 10` |
| Python consumer | `banking-notifications-service/app/consumers/loan_consumer.py` | `len(account_number) != 10` |
| Terraform variable | `banking-infrastructure/terraform/variables.tf` | `default = 10` |
| Terraform module | `banking-infrastructure/terraform/modules/banking-rds/variables.tf` | `default = 10` |
| Helm values | `banking-infrastructure/helm/banking-java-gateway/values.yaml` | `accountNumberLength: 10` |
| Helm values | `banking-infrastructure/helm/banking-notifications-service/values.yaml` | `accountNumberLength: 10` |
| SQL migration | `banking-infrastructure/migrations/V1__init_schema.sql` | `CHAR(10)` |
| SQL migration | `banking-infrastructure/migrations/V2__add_loan_cache.sql` | `CHAR(10)` |

> **If someone changes `PIC 9(10)` to `PIC 9(12)` in `ACCOUNT.CPY`, how many files across how many repos need to be updated?**
