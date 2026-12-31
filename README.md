# TECHNICAL SUMMARY

Ark Capital is a transaction monitoring and financial intelligence MVP
built to transform imperfect bank email notifications into structured
financial records, account level monitoring, statistical risk signals
and evidence based AI insights. It was developed for the Ark Capital
Stage Two Technical Engineering Assessment, whose central requirement is
to turn unstructured financial information into reliable, traceable and
actionable business intelligence.

The main engineering decision was to use deterministic programming
wherever a task can be performed reliably without a language model. CSV
handling, bank notification parsing, normalisation, validation,
transaction persistence, balance reconstruction, financial aggregation,
statistical screening and rule based alerts are implemented in PHP.
Gemini is used for tasks where language understanding and synthesis add
value, including natural language questions, contextual interpretation,
recommendations and narrative financial reports. This approach limits
unnecessary paid model calls, keeps core calculations reproducible and
reduces the risk of asking a generative model to invent or recalculate
financial facts.

The application is implemented as a PHP monolith in `index.php`, with a
relational database accessed through PDO. SQLite is supported as the
lightweight default, while environment based database configuration
supports deployment with MySQL or a compatible server database. The
interface uses HTML, CSS and JavaScript, Chart.js for financial
visualisations, Plus Jakarta Sans for interface typography, Space Mono
for numeric and metadata styling, and a cream, forest green and mint
palette for a modern fintech experience.

The system provides portfolio wide and company specific views, CSV based
bank notification ingestion, a searchable transaction register, company
and account profiles, configurable risk thresholds, statistical
analytics, a monitoring workflow, cash flow scenario projections, Gemini
powered intelligence and exportable PDF reports. The implementation is a
functional MVP for the assessment, not a claim of production readiness.
Financial data quality, evidence traceability, explainability and human
review remain central to its design.

> **Model configuration note:** The PHP source currently defaults
> `GEMINI_MODEL` to `gemini-3.5-flash-lite`. Set the desired supported
> model through the environment configuration and verify the exact model
> identifier against the provider's current API availability. Do not
> assume that a model is free or continuously available solely because
> it belongs to the Gemini Flash family.

## 1. System architecture and technology stack

### 1.1 Logical architecture

The application is organised into logical layers within a single PHP
entry point:

1.  **Presentation layer:** Dashboard, company profiles, transaction
    register, risk alerts, analytics, AI intelligence, settings and PDF
    export.
2.  **Application and access layer:** Routing, session authentication,
    role checks, CSRF validation, input validation, user facing errors
    and audit events.
3.  **Ingestion layer:** CSV upload, email body normalisation, bank
    format parsing, field extraction, account matching, duplicate checks
    and import result reporting.
4.  **Financial layer:** Posted transaction storage, running balance
    reconstruction, account and company metrics, and reported versus
    estimated balance comparison.
5.  **Risk and analytics layer:** Deterministic policy rules, outlier
    detection, rolling averages, period comparisons, negative cash flow
    screening, weekday behaviour, counterparty concentration and
    reconciliation checks.
6.  **Intelligence layer:** Evidence context construction, Gemini API
    orchestration, natural language questions, structured report
    generation, insight persistence and PDF export.
7.  **Persistence layer:** Relational tables for users, companies,
    accounts, ingestion batches, source emails, transactions, failed
    attempts, alerts, observations, AI insights and audit logs.

This is a logical separation of responsibilities, not a claim that each
layer is a separate deployable service. The current application is
intentionally a compact PHP monolith suitable for an assessment MVP.

