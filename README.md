# Hi, I'm Santosh

I'm learning software engineering through open source. I'm interested in reliable systems, offline tools and testing. Some of the code and testing here is AI-assisted.

## Projects

- [Partition Pass](https://github.com/Santosh0607/partition-pass): Python/SQLite lab for offline ticket reservations. The [four-desk experiment](https://github.com/Santosh0607/partition-pass/blob/e35e0687564ef7eaba1d83a0d442cd54b9736d90/docs/concurrent-desk-lab.md) gives four local processes eight seats each. Of the same 32 requests, 32 are accepted with even demand and 26 with uneven demand. This is a correctness test, not a speed benchmark.
- [Compose Env Trace](https://github.com/Santosh0607/compose-env-trace): Python CLI for tracing supported Docker Compose service variables without printing values. The [example](https://github.com/Santosh0607/compose-env-trace/blob/main/README.md) shows how a connection string can be nonempty even with a missing password. It uses fictional inputs and runs without Docker or extra Python packages.
- [QueueLab](https://github.com/Santosh0607/cpu-scheduling-lab): Compare CPU scheduling policies and waiting times on the same workload. Save the [classroom handout](https://github.com/Santosh0607/cpu-scheduling-lab/blob/main/classroom/QueueLab.html) using Download raw file, then open it in your desktop browser.
- [Inkpair](https://github.com/Santosh0607/palette-contrast): Check contrast across a color palette in your browser, including ratios that round to a passing value but don't actually pass.
- [SizeRun](https://github.com/Santosh0607/size-run-planner): Offline browser tool to plan clothing order quantities by size and color and check totals.
- [WebApp-Ecommerce](https://github.com/Santosh0607/WebApp-Ecommerce): Next.js and TypeScript storefront for custom shirts, with a sample catalog and demo checkout. See the [local setup](https://github.com/Santosh0607/WebApp-Ecommerce/blob/main/CONTRIBUTING.md) to run it without a production database.

Partition Pass and Compose Env Trace are MIT-licensed reference projects, not production services. Both have tests and documented examples.

I've contributed to Up For Grabs, including fixes for [dark mode](https://github.com/up-for-grabs/up-for-grabs.net/pull/6911) and [issue activity dates](https://github.com/up-for-grabs/up-for-grabs.net/pull/6862) in the beta site, a [local testing guide update](https://github.com/up-for-grabs/up-for-grabs.net/pull/6863), and the [WebApp-Ecommerce listing](https://github.com/up-for-grabs/up-for-grabs.net/pull/6730).

I also reported a geometry metadata key-order problem in GeoParquet IO. The maintainers credited that investigation in their [merged fix](https://github.com/geoparquet/geoparquet-io/pull/1552).

Bug reports, feedback and small contributions are welcome. Please check the project's existing issues and PRs first and include steps to reproduce or explain how you tested your change.
