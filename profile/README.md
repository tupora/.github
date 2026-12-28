# Tupora

Cloud-native tools for database operations that carry risk: archiving old data, tuning configuration and changing schemas.

| Tool | What it does | Status |
|---|---|---|
| [tp-archiver](https://github.com/tupora/tp-archiver) | Moves old MySQL rows to Parquet or JSONL files on S3 or local storage. By default, it deletes rows only after verifying the copy. | Early-stage |
| [tp-tuner](https://github.com/tupora/tp-tuner) | Recommends PostgreSQL settings, with the evidence, confidence and risk behind each one. Read-only. | Early-stage |
| [GhostFleet](https://github.com/tupora/ghostfleet) | Will manage schema changes across many MySQL databases, with staged rollouts and explicit rollback plans. | Pre-alpha, not usable yet |

tp-archiver deletes rows, so evaluate it on a copy of your data first.

**[tupora.github.io](https://tupora.github.io/)** explains why each tool exists, how it works and when another tool is the better choice.

## License

tp-archiver and tp-tuner are source-available under FSL-1.1-ALv2. You may use them for any purpose except offering them to others in a competing commercial product or service. Each version converts to Apache 2.0 two years after its release. GhostFleet does not have a license yet.