### 1.2 Technology stack

  -----------------------------------------------------------------------
  Area                    Technology              Role
  ----------------------- ----------------------- -----------------------
  Server side             PHP 8.2+ recommended    Routing, business
                                                  logic, ingestion,
                                                  analytics and reporting

  Database access         PDO                     Parameterised SQL and
                                                  database abstraction

  Database                SQLite by default;      Persistent application
                          MySQL-compatible        data
                          configuration           

  Frontend                HTML5, CSS3, JavaScript Responsive application
                                                  interface

  Charts                  Chart.js                Cash flow, transaction
                                                  frequency and analytics
                                                  visualisations

  CSV ingestion           PHP CSV processing      Reads uploaded
                          (`fgetcsv`)             notification exports

  Email normalisation     PHP string handling and Normalises notification
                          DOM utilities where     content before parsing
                          applicable              

  Date handling           PHP date/time APIs      Parses dates and
                                                  normalises timestamps

  AI integration          Gemini API over         Natural language
                          HTTP/cURL               analysis and report
                                                  synthesis

  Configuration           `.env` values read by   Database credentials,
                          the application         model selection and
                          environment helper      operational settings

  PDF output              PHP report generation   Exportable financial
                          routines                intelligence reports
  -----------------------------------------------------------------------

The source is delivered as `index.php` to keep deployment
straightforward. It can be refactored into a Laravel application later,
separating routes, controllers, services, models, policies, migrations,
jobs and templates without changing the domain concepts.

### 1.3 Persistence model

The schema separates business entities so that the system can trace how
a source notification becomes a financial record and how a financial
record supports an alert or report.

  -----------------------------------------------------------------------
  Entity                              Purpose
  ----------------------------------- -----------------------------------
  `users`                             Authenticated users, roles and
                                      account status

  `companies`                         Portfolio companies and monitoring
                                      configuration

  `bank_accounts`                     Bank/account identifiers, opening
                                      balances and thresholds

  `ingestion_batches`                 Import-level processing status and
                                      counts

  `source_emails`                     Source notification content,
                                      normalised content and processing
                                      status

  `transactions`                      Accepted, posted transaction
                                      records

  `transaction_attempts`              Records for failed transaction
                                      notifications where applicable

  `risk_alerts`                       Persisted risk events and their
                                      workflow status

  `risk_alert_transactions`           Links between alerts and supporting
                                      transactions, where used by the
                                      schema

  `monitoring_observations`           Officer notes, observations and
                                      follow-up actions

  `ai_insights`                       Generated intelligence, model
                                      metadata, evidence references and
                                      context hash

  `audit_logs`                        Significant user and system
                                      activity
  -----------------------------------------------------------------------

The database schema is initialised by the application and includes
migration or compatibility logic for the existing database. The source
code should remain the authority for exact field definitions and
relationships.

## 2. Data ingestion and validation methodology

### 2.1 Why ingestion is a data engineering problem

Bank notifications are not a uniform transaction feed. They may
originate from different banks, use different subject lines and body
layouts, represent dates differently, label credits and debits
differently, or place a transaction reference in different locations.
Some notifications may be incomplete, duplicated, non-transactional or
report a failed attempt.

The ingestion workflow therefore follows an ETL pattern:

**Extract:** Read rows from the uploaded CSV and identify the source
email's sender, subject and body fields.

**Transform:** Normalise the email content, identify the bank-specific
format, extract the transaction amount, type, timestamp, reference,
narration, account suffix and reported balance where available, then
standardise the extracted fields.

**Load:** Match the notification to a configured company and bank
account, validate required fields, record source provenance and persist
accepted transactions and import outcomes.

### 2.2 Parsing and normalisation

The implementation uses bank-aware parsing logic rather than assuming
every email follows one universal template. Amount and date parsing are
handled through dedicated routines. The parser attempts to standardise
values such as currency-formatted amounts, transaction type labels,
date/time strings, transaction references and reported balances.

Account matching is important because a valid transaction assigned to
the wrong company can distort both company and portfolio metrics.
Uncertain mappings should be exposed for review rather than silently
assigned based on a weak guess.

### 2.3 Validation and exception handling

