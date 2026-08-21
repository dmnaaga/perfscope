# Security & Privacy

## Zero data egress

PerfScope is designed so that its core query-performance analysis runs inside the consumer's Snowflake account.

No PerfScope-managed external service is required for the core analysis workflow.

## Data analyzed

PerfScope analyzes Snowflake metadata required to provide query-performance insights, such as query execution and account usage information made available to the application.

## Business data

PerfScope's query-ranking functionality is designed around Snowflake system metadata rather than requiring unrestricted access to consumer business tables.

## External network access

PerfScope does not require external network access for its core query-performance analysis.

## Credentials

PerfScope does not require customers to provide third-party API credentials for its core functionality.

## Privilege model

Snowflake Native Apps operate under Snowflake's application security model. Consumers control the privileges granted to an installed application.

Administrators should review all requested privileges during installation and grant only those required for the intended functionality.
