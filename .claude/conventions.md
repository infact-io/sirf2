# Standard Industry Reporting Format — Schema Conventions

This reference captures the domain conventions for the Standard Industry Reporting Format (SIRF), an industry standard for consumer credit data reporting. Apply these conventions when changing the schema, validating instances, generating sample data, or writing documentation.

## Field Naming

- **camelCase** throughout, no exceptions.
- Prefer descriptive, self-documenting names (e.g. `currentBalance` not `bal`, `reportingStartDate` not `startDt`).
- Boolean fields should read naturally as questions: `isJointAccount`, `hasArrangement`.
- Array fields should be plural: `flags`, `addresses`, `accounts`.

## Data Types

### Dates

- All dates are strings in **strict ISO 8601 format: `YYYY-MM-DD`** with zero-padding.
- JSON Schema `format: "date"` should be applied to all date fields.
- The regex pattern `^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$` should be used as a belt-and-braces validation alongside `format`.
- Non-zero-padded dates like `2023-2-15` are non-conforming and should be flagged during validation.

### Monetary Amounts

- Represented as JSON integers in whole pounds (not strings, not decimals). Values are rounded to the nearest pound (e.g. £498.75 → `499`).
- Currency is always GBP — no currency field is needed.
- Use `type: "integer"` with `minimum: 0` for all monetary amounts except `currentBalance` and `previousStatementBalance`, which may be negative. The schema enforces whole numbers, so decimal values are schema errors.

### Rates

- Represented as JSON numbers written as percentages (e.g. `22.9` for 22.9%), minimum 0, at most 2 decimal places.
- Don't use `multipleOf: 0.01` to limit decimal places: floating-point division makes validators reject valid values such as `19.99`. The file validator checks decimal places instead.

### Identifiers

- String type.
- `accountId` and `customerId`: alphanumeric and hyphens, mixed case permitted. Pattern: `^[A-Za-z0-9-]+$`.
- `portfolioId`: **lowercase only**, kebab-case. Must be prefixed with the reporting institution's slug, e.g. `farringdon-mortgages`, `farringdon-unsecured`. Pattern: `^[a-z0-9-]+$`. This naming convention provides collision-avoidance without a separate registry — the institution prefix makes each ID globally unambiguous. Consumers should treat `portfolioId` as unique within a reporter context; the institution prefix is a human-readable namespace, not a guarantee of global uniqueness in isolation.

### Enumerations

- **String enums** using PascalCase values (e.g. `"UnsecuredLoan"`, `"UpToDate"`, `"Monthly"`).
- Defined inline in the schema using `enum` arrays.
- When a new field looks like it could be an enum (small set of known values, categorical), propose enum values and ask the user to confirm or extend the list.
- Flag `type` values use the same PascalCase string enum convention.

## Structural Conventions

### Person

- Fields: `customerId`, `title`, `firstName`, `middleName`, `lastName`, `suffix`, `dob`, `email`, `phone`.
- `customerId`, `title`, `middleName`, `suffix`, `email`, and `phone` are optional.
- `customerId` — optional string. The lender's own identifier for the customer, the same across all of that customer's accounts with the lender. Same pattern as `accountId`: `^[A-Za-z0-9-]+$`.
- `firstName`, `lastName`, `dob` are required.
- `firstName` and `lastName` must each be at least 2 characters.
- `title` enum values: to be confirmed, but likely `"Mr"`, `"Mrs"`, `"Ms"`, `"Miss"`, `"Mx"`, `"Dr"`.
- `email` — optional string. Pattern: `^[^@\s]+@[^@\s]+\.[^@\s]+$`.
- `phone` — optional string. E.164 format, UK country code 44, digits only (no leading `+`). Pattern: `^44\d{10}$`.

### Address

The address uses a simplified flat structure. `line1` is required. `postalCode` is required for GB addresses and optional for other countries. All other fields are optional.

**Field set:**