The ingestion workflow distinguishes accepted records from duplicates,
failed attempts, unmapped accounts, messages that need review and
non-transaction notices where the parser can identify these outcomes.
Import results should be inspected after each upload, particularly when
processing a new bank notification format.

Validation should cover, at minimum:

-   Required transaction fields are present and parseable.
-   Amounts are valid and transaction direction is recognised.
-   Date/time values can be normalised.
-   Company and account mapping is valid.
-   A transaction reference or other stable identity is available where
    possible.
-   The same notification or transaction is not posted twice.
-   The source notification remains linked to the accepted transaction.
-   Rejected or uncertain messages retain a reason that supports
    correction and reprocessing.

### 2.4 Idempotency and traceability

The application checks repeated source message identifiers and
transaction references and uses database uniqueness rules for
transaction identity. These mechanisms reduce duplicate posting, but
production hardening should also consider concurrent imports, missing
message IDs, bank-specific reference semantics and the possibility that
a reference may be reused across accounts or time periods.

The system keeps source notifications separate from posted transactions.
This is a key design decision: a transaction is the structured financial
record, while the source email is the evidence from which it was
extracted. That relationship supports audits, parser improvements and
manual investigation.

### 2.5 Importing additional data

The application supports uploading additional notification CSVs without
intentionally replacing the existing ledger. New imports should be
tested for duplicate handling, correct batch counts, transaction
continuity, running balances and alert generation. Automated inbox
integration is outside the current core ingestion path; it can be added
later using a mail provider API or a controlled scheduled ingestion
service.

## 3. Financial calculations and portfolio monitoring

### 3.1 Running balances

The application reconstructs an estimated account balance from the
configured opening balance and posted transaction movements. For a
credit, the transaction increases the balance; for a debit, it decreases
the balance.

`Estimated balance(t) = Estimated balance(t-1) + Credit(t) - Debit(t)`

Transactions are ordered chronologically to build the running balance.
This value is only as reliable as the opening balance, transaction
completeness, parsing accuracy and posting order.

### 3.2 Reported and estimated balances

Where a notification supplies a bank-reported balance, the application
retains it separately from the reconstructed estimate. A reconciliation
variance can be expressed as:

`Variance = Bank-reported balance - Estimated balance`

A material variance can indicate missing notifications, timing
differences, fees, reversals, an incorrect opening balance or a parsing
issue. It should prompt investigation rather than an automatic
assumption that either balance is correct. Comparisons are meaningful
only when the values refer to the same account and compatible posting
times.

### 3.3 Financial metrics

The application calculates financial metrics from processed transaction
data rather than relying on hardcoded dashboard totals. These include
total inflows, total outflows, net cash flow, transaction counts,
estimated account balances and company or portfolio summaries over
relevant periods.

`Net cash flow = Total inflows - Total outflows`

Portfolio aggregates provide a high level view, while company and
account views allow officers to investigate localised issues that may be
hidden by portfolio totals. A portfolio sum is a monitoring measure, not
necessarily a statement of unrestricted cash or consolidated accounting
position.

### 3.4 Deterministic risk rules

The rule-based monitoring layer supports configured liquidity floors and
large-debit thresholds. A liquidity alert is generated when an estimated
balance breaches its configured minimum. A large-transfer alert is
generated when a debit exceeds the relevant configured threshold.
Reconciliation differences may also be surfaced as risk signals.

These rules are deterministic: for the same valid input and
configuration, the result should be repeatable. They identify policy
exceptions, not proof of fraud or misconduct. Officers can review alerts
and record observations or actions.

## 4. Statistical analytics and risk detection

The analytics layer applies statistical screening to posted transaction
data. These methods provide explainable indicators and do not require a
trained machine learning model.

### 4.1 Z-score outlier screening

For a transaction amount `x`, the standard Z score is:

`z = (x - mean) / standard deviation`

The application compares transactions against a relevant account and
transaction-type baseline, subject to a minimum history requirement. The
implementation uses a minimum of eight comparable transactions for
outlier calculations. A high absolute Z score indicates an observation
far from the historical mean, but does not establish that the
transaction is suspicious.

