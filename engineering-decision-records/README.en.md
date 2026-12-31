# Engineering Decision Records

[Tiếng Việt](README.md)

Six architecture choices and when to revisit them.

## ADR-01 · Cache permission or destination?

Links must stop in ten seconds. Cache destinations longer than permission. Accept temporary denial on uncertainty. Measure proof age at redirect and reduce TTL if clock uncertainty eats the margin.

[Try the related exercise](https://techcraft-official.github.io/awesome-engineering/repo/system-design-primer/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-decision-records)

## ADR-02 · Index a report?

A nightly report reads 90% of rows. Keep a sequential scan if it touches fewer pages, saving index writes. Retest if the reporting window shrinks to an hour.

[Try the related exercise](https://techcraft-official.github.io/awesome-engineering/repo/awesome-database-learning/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-decision-records)

## ADR-03 · Queue or synchronous work?

Payment does not depend on email. Commit an outbox entry with the order and handle duplicates. Track oldest-mail age. Revisit for time-critical verification messages.

[Try the related exercise](https://techcraft-official.github.io/awesome-engineering/repo/awesome-scalability/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-decision-records)
[Payment System Design · From Checkout to Reconciliation (English)](https://dub.sh/payment-udemy-en)

## ADR-04 · PostgreSQL or a document store?

Stock and orders must change together. Start with a relational transaction and budget for schema migrations. Revisit a document store if updates become independent per document and shapes vary widely.

[Try the related exercise](https://techcraft-official.github.io/awesome-engineering/repo/awesome-postgres/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-decision-records)

## ADR-05 · When to consider Kafka?

One mail worker can start with an acknowledged queue. Operating a partitioned log adds work. Evaluate Kafka when independent consumers need to replay history by key.

[Try the related exercise](https://techcraft-official.github.io/awesome-engineering/repo/microservices-demo/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-decision-records)

## ADR-06 · Use the replica after a write?

After a password change, use a source that can prove it has the new version. Budget extra primary load. Return to the replica when it has reached the write position.

[Try the related exercise](https://techcraft-official.github.io/awesome-engineering/repo/talent-plan/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-decision-records)

---

[Suggest a reproducible example](https://github.com/techcraft-official/system-design-visualized/issues/new) · [Star the repository to save it](https://github.com/techcraft-official/system-design-visualized)
