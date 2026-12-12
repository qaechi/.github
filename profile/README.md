<div align="center">

<img src="https://qaechi.github.io/assets/brand/qaechi-avatar-256.png" alt="qaechi logo" width="96">

# qaechi

**Open-source, evidence-first document extraction.**
Every value comes back with the exact quote and page it came from.

Website in [English](https://qaechi.github.io/), [한국어](https://qaechi.github.io/ko/), [日本語](https://qaechi.github.io/ja/) and [中文](https://qaechi.github.io/zh/).<br>
[Parser docs](https://qaechi.github.io/qaechi-parser/latest/), [blog](https://qaechi.github.io/blog/), and short videos on [Instagram](https://www.instagram.com/legacyadaptor/) and [Threads](https://www.threads.com/@legacyadaptor).

</div>

## Start here

```bash
pip install "qaechi-parser[all]"
```

From Java 17+ (Spring Boot 4), import the BOM from [Maven Central](https://central.sonatype.com/namespace/io.github.qaechi) and add the starter:

```xml
<dependency>
  <groupId>io.github.qaechi</groupId>
  <artifactId>qaechi-client-spring-boot-starter</artifactId>
</dependency>
```

Next: [getting started](https://qaechi.github.io/qaechi-parser/latest/getting-started/), [choosing a stack](https://qaechi.github.io/stacks/), [how it works](https://qaechi.github.io/how-it-works/) and the [module list](https://qaechi.github.io/modules/).

## Projects

| Repository | What it does | Package |
|---|---|---|
| [qaechi-parser](https://github.com/qaechi/qaechi-parser) | Extracts structured values from PDF, PPTX, XLSX, DOCX, HWPX (Hancom Office), HTML, CSV and text, and from scans and images with OCR, each with its quote and page; an LLM evaluator grades the evidence. Library, HTTP API and Kafka worker. | [PyPI](https://pypi.org/project/qaechi-parser/) |
| [qaechi-contracts](https://github.com/qaechi/qaechi-contracts) | Message formats every module speaks: Python models and JSON Schema. | [PyPI](https://pypi.org/project/qaechi-contracts/) |
| [qaechi-java](https://github.com/qaechi/qaechi-java) | Java libraries: contracts as records, a parser HTTP client, a transactional outbox and Spring Boot starters for both. | [Maven Central](https://central.sonatype.com/namespace/io.github.qaechi) |
| [qaechi-outbox](https://github.com/qaechi/qaechi-outbox) | Requests parse jobs in the same transaction as your own data (PostgreSQL, MySQL), so none is lost on the way to Kafka. Shares its table with the Java outbox. | [PyPI](https://pypi.org/project/qaechi-outbox/), [Maven Central](https://central.sonatype.com/artifact/io.github.qaechi/qaechi-outbox) |
| [qaechi-sink](https://github.com/qaechi/qaechi-sink) | Writes results and their evidence to PostgreSQL, pgvector, MySQL, MongoDB or Parquet. | [PyPI](https://pypi.org/project/qaechi-sink/) |
| [qaechi-batch](https://github.com/qaechi/qaechi-batch) | Runs extraction over thousands of files: progress, retries and reports. | [PyPI](https://pypi.org/project/qaechi-batch/) |
| [qaechi-stack](https://github.com/qaechi/qaechi-stack) | Ready-to-run Lite, Scale and Batch stacks with metrics, traces and Grafana. | |
| [qaechi-examples](https://github.com/qaechi/qaechi-examples) | Sample apps in Python, Node.js, TypeScript and Java, and an Airflow DAG for batch runs. | |

## Community

- Questions and ideas: [Discussions](https://github.com/qaechi/qaechi-parser/discussions)
- Bugs and requests: [issues](https://github.com/qaechi/qaechi-parser/issues), and [contributing](https://github.com/qaechi/qaechi-parser/blob/main/CONTRIBUTING.md) if you want to send a fix
- New posts and short videos: [Instagram](https://www.instagram.com/legacyadaptor/) and [Threads](https://www.threads.com/@legacyadaptor), both @legacyadaptor
- Running it in a company: [Enterprise](https://qaechi.github.io/enterprise/)