- `subBuilding` — e.g. "Flat 3", "Unit B" (optional)
- `buildingName` — e.g. "Rose Cottage", "Acacia House" (optional)
- `buildingNumber` — e.g. "5", "5A" (optional, string to handle alphanumeric values)
- `line1` — primary street address line, e.g. "Main Street" (required)
- `line2` — secondary address line, locality or district (optional)
- `city` — town or city, e.g. "Nottingham" (optional)
- `postalCode` — postal code. For GB addresses: a UK postcode, required. For other countries: optional, not checked against any pattern.
- `deliveryPoint` — Royal Mail Unique Delivery Point Reference Number, 8-digit numeric string (optional). GB addresses only: not allowed when `countryCode` is anything other than `GB`.
- `countryCode` — the code for the country in ISO 3166-1 alpha-2 format, e.g. "GB" (optional). Omitting it means `GB`. Pattern: `^[A-Z]{2}$` (any two upper-case letters; the schema does not check the code against the ISO list).

**Postal code pattern:** `^[A-Z]{1,2}\d[A-Z\d]?\s\d[A-Z]{2}$` (covers all UK postcode formats). Applies to GB addresses only (`countryCode` is `GB` or omitted). The internal space is **required** — postcodes without a space are non-conforming.

**Delivery point pattern:** `^\d{8}$`.

### Report Metadata

- Carried in a file-level Header record (first line of every JSONL file), not repeated on each account record.
- Fields: `sirfVersion`, `createdDate`, `reportingStartDate`, `reportingEndDate`, `portfolioId`, `recordCount`.
- `sirfVersion` — required, string, locked to the format version this file conforms to. Current value: `"2.0"`.
- `createdDate` — required, date. The date the file was created. Not compared with the reporting period dates or any other date.
- `recordCount` — required, positive integer (minimum 1), total number of account records in the file excluding the header. Empty files (zero account records) are not valid.
- A `recordType` discriminator field is present on all records: `"Header"` for the header, `"Account"` for account records.

### Delivery

- **Bulk:** a JSON Lines file — Header record on line 1, then one or more Account records, one compact JSON object per line.
- **Single record:** one Account record (no Header) sent as the body of an HTTP POST, for real-time reporting or for an individual correction. Validated against `$defs/accountRecord`. Carries `account.portfolioId`, since there is no Header to supply it.
- `account.portfolioId` is not used in JSON Lines files.
- HTTP POST examples use the path `/report`. Host name, authentication, and responses are not yet defined.

### Account Record Structure

- Each account record has exactly four top-level fields: `recordType` (`"Account"`), `person`, `address`, and `account`. All four are required.
- All account data fields listed below live inside the nested `account` object, never at the top level of the record.
- Schema definitions: `$defs/accountRecord` validates the whole line; `$defs/account` validates the nested `account` object and carries the conditional rules.

### Account Data