Financial amounts are often skewed or heavy-tailed, so
normal-distribution interpretations should be used cautiously.

### 4.2 Modified Z-score screening

The modified Z score uses the median and median absolute deviation
(MAD), making it less sensitive to extreme observations in the baseline:

`Modified Z = 0.6745 Ã (x - median) / MAD`

The implementation skips the calculation when MAD is zero, because the
statistic would be undefined. Robust statistics help prevent one extreme
historical transaction from excessively shifting the baseline.

### 4.3 Moving averages and control limits

Rolling averages are calculated over three, seven and fourteen calendar
day windows for relevant inflow, outflow, net cash flow and
transaction-frequency series. The analytics also screens the latest net
flow against the selected period mean plus or minus two standard
deviations when sufficient observations are available.

Moving averages help distinguish a persistent shift from day-to-day
noise. The two-standard-deviation threshold is a heuristic screening
rule, not a universal statistical guarantee or a calibrated probability
of risk.

### 4.4 Frequency, period changes and negative cash flow

The analytics examines daily transaction counts, weekday patterns and
changes between the latest seven calendar days and the preceding seven
days when sufficient history exists. The weekday baseline requires at
least three prior matching weekdays. Consecutive negative net cash flow
is flagged after three calendar days.

These rules are intentionally interpretable. Sparse history,
seasonality, payroll cycles, holidays and irregular business activity
can all affect their usefulness and should be considered during review.

### 4.5 Counterparty concentration

The system estimates outgoing concentration using the largest observed
counterparty label relative to total outgoing value. When structured
counterparty information is unavailable, narration can act as a proxy
label. This means concentration results may be affected by inconsistent
naming, abbreviations or different narrations for the same beneficiary.

### 4.6 Analytics signals versus persisted alerts

Not every statistical signal is necessarily a persisted risk alert.
Analytics can present screening results for investigation, while the
risk alert workflow records selected events and their status. This
separation helps avoid turning every unusual observation into an
operational incident. Alert thresholds and signal-to-alert promotion
should be evaluated against real or synthetic test cases before
production use.

## 5. Cash flow scenario forecasting

The forecast is a deterministic baseline projection based on trailing
net cash flow, not a trained machine learning forecasting model.

The implementation blends the average daily net flow from the trailing
thirty days and ninety days, with 60% weight on the thirty-day estimate
and 40% on the ninety-day estimate:

`Daily net flow estimate = 0.6 Ã (Net flow over 30 days / 30) + 0.4 Ã (Net flow over 90 days / 90)`

It then projects the current estimated balance forward:

`Projected balance(h) = Current estimated balance + h Ã Daily net flow estimate`

The system can generate points for horizons such as 7, 14, 30, 60 and 90
days, within the selected horizon. Confidence labels are heuristic and
based on factors such as recent transaction volume and active days. They
are not statistically calibrated prediction intervals.

This baseline assumes recent average net flow is informative about the
future. It does not inherently model scheduled payments, seasonality,
future contracts, loan repayment schedules, available credit facilities
or known one-off events. A production forecasting programme should
backtest the baseline, measure forecast errors, compare it with
alternatives and provide uncertainty ranges.

## 6. AI implementation and accuracy safeguards

### 6.1 Why AI is used selectively

Gemini is used for language-centric work: contextual explanations,
natural language questions, report synthesis, recommendations and
investigation summaries. Core calculations, transaction posting,
thresholds and statistical metrics remain in PHP so they are
reproducible and do not require a model call.

This separation reduces unnecessary token usage, lowers dependence on
external AI availability and makes it easier to test financial
calculations independently.

### 6.2 Evidence context

