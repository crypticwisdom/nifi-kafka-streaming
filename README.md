# NiFi → Kafka Streaming Ingestion

![Apache NiFi](https://img.shields.io/badge/Apache%20NiFi-1.23-728E9B)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-Confluent%207.3-231F20?logo=apachekafka&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-one%20command-2496ED?logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/flow%20as%20code-Python-3776AB?logo=python&logoColor=white)

A containerised **streaming ingestion pipeline**. Apache NiFi watches a landing folder for CSV files, cleans and filters each record with SQL, and publishes the records as JSON events to a partitioned **Kafka** topic. Anything that fails goes to a dead-letter folder instead of being lost.

The NiFi flow is **deployed as code** through NiFi's REST API, so the whole stack (broker, topic, NiFi and a running flow) starts with **one command, with no clicking**.

> This mirrors the NiFi → Kafka ingestion pattern used for telecom CDR (call detail record) processing in production, adapted here to a public financial-risk dataset.

<p align="center">
  <img src="docs/nifi-flow.png" alt="The deployed NiFi flow after processing the sample file" width="100%"/>
</p>

---

## ⚡ Run it

**Requirements:** Docker with Compose v2 and about 4 GB of RAM for Docker.

```bash
git clone https://github.com/crypticwisdom/nifi-kafka-streaming.git && cd nifi-kafka-streaming
docker compose up -d
```

In about 2 minutes:

1. **Kafka** is healthy and `kafka-init` has created the `financial_risk` topic (3 partitions).
2. **NiFi** starts and `flow-deployer` builds, enables and starts the flow.
3. The sample file in `data/input/` (15,000 rows) is picked up and **10,834 clean records** are published to Kafka.

**See the events:**

```bash
docker compose exec kafka kafka-console-consumer \
  --bootstrap-server kafka:29092 --topic financial_risk --from-beginning --max-messages 5
```

**Count them per partition:**

```bash
docker compose exec kafka kafka-run-class kafka.tools.GetOffsetShell \
  --bootstrap-server kafka:29092 --topic financial_risk
```

**Stream more data.** Drop any CSV with the same columns into `data/input/` and it is published within about 10 seconds, exactly once.

**Open the NiFi UI** at http://localhost:8080/nifi to see the `csv-to-kafka` process group, live counters and data provenance.

Clients on your machine can connect to Kafka at `localhost:9092`.

**Tear down:**

```bash
docker compose down -v
```

<p align="center">
  <img src="docs/kafka-output.png" alt="Terminal output showing the stack, the flow deployment and records in Kafka" width="100%"/>
</p>

---

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph HOST["Your machine"]
        IN[/"data/input/*.csv<br/>(landing zone)"/]
        DLQ[/"data/dead-letter/<br/>(failed files)"/]
        C["Consumers<br/>localhost:9092"]
    end

    subgraph NIFI["Apache NiFi · process group csv-to-kafka"]
        L["ListFile<br/>every 10 s, tracks state"] --> F[FetchFile]
        F --> Q["QueryRecord<br/>SQL clean + filter<br/>CSV → JSON"]
        Q -- clean --> P["PublishKafkaRecord_2_6<br/>acks=all · snappy"]
        F -- failure --> D[PutFile]
        Q -- failure --> D
        P -- failure --> D
    end

    subgraph KAFKA["Kafka (Confluent 7.3)"]
        T[("topic financial_risk<br/>3 partitions")]
    end

    DEP["flow-deployer<br/>(Python · NiFi REST API)"] -. "builds + starts flow" .-> NIFI
    INIT["kafka-init"] -. "creates topic" .-> T
    IN --> L
    P --> T
    D --> DLQ
    T --> C
```

| Service | Role |
|---|---|
| `zookeeper`, `kafka` | Message broker. It has two listeners: `kafka:29092` inside Docker and `localhost:9092` for your machine. |
| `kafka-init` | Creates the topic idempotently (`--if-not-exists`), then exits. Auto topic creation is turned off on purpose. |
| `nifi` | The ingestion engine. `data/input` is mounted **read-only**, so the pipeline can never modify or delete source files. |
| `flow-deployer` | `scripts/deploy_flow.py` builds the flow through NiFi's REST API, enables controller services and starts it. It skips the build if the flow already exists, so re-running is safe. |

### The flow, step by step

| # | Processor | What it does |
|---|---|---|
| 1 | **ListFile** | Polls `/data/input` for `*.csv` every 10 s. It keeps **state** of files it has already listed, so each file is processed **once**. |
| 2 | **FetchFile** | Reads the file's content. The whole file is one FlowFile, and records are streamed through it rather than split. |
| 3 | **QueryRecord** | Runs SQL over the records. It renames fields to snake_case, casts types and drops rows where `Income` or `Credit Score` is null. A fixed Avro schema on the writer defines the output contract. |
| 4 | **PublishKafkaRecord_2_6** | Publishes each record as its own Kafka message with `acks=all` and snappy compression. |
| ✗ | **PutFile → dead-letter** | Failures from any stage are written to `data/dead-letter/` for inspection and replay. |

**Output event** (one Kafka message per record):

```json
{"age":49,"income":72799.0,"credit_score":688,"loan_amount":45713.0,"loan_purpose":"Business","employment_status":"Unemployed","payment_history":"Poor","risk_rating":"Low"}
```

**Verified result:** 15,000 input rows, minus 4,166 with a null Income or Credit Score, gives **10,834 events**. That is exactly what lands in Kafka, and adding a second file adds only that file's records.

---

## 🧠 Design choices

**The flow is code, not a template you click through.** NiFi flows are often shared as XML templates that someone has to import, wire up and enable by hand. Here the flow is defined in Python and deployed through the REST API, so it is reviewable in a pull request, reproducible and ready for CI. An exported copy is in `nifi-templates/csv-to-kafka.flow.json` if you prefer to import it manually (in the NiFi UI, add a Process Group and choose *Upload*).

**ListFile + FetchFile instead of GetFile.** `GetFile` with *Keep Source File = true* re-reads the same file on every poll, which floods the topic with duplicates. `GetFile` with *Keep Source File = false* deletes your data. ListFile + FetchFile is the standard NiFi pattern: it is stateful (each file once), doesn't destroy anything and can be spread across a NiFi cluster.

**Record-oriented processing, no SplitRecord.** Splitting a 15,000-row file into 15,000 FlowFiles adds heavy repository and provenance overhead. NiFi's record processors stream records through a single FlowFile, and `PublishKafkaRecord` still sends one message per record.

**Two Kafka listeners.** Containers use `kafka:29092` and host tools use `localhost:9092`. A single `host.docker.internal` listener only works on Docker Desktop, so the stack would fail on Linux servers and in CI.

**Schema contract at the edge.** The JSON writer uses an explicit Avro schema, so downstream consumers get stable field names and types (int, double, string) no matter how the CSV is inferred.

**Dead-letter instead of dropping.** Malformed files and publish failures are kept, not auto-terminated, so no data is silently lost.

**Durability over latency.** `acks=all` makes the producer wait for the broker to fully commit each write, and snappy compression cuts network and disk use for a small CPU cost.

---

## ⚖️ Trade-offs

| Choice | Benefit | Cost / limitation |
|---|---|---|
| No message key (round-robin across partitions) | Even load across partitions | No ordering per entity. Key by a business ID if consumers need ordering. |
| One FlowFile per input file | High throughput, low overhead | A malformed row fails the whole file, which then goes to the dead-letter folder as a unit |
| SQL filtering in NiFi | Bad records never reach Kafka | Filtering logic lives in the ingestion layer, so changing it means redeploying the flow |
| Single broker, replication factor 1 | Light enough for a laptop | No fault tolerance. Production needs at least 3 brokers with `min.insync.replicas=2`. |
| Schema text embedded in the flow | No extra infrastructure | A schema registry is better for versioning and compatibility checks |
| Unsecured NiFi UI and PLAINTEXT Kafka | Zero-friction demo | Production needs TLS, authentication (OIDC/LDAP) and SASL on Kafka |

---

## 📈 How it would scale

| Pressure | Change |
|---|---|
| **More files / higher volume** | Run a **NiFi cluster**. ListFile runs on the primary node only and load-balances FlowFiles across nodes (round-robin on the ListFile → FetchFile connection), so every node fetches and publishes in parallel. |
| **Higher Kafka throughput** | Add partitions and brokers. Tune `linger.ms`, `batch.size` and compression on the producer. Scale consumers in a consumer group up to one per partition. |
| **Schema evolution** | Add **Confluent Schema Registry** and publish **Avro** instead of JSON. Smaller messages and enforced compatibility rules. |
| **Exactly-once into Kafka** | Turn on `use-transactions` on PublishKafkaRecord and use `read_committed` consumers. |
| **Sources other than files** | Swap ListFile/FetchFile for ListSFTP/FetchSFTP, ConsumeKafka, or a CDC source such as Debezium. The rest of the flow stays the same. |
| **Downstream processing** | Consume the topic with **Flink** or **Spark Structured Streaming** for real-time scoring, aggregation, or writes to a lakehouse (Delta Lake or Iceberg). |
| **Operations** | Export NiFi and Kafka metrics to **Prometheus/Grafana**. Alert on back pressure, consumer lag and dead-letter growth. |

---

## 🗂️ Project structure

```
nifi-kafka-streaming/
├── docker-compose.yaml            # zookeeper, kafka, kafka-init, nifi, flow-deployer
├── scripts/
│   └── deploy_flow.py             # NiFi flow as code (REST API, stdlib only)
├── nifi-templates/
│   └── csv-to-kafka.flow.json     # exported flow definition for manual import
├── data/
│   ├── input/                     # landing zone (mounted read-only into NiFi)
│   │   └── financial_risk_assessment.csv
│   └── dead-letter/               # failed files land here
└── docs/                          # screenshots
```

---

## 🔍 Troubleshooting

| Symptom | Fix |
|---|---|
| NiFi UI not loading | NiFi takes 1–2 minutes to start. Run `docker compose logs -f nifi` and wait for *"Started Application"*. |
| No messages in Kafka | Check `docker compose logs flow-deployer`. It should end with *"Flow started"*. Re-run it with `docker compose up flow-deployer`. |
| Want to re-ingest the same file | ListFile remembers files it has seen. Rename the file, touch it to update its timestamp, or run `docker compose down -v && docker compose up -d`. |
| Files appearing in `data/dead-letter/` | Open the file and check NiFi's bulletin board (top right of the UI) for the error. |

---

<sub>Built by <a href="https://github.com/crypticwisdom">Wisdom Nwachukwu Ndubuisi</a> · Senior Data Engineer</sub>
