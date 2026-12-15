# Andy Grove

I'm a software engineer specializing in distributed systems and query engines. I am the original author of [Apache DataFusion](https://datafusion.apache.org/) and a PMC member of both [Apache Arrow](https://arrow.apache.org/) and Apache DataFusion.

I also wrote the book **How Query Engines Work**. You can [read it online](https://www.howqueryengineswork.com/) or [get it on Leanpub](https://leanpub.com/how-query-engines-work).

## How the projects fit together

```mermaid
flowchart LR
    arrow["arrow-rs<br/>columnar memory"] --> df["DataFusion<br/>query engine"]
    parser["sqlparser-rs<br/>SQL parsing"] --> df
    df --> comet["Comet<br/>Spark accelerator"]
    df --> ballista["Ballista<br/>distributed queries"]
    df --> spark["datafusion-spark<br/>Spark functions"]
    df --> bindings["Python and Java<br/>bindings"]
    spark --> comet
```

## Apache DataFusion

| Repository | What it is | My involvement | PRs merged | PRs reviewed |
| :-- | :-- | :-- | --: | --: |
| [datafusion](https://github.com/apache/datafusion) | SQL query engine | Original author. Started in 2016 and donated to Apache Arrow in 2019 ([original repository](https://github.com/andygrove/datafusion-archive)). | [431](https://github.com/apache/datafusion/pulls?q=is%3Apr+author%3Aandygrove+is%3Amerged) | [725](https://github.com/apache/datafusion/pulls?q=is%3Apr+reviewed-by%3Aandygrove+-author%3Aandygrove) |
| [datafusion-comet](https://github.com/apache/datafusion-comet) | Accelerator for Apache Spark | Top contributor. Contributing since 2024. | [1,638](https://github.com/apache/datafusion-comet/pulls?q=is%3Apr+author%3Aandygrove+is%3Amerged) | [1,459](https://github.com/apache/datafusion-comet/pulls?q=is%3Apr+reviewed-by%3Aandygrove+-author%3Aandygrove) |
| [datafusion-ballista](https://github.com/apache/datafusion-ballista) | Distributed query engine | Original author. Donated to Apache Arrow in 2021. | [396](https://github.com/apache/datafusion-ballista/pulls?q=is%3Apr+author%3Aandygrove+is%3Amerged) | [436](https://github.com/apache/datafusion-ballista/pulls?q=is%3Apr+reviewed-by%3Aandygrove+-author%3Aandygrove) |
| [datafusion-python](https://github.com/apache/datafusion-python) | Python bindings | Contributing since the repository was created in 2022. | [118](https://github.com/apache/datafusion-python/pulls?q=is%3Apr+author%3Aandygrove+is%3Amerged) | [197](https://github.com/apache/datafusion-python/pulls?q=is%3Apr+reviewed-by%3Aandygrove+-author%3Aandygrove) |
| [datafusion-spark](https://github.com/apache/datafusion-spark) | Spark-compatible functions | Top contributor. Helped set up the new repository in 2026. | [66](https://github.com/apache/datafusion-spark/pulls?q=is%3Apr+author%3Aandygrove+is%3Amerged) | [75](https://github.com/apache/datafusion-spark/pulls?q=is%3Apr+reviewed-by%3Aandygrove+-author%3Aandygrove) |
| [datafusion-java](https://github.com/apache/datafusion-java) | Java bindings | Original author. Started in 2026. | [37](https://github.com/apache/datafusion-java/pulls?q=is%3Apr+author%3Aandygrove+is%3Amerged) | [21](https://github.com/apache/datafusion-java/pulls?q=is%3Apr+reviewed-by%3Aandygrove+-author%3Aandygrove) |
| [datafusion-sqlparser-rs](https://github.com/apache/datafusion-sqlparser-rs) | SQL lexer and parser | Original author. Started in 2018. | [25](https://github.com/apache/datafusion-sqlparser-rs/pulls?q=is%3Apr+author%3Aandygrove+is%3Amerged) | [61](https://github.com/apache/datafusion-sqlparser-rs/pulls?q=is%3Apr+reviewed-by%3Aandygrove+-author%3Aandygrove) |

I have also contributed to [datafusion-site](https://github.com/apache/datafusion-site), [datafusion-iceberg](https://github.com/apache/datafusion-iceberg), and the now retired [datafusion-ray](https://github.com/apache/datafusion-ray) and [datafusion-benchmarks](https://github.com/apache/datafusion-benchmarks).

## Apache Arrow

| Repository | What it is | My involvement | PRs merged | PRs reviewed |
| :-- | :-- | :-- | --: | --: |
| [arrow-rs](https://github.com/apache/arrow-rs) | Rust implementation of Arrow and Parquet | Original author of the Rust implementation of Arrow. Donated in 2018. | [17](https://github.com/apache/arrow-rs/pulls?q=is%3Apr+author%3Aandygrove+is%3Amerged) | [46](https://github.com/apache/arrow-rs/pulls?q=is%3Apr+reviewed-by%3Aandygrove+-author%3Aandygrove) |
| [arrow](https://github.com/apache/arrow) | Columnar format and multi-language toolbox | Home of the Rust projects until 2021. | [237 commits](https://github.com/apache/arrow/commits?author=andygrove) | [415](https://github.com/apache/arrow/pulls?q=is%3Apr+reviewed-by%3Aandygrove+-author%3Aandygrove) |
| [arrow-java](https://github.com/apache/arrow-java) | Java implementation of Arrow | Contributing since 2026. | [7](https://github.com/apache/arrow-java/pulls?q=is%3Apr+author%3Aandygrove+is%3Amerged) | 0 |

DataFusion was developed in the arrow repository from 2019 to 2021, so my early work on it is counted there.

<sub>Counts are from December 2026. Each one links to the current list on GitHub.</sub>

## Find me

[Website](https://andygrove.io) · [LinkedIn](https://www.linkedin.com/in/andygrove/)