Before a request is sent to Gemini, the application builds a scoped
evidence context from available company or portfolio records. Depending
on the task, the context may include calculated 7, 30 and 90 day
metrics, account balances, transactions, risk alerts, analytics signals,
monitoring observations and the cash flow scenario forecast.

The model is instructed to use supplied metrics as authoritative,
distinguish facts from interpretations, identify evidence gaps, avoid
inventing amounts or references, treat source text as untrusted data,
and avoid asserting fraud as a fact without supporting evidence.

This is database-driven contextual generation. It has some similarities
to retrieval augmented generation, but the current implementation
assembles relevant structured database evidence directly and does not
require a vector database.

### 6.3 Structured reports and persistence

The report workflow requests structured output with fields for an
executive summary, key findings, potential risks, recommended actions,
limitations, confidence and supporting transaction or alert references.
The response is parsed and saved with metadata including model name,
prompt version and a SHA-256 hash of the evidence context.

Structured output makes the report easier to render in the application
and export as PDF. JSON parsing alone does not prove factual
correctness. A production implementation should validate the full schema
and verify that each cited transaction or alert exists in the authorised
evidence scope.

### 6.4 Natural language questions

Users can ask a question within the scope of a company or the entire
portfolio. The question is answered against the available application
evidence, rather than being treated as a general-purpose financial
oracle. Clear, focused questions tend to produce more useful answers.
Material conclusions should be checked against the cited source records
before action.

### 6.5 Model configuration and API key handling

The application reads the Gemini API key and model configuration from
environment values, with `GEMINI_MODEL` defaulting in the current source
to `gemini-3.5-flash-lite`. Store secrets in a server-side `.env` file
or equivalent deployment secret manager, exclude that file from version
control, and prevent it from being served publicly. Configure the model
identifier to a currently supported model in the target account and
region.

Gemini is an external dependency. Requests may fail because of invalid
credentials, quotas, provider availability, network errors or model
changes. The interface should communicate recoverable errors clearly
without exposing API keys, raw secrets or sensitive stack traces.

### 6.6 AI safeguards and limitations

AI output is decision support, not a final credit decision, fraud
determination or substitute for an authorised officer. The current
approach includes evidence scoping, model instructions, structured
parsing and context metadata. These safeguards reduce risk but cannot
guarantee that every statement is correct.

Further production safeguards should include schema validation, citation
verification, cross-company access tests, prompt-injection testing,
evaluation datasets, repeatability checks, logging controls and human
approval for material decisions.

## 7. User experience and reporting

The user experience is designed for a financial monitoring officer
rather than a software engineer. The primary workflow is to import
notifications, review processed transactions, open a company profile,
inspect portfolio metrics, investigate risk alerts, review statistical
signals, request AI intelligence, record monitoring observations and
import new notifications as the data changes.

The visual system uses Plus Jakarta Sans for readable interface text and
Space Mono for numeric or metadata emphasis. A cream background, forest
green and mint accents establish a restrained fintech aesthetic.
Dashboard cards, filters, charts, status badges and explanatory notes
aim to make financial information easier to scan without hiding the
underlying evidence.

The intelligence module supports portfolio summaries, company financial
summaries, monitoring officer reports, alert investigations and natural
language questions. Generated reports are stored and can be exported to
PDF. PDF reports are point-in-time snapshots and should be reviewed for
scope, generation time, cited evidence and limitations before
distribution.

## 8. Security and operational reliability

The code includes session-based authentication, password hashing, role
checks, CSRF verification on protected form actions, prepared SQL
statements, environment-based secrets, audit logging and user-facing
error handling. These are important baseline controls, not a complete
security certification.

Before production use, verify that every route enforces authentication
and authorisation, company-scoped queries prevent cross-company data
leakage, session cookies use secure settings, login attempts are
appropriately controlled, file uploads are restricted, and all rendered
user-supplied content is safely escaped. Apply least privilege to
database and hosting accounts.

