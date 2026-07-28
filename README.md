# Database Migration Testing

[![TypeScript](https://img.shields.io/badge/TypeScript-5.3-blue.svg)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791.svg)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED.svg)](https://docker.com/)
[![Jest](https://img.shields.io/badge/Jest-29-red.svg)](https://jestjs.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

Database migration testing framework - schema rollback validation, data integrity during migrations, zero-downtime migration verification.

## Features

- **Rollback Validation** - Verify every migration can be rolled back without data loss
- **Data Integrity Checks** - Assert foreign keys, constraints, and data survive migrations
- **Zero-Downtime Testing** - Validate migrations run without blocking production queries
- **Schema Drift Detection** - Compare expected schema state against actual post-migration
- **Seed Data Preservation** - Ensure reference data and seed records survive schema changes

## Author

**Darrius Jones**

- GitHub: [@Djones-qa](https://github.com/Djones-qa)
- LinkedIn: [darrius-jones-28226b350](https://www.linkedin.com/in/darrius-jones-28226b350)

## License

MIT - 2026 Darrius Jones

See [LICENSE](./LICENSE) for details.