- `accountId` — required, string. Pattern: `^[A-Za-z0-9-]+$` (alphanumeric and hyphens, mixed case permitted).
- `portfolioId` — optional, string. Same pattern as the Header `portfolioId`: `^[a-z0-9-]+$`. Used only when the account record is sent on its own by HTTP POST. Omit in JSON Lines files, where the Header `portfolioId` applies to every account.
- `newAccountId` — optional, string. Same pattern as `accountId`. Provided when the accountId for this account has changed; processors should replace the previous accountId with this value.
- `accountType` — required, string enum. Values: `"BankAccount"`, `"BasicBankAccount"`, `"CurrentAccount"`, `"UnsecuredLoan"`, `"HirePurchase"`, `"Budget"`, `"CreditCard"`, `"ChargeCard"`, `"StoreCard"`, `"HouseholdGoodsRental"`, `"MailOrder"`, `"CreditSale"`, `"FixedTermDeferredPayment"`, `"VariableSubscription"`, `"FinancialLease"`, `"OperatingLease"`, `"ConsolidatedDebt"`, `"HighCostShortTerm"`, `"PersonalContractPurchase"`, `"Mortgage"`, `"ResidentialMortgage"`, `"FlexibleMortgage"`, `"BuyToLetMortgage"`, `"CurrentAccountOffsetMortgage"`, `"InvestmentOffsetMortgage"`, `"SharedOwnershipMortgage"`, `"SecondMortgage"`, `"EquityRelease"`, `"ContingentLiability"`, `"Water"`, `"Gas"`, `"Electricity"`, `"Oil"`, `"DualFuel"`, `"HouseInsurance"`, `"CarInsurance"`, `"LifeInsurance"`, `"HealthInsurance"`, `"PetInsurance"`, `"TravelInsurance"`, `"Mobile"`, `"FixedLine"`, `"Broadband"`, `"MultiCommunications"`, `"EntertainmentServices"`, `"HomeCredit"`, `"EducationLoan"`, `"PropertyRental"`, `"SocialHousingRental"`, `"MobileAirtime"`, `"PersonalContractHire"`, `"LogbookLoan"`, `"SalaryLoan"`, `"PremiumFinanceInsurance"`, `"PremiumFinanceNonInsurance"`, `"BridgingLoan"`, `"MultiProduct"`, `"CreditRehabilitationLoan"`.
- `status` — required, string enum. Values: `"Unclassified"`, `"Dormant"`, `"UpToDate"`, `"Delinquent1"`, `"Delinquent2"`, `"Delinquent3"`, `"Delinquent4"`, `"Delinquent5"`, `"Delinquent6"`, `"Defaulted"`. Delinquent1–6 represent months in arrears.
- `startDate` — optional, date.
- `closeDate` — optional, date. The date the account was closed. Omit if the account is still open.
- `defaultDate` — optional, date. The date the account defaulted. Applies only when `status` is `"Defaulted"`. Must be on or after `startDate` when both are present; JSON Schema can't compare dates, so the file validator checks it.
- `defaultSatisfactionDate` — optional, date. The date the default was satisfied. Applies only when `status` is `"Defaulted"`. Must be on or after `startDate` when both are present; JSON Schema can't compare dates, so the file validator checks it.
- `originalDefaultBalance` — optional, monetary amount. The original default balance. Applies only when `status` is `"Defaulted"`.
- `daysPastDue` — optional, non-negative integer. Required when status is `Delinquent1` through `Delinquent6`.
- `expectedPayment` — optional, monetary amount.
- `paymentMade` — optional, monetary amount (minimum 0). Amount paid in the most recent payment period, matching `paymentFrequency`.
- `interest` — optional, monetary amount. The interest on the loan.
- `apr` — optional, rate. Annual percentage rate (e.g. `22.9` for 22.9%).
- `aprEndDate` — optional, date. The date the current `apr` stops applying. Only allowed when `apr` is present (`dependentRequired`).
- `repaymentPeriod` — optional, positive integer. Represents the **total** number of repayment periods at origination (not remaining).
- `openingBalance` — optional, monetary amount. Balance at the time the account was opened.
- `currentBalance` — optional, monetary amount. May be negative (no minimum).
- `paymentFrequency` — optional, string enum. Values: `"Daily"`, `"Weekly"`, `"Fortnightly"`, `"Monthly"`, `"Quarterly"`, `"Annually"`, `"Irregular"`.
- `StoreCard` follows the same rules as `CreditCard` for every card field.
- `creditLimit` — required when `accountType` is `"CreditCard"`, `"StoreCard"`, `"ChargeCard"`, or `"Budget"`; omit for all other types. Monetary amount.
- `cashAdvances` — optional, monetary amount. Applies to `"CreditCard"`, `"StoreCard"`, `"ChargeCard"`, and `"Budget"` accounts only.
- `cashAdvancesCount` — optional, non-negative integer. Applies to `"CreditCard"`, `"StoreCard"`, `"ChargeCard"`, and `"Budget"` accounts only.
- `previousStatementBalance` — optional, monetary amount. Balance on the previous statement. May be negative (no minimum). Applies to `"CreditCard"`, `"StoreCard"`, `"ChargeCard"`, and `"Budget"` accounts only.
- `minimumPayment` — monetary amount. Required on `"CreditCard"` and `"StoreCard"`. Optional on `"ChargeCard"` and `"Budget"`. Prohibited on all other account types.
- `overdraft` — optional, monetary amount. Amount the account is overdrawn at the point of reporting. Applies to `"CurrentAccount"` and `"BankAccount"` accounts only.
- `isNonFinancialAssociation` — optional, boolean. Whether the account has a non-financial association. Omitting it means `false`.
- `flags` — optional, array of flag objects. Each flag type may appear at most once per account (JSON Schema can't enforce uniqueness by `type`, so the file validator checks it). Each flag object has:
  - `type` — required, string enum (values below).
  - `startDate` — optional, date. Date the flag started to apply (inclusive).
  - `endDate` — optional, date. Date the flag stopped applying (inclusive). Omit while the flag still applies. When both dates are present, `endDate` must be after `startDate` (strictly later; the same date is not allowed). JSON Schema can't compare dates, so the file validator checks it.
- Flag `type` values and descriptions:
  - `"Arrangement"` — Arrangement
  - `"Deceased"` — Deceased
  - `"PartialSettlement"` — Partial settlement
  - `"DebtManagement"` — Debt management programme
  - `"PaidByThirdParty"` — Debt has been paid by a third party
  - `"VoluntaryTermination"` — Account has been voluntarily terminated by the account holder
  - `"SoldToMember"` — Debt sold to an existing member
  - `"SoldToNonMember"` — Debt sold to a non-member
  - `"GoneAway"` — Gone away
  - `"Recourse"` — Debt is subject to recourse
  - `"UnderInvestigation"` — Under investigation
  - `"TransferredToCollection"` — Transferred to collection
  - `"UnenforceablePeriod"` — Unenforceable period
  - `"Repossession"` — Repossession
  - `"PaymentHolidayProduct"` — Payment holiday product
  - `"PaymentHoliday"` — Payment holiday
  - `"Judgement"` — Judgement
  - `"DebtArrangement"` — Debt arrangement
  - `"Insolvency"` — Insolvency
  - `"BreathingSpace"` — Breathing space
  - `"VoluntarySurrender"` — Voluntary surrender
  - `"ReducedRate"` — Reduced rate
  - `"ZeroInterest"` — Zero interest

## Source of Truth

This file is the sole source of truth for all business rules and constraints in SIRF. Schema field descriptions and documentation must only assert facts explicitly stated here or confirmed by the user. Never infer rules from domain knowledge, industry practice, or common sense — even when they seem obviously correct. If a constraint is not in this file, omit it and raise it as an open design question.

## JSON Schema Dialect

- **Draft 2020-12** (`$schema: "https://json-schema.org/draft/2020-12/schema"`).
- Use `$defs` for reusable components (person, address, report metadata).
- Prefer `$ref` to `$defs/...` for shared structures.
- Include `title` and `description` on the root schema and on `$defs` entries.
- Include `examples` arrays on every property, `$defs` entry, and the root schema object. Use realistic values drawn from the sample data conventions below.
- Use `additionalProperties: false` at each object level to catch unexpected fields early during development (this can be relaxed later for extensibility).

## Project File Layout

Schema files live in `schemas/`, sample data files live in `samples/`, documentation lives at the project root. The full list of files and what each must contain is in `.claude/CLAUDE.md`.

## Sample Data Conventions

- Synthetic data should use realistic but clearly fictional UK names, addresses, and postcodes.
- Account IDs should look plausible (alphanumeric, 5-8 chars).
- Portfolio IDs should follow the `{institution-slug}-{portfolio-slug}` lowercase kebab-case convention, e.g. `farringdon-mortgages`, `farringdon-unsecured`, `farringdon-credit-cards`.
- Dates should span a realistic range (reporting periods of ~1 month, account start dates in the recent past).
- Monetary values should be realistic for UK consumer credit (repayments £50-£500, balances £100-£10,000).
- JSONL output: one complete JSON object per line, no trailing comma, no array wrapper. Never wrap or split a record across lines, in files or in documentation examples.
- Single instance output: one complete, pretty-printed JSON object.