Financial notifications and AI reports can contain sensitive
information. Define retention rules, restrict report access, avoid
placing secrets or unnecessary financial data in logs, protect backups,
and document how source records can be accessed or deleted.

Imports and AI calls should have bounded execution time, meaningful
error states and safe retry behaviour. Concurrency and partial failure
should be tested to ensure ingestion counters, transactions, alerts and
source status do not become inconsistent.

## 9. Known limitations and assumptions

1.  **MVP scope:** The application is a functional assessment MVP. It
    has not been independently certified for regulated financial
    operations or production scale.
2.  **CSV-first ingestion:** The current workflow centres on uploading
    CSV notification exports. Direct continuous inbox ingestion is not
    part of the core path.
3.  **Parser coverage:** Bank-specific parsing may need adjustment when
    email templates change or unfamiliar formats appear. Ambiguous
    records require review.
4.  **Financial precision:** The current PHP source uses floating-point
    numeric values in amount parsing and calculations. For production,
    use decimal-safe arithmetic or integer minor units and validate
    currency precision end to end.
5.  **Balance completeness:** Estimated balances depend on opening
    balances and complete, correctly ordered posted transactions.
    Missing emails, reversals and timing differences can cause variance.
6.  **Statistical sample size:** Outlier and behavioural signals are
    less reliable with short histories, skewed distributions, seasonal
    activity or inconsistent counterparty labels.
7.  **Forecast assumptions:** The forecast extrapolates blended
    historical average net flow. It is not a trained predictive model
    and does not produce calibrated uncertainty intervals.
8.  **AI correctness:** Context and prompt safeguards reduce
    hallucination risk but do not eliminate it. Generated conclusions
    and citations need validation.
9.  **Provider dependency:** Gemini availability, supported model names,
    quotas and costs can change. Confirm the configured model and
    pricing before deployment.
10. **Single-file architecture:** A monolithic PHP file simplifies
    deployment but increases the cost of testing, maintenance and team
    development as features grow.
11. **Database deployment:** SQLite is convenient for a small
    single-instance deployment. Concurrent production workloads and
    operational requirements may justify MySQL or MariaDB.
12. **No claim of full regulatory compliance:** Production deployment
    requires a separate review of applicable privacy, security,
    financial services, retention and audit obligations.

## 10. Production deployment and scalability roadmap

### 10.1 Before production

-   Replace floating-point financial arithmetic with decimal-safe
    calculations.
-   Establish a test suite for parsing, account matching, duplicate
    imports, running balances, reversals, reconciliation, risk
    thresholds and PDF exports.
-   Create synthetic fixtures for each supported bank template and
    malformed or ambiguous messages.
-   Test access controls for every company-scoped route and every export
    path.
-   Validate AI output schema and verify every evidence reference
    against the scoped database records.
-   Configure TLS, secure session cookies, secret management, backups
    and log retention.
-   Document data retention, incident response and operational
    ownership.

### 10.2 Scaling the application

For a larger workload, retain the PHP monolith initially but separate
domain responsibilities into services or modules. Move large CSV
ingestion and AI report generation into background jobs, add a queue and
retry policy, use database indexes based on observed query plans, and
monitor slow queries and API latency.

MySQL or MariaDB is a reasonable production database choice when
multiple users, concurrent imports, managed backups and server-side
operations are required. Use migrations, explicit transaction
boundaries, uniqueness constraints and tested restore procedures. SQLite
can remain suitable for local development and lightweight
single-instance deployments.

### 10.3 Improving statistical and forecasting quality

Build an evaluation dataset with known expected results. Measure anomaly
signal precision and review outcomes rather than assuming every alert is
useful. Compare Z scores with robust or domain-specific alternatives,
account for seasonality, and review thresholds with financial domain
experts.

For forecasting, use historical backtesting with time-ordered train/test
periods, compare the current baseline with candidate time-series
approaches, track MAE or another suitable error metric, and show
uncertainty ranges only when they are supported by a validated method.
Separate observed values from forecasts in both the interface and PDF.

