Solution Architecture Overview:
1. Rule Versioning:
Business rules were maintained in a version-controlled rules engine (e.g., in Delta table with effective start/end timestamps).

Each incoming record was tagged with the processing date and matched with the rule version valid for that time.

For example:

yaml
Copy
Edit
rule_version_table:
┌────────────┬────────────┬───────────────────────────────┐
│ start_date │ end_date   │ scoring_logic_reference       │
├────────────┼────────────┼───────────────────────────────┤
│ 2023-01-01 │ 2023-08-31 │ rule_v1.json                  │
│ 2023-09-01 │ 2024-03-31 │ rule_v2.json                  │
│ 2024-04-01 │ NULL       │ rule_v3.json (current rules)  │
└────────────┴────────────┴───────────────────────────────┘
2. Idempotent Processing Pipeline:
Written in PySpark on Databricks, the pipeline ensured idempotency via:

Natural key: (customer_id, processing_date) as the unique identifier.

Merge (UPSERT) logic into Delta Lake instead of insert-only writes.

Support for backfills and replays without breaking downstream.

3. Identity Resolution & Salesforce Linkage:
A Golden Record matching layer resolved customer records using hashed combinations of email, phone, and national ID → Salesforce Contact ID.

Even if a customer ported numbers or switched plans, the pipeline always linked back to the correct Salesforce account/contact.

4. Output to Kafka & Salesforce:
Once the churn score was computed:

A Kafka message was published with:

json
Copy
Edit
{
  "contact_id": "003XXXXXXXXXXXX",
  "score": 0.83,
  "score_date": "2024-05-30",
  "rule_version": "v2"
}
Salesforce consumed the Kafka topic (via MuleSoft or Confluent connector) and updated a custom Churn Score field.

A separate Kafka consumer wrote to a call file used by the outbound dialer.