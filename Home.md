# aws-tui

aws-tui lets you manage S3 and local files and inspect AWS services from a
terminal. Its service consoles cover EMR Serverless, AWS Glue and Amazon Athena.

This guide explains installation, source configuration and everyday workflows.
Start with the demo to explore sample resources without AWS credentials.

<img src="img/aws-tui-running.png" alt="aws-tui showing a Glue Iceberg table and its metadata" width="100%">

## 1. What you can do

- Browse S3 or S3-compatible storage alongside local files; copy, delete and
  preview entries.
- Inspect EMR applications, job runs and logs; clone existing Spark runs and
  request cancellation of active runs.
- Browse Glue databases, tables, jobs and crawlers, including Iceberg metadata.
- Review and execute allowed read-only SQL in Athena, then inspect results
  and query history.

Glue table and Iceberg snapshot handoffs prefill Athena queries without
executing them. Athena queries can incur AWS charges and write query results.
S3 file operations and EMR clone or cancel actions can modify resources.

## 2. Get started

aws-tui supports Python 3.11, 3.12 and 3.13 on macOS, Linux and Windows.
Run the development build from a checkout with `uv`, or install a standalone command from Git.
No aws-tui package is published on PyPI.

1. Follow [Installation](Installation) to choose a checkout or standalone workflow and launch the demo.
2. Read [Connections](Connections) to select your AWS profile or configure an S3-compatible endpoint.
3. Use [Keybindings](Keybindings) and the [Cookbook](Cookbook) for navigation and common workflows.

The demo sends no AWS requests, but its local pane uses real files.
Local copy and delete operations affect your filesystem.

## 3. Service guides

| Task | Guide |
| --- | --- |
| Manage files, transfers and recovery | [S3 and local files](S3-and-Local-File-Manager) |
| Inspect jobs, logs, cloning and cancellation | [EMR Serverless](EMR-Serverless) |
| Inspect tables and Iceberg metadata | [AWS Glue](AWS-Glue-and-Iceberg-Metadata) |
| Configure query context and inspect results | [Amazon Athena](Amazon-Athena) |

Glue, Athena and EMR require AWS connections. S3-compatible endpoints support
the file manager only. Transfer recovery starts an explicit new copy;
automatic replay and multipart resume are unsupported.

## 4. Configuration and development

Use [Configuration](Configuration-Reference) for settings and file locations,
[Theming](Theming) for appearance, and [Platforms](Supported-Platforms) for terminal guidance.

For implementation and extension, read [Architecture](Architecture) and
[Adding a service](Adding-a-New-Service). The [Contract ledger](Consumed-Contract-Ledger)
records the external API and dependency contracts used by the project.