### 10.4 Improving AI evaluation

Create a set of representative questions and expected evidence
references. Evaluate factual accuracy, citation validity, omission
rates, unsupported claims, company isolation and stability across
repeated runs. Keep prompt versions and model identifiers with each
generated report. Re-evaluate the system when the provider model or
prompt changes.

### 10.5 Refactoring into Laravel

A Laravel migration could introduce:

-   Routes and controllers for HTTP workflows.
-   Services for ingestion, ledger calculations, risk analytics,
    forecasting and AI orchestration.
-   Eloquent models and migrations for the relational schema.
-   Form requests and policies for validation and access control.
-   Queue jobs for imports and report generation.
-   Blade templates or a separate frontend if justified.
-   Automated feature and unit tests.
-   Centralised logging and application monitoring.

This refactoring should preserve the current business rules and be
supported by regression tests. A framework migration is not a substitute
for financial correctness or security testing.

## 11. Assessment alignment

The implementation addresses the core assessment workflow: ingest bank
notification exports, standardise and validate transaction data,
organise records by company and account, monitor portfolio and company
activity, identify unusual transactions and emerging risks, generate
AI-supported intelligence, record monitoring observations, and export
reports. It also implements optional depth in statistical analytics,
cash flow scenario forecasting and PDF financial intelligence reporting.

The assessment explicitly prioritises accurate financial calculations
based on processed transaction data, AI insights grounded in application
evidence, documented assumptions and a functional independently testable
application. Ark Capital is presented as a working MVP within that
scope, with production hardening identified separately rather than
implied.

## 12. Configuration and operation

Create a server-side `.env` file based on the variables read by the PHP
source. Do not commit secrets. Typical configuration concerns include:

-   `DB_DSN`: PDO data source name. Use a SQLite DSN for lightweight
    deployment or a MySQL DSN for a server database.
-   `DB_USER` and `DB_PASSWORD`: Database credentials where required.
-   `GEMINI_API_KEY`: Gemini API credential.
-   `GEMINI_MODEL`: Supported Gemini model identifier. The current code
    default is `gemini-3.5-flash-lite`.
-   `RECONCILIATION_TOLERANCE`: Optional override for the default
    reconciliation variance tolerance.

Exact DSN syntax, required environment names and defaults should be
confirmed against the current `index.php` before deployment. Ensure the
PHP runtime has the required PDO driver enabled and that the application
can write to its configured SQLite database path if SQLite is used.

Recommended verification sequence:

1.  Confirm PHP version and required extensions.
2.  Configure environment variables and database permissions.
3.  Open the application and verify schema initialisation.
4.  Sign in with a controlled test account.
5.  Import the supplied synthetic CSV dataset.
6.  Review accepted, duplicate, failed and review-required records.
7.  Validate selected transactions against their original notification
    content.
8.  Compare account running balances with independently calculated
    expected values.
9.  Review generated risk alerts and analytics signals.
10. Generate an AI report, verify its evidence references and export its
    PDF.
11. Import a second batch containing known duplicates and new
    notifications to verify idempotency and update behaviour.

## 13. Engineering principles

Ark Capital follows five central principles:

1.  **Deterministic first:** Use ordinary code for calculations,
    validation and repeatable rules whenever possible.
2.  **Evidence before interpretation:** Keep source notifications and
    transaction records traceable.
3.  **Statistical signals are not verdicts:** An outlier or threshold
    breach should trigger investigation, not an unsupported allegation.
4.  **AI as decision support:** Use the model to explain evidence and
    propose next steps, while keeping financial truth in the application
    data and calculation layer.
5.  **MVP honesty:** Clearly document assumptions, limitations and the
    work required before production deployment.

The objective is not merely to display financial data. It is to create a
dependable path from raw notification, to validated record, to
calculated financial position, to explainable risk signal, and finally
to a human decision supported by evidence.
