# Hi, I’m Santosh 👋

I’m learning software engineering through practical open-source projects, with a growing focus on reliable systems, offline workflows, and testing. Some work is AI-assisted; I aim to document what was actually built and verified.

## Systems and developer tools

- [Partition Pass](https://github.com/Santosh0607/partition-pass) — a Python/SQLite lab for offline ticket reservations. In the [four-desk experiment](https://github.com/Santosh0607/partition-pass/blob/e35e0687564ef7eaba1d83a0d442cd54b9736d90/docs/concurrent-desk-lab.md), four local processes have eight seats each. The same 32 requests yield 32 admissions when spread evenly and 26 when demand is uneven. The experiment checks correctness, not throughput.
- [Compose Env Trace](https://github.com/Santosh0607/compose-env-trace) — a dependency-free Python CLI that explains where a service variable came from without printing its value, for a limited subset of Docker Compose. [Try the missing-versus-blank example](https://github.com/Santosh0607/compose-env-trace/blob/d820dd2e3179d124c6476c911d6d575f349584b3/README.md): a connection string can be nonempty even when the password is missing. The example uses fictional input and runs without Docker.

Both are MIT-licensed reference projects, not production services or claims of production-scale adoption. Both include documented tests and ways to reproduce the examples.

## Other projects I maintain

These three tools run locally in a browser:

- [QueueLab](https://github.com/Santosh0607/cpu-scheduling-lab) — compare CPU scheduling policies and waiting times on the same workload. On the [one-file classroom handout](https://github.com/Santosh0607/cpu-scheduling-lab/blob/main/classroom/QueueLab.html) page, select **Download raw file**, then open the saved HTML in a desktop browser.
- [Inkpair](https://github.com/Santosh0607/palette-contrast) — explore text contrast across a color palette, including the difference between a rounded display and a passing ratio.
- [SizeRun](https://github.com/Santosh0607/size-run-planner) — plan size and color quantities for an order and check that the pieces add up.

[WebApp-Ecommerce](https://github.com/Santosh0607/WebApp-Ecommerce) is a Next.js and TypeScript custom-shirt storefront with a sample catalog and demo checkout. Contributors can use the [local setup](https://github.com/Santosh0607/WebApp-Ecommerce/blob/main/CONTRIBUTING.md) without a production database.

## Contributing

Pick a real problem you can reproduce, check the current issues and pull requests, and explain what changed and how you tested it. Focused bug reports and feedback are welcome too.

- [Partition Pass issues](https://github.com/Santosh0607/partition-pass/issues)
- [Compose Env Trace issues](https://github.com/Santosh0607/compose-env-trace/issues)
- [QueueLab issues](https://github.com/Santosh0607/cpu-scheduling-lab/issues)
- [Inkpair issues](https://github.com/Santosh0607/palette-contrast/issues)
- [SizeRun issues](https://github.com/Santosh0607/size-run-planner/issues)
- [WebApp-Ecommerce issues](https://github.com/Santosh0607/WebApp-Ecommerce/issues)

## Outside my repositories

I submitted a [contributor directory listing](https://github.com/up-for-grabs/up-for-grabs.net/pull/6730) for WebApp-Ecommerce to Up For Grabs. Its maintainers merged the listing; the Up For Grabs project itself is not mine.
