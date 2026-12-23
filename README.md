# Real-Time News Data Pipeline: Spark Structured Streaming & Kafka

A scalable, fault-tolerant streaming data pipeline designed to ingest, process, and analyze live news feeds using Apache Kafka and Apache Spark Structured Streaming.

## Project Overview
This project demonstrates an end-to-end real-time data engineering architecture. It connects to the live NewsAPI, streams the incoming JSON payloads through an Apache Kafka message broker, and processes the continuous data stream using Spark Structured Streaming to extract real-time insights from global news cycles.

## Tech Stack & Architecture
* **Language:** Python
* **Message Broker:** Apache Kafka
* **Stream Processing:** Apache Spark (Structured Streaming)
* **Data Source:** NewsAPI (REST)
* **NLP:** spaCy `en_core_web_sm` named-entity recognition
* **LLM Enrichment:** Groq (Llama 3.1 8B)
* **Environment:** Google Colab, one notebook

## Pipeline Methodology
1. **Ingestion:** A Python producer polls NewsAPI every 60 seconds, skips URLs it has already sent, and publishes each article as JSON to Kafka `topic1`.
2. **Stream processing:** Spark Structured Streaming reads `topic1`, applies a schema, and runs spaCy to find named entities (people, organizations, places, events and others).
3. **Aggregation:** Spark keeps a running count per entity and writes the top 10 to Kafka `topic2` on every 60-second trigger.
4. **Visualization:** A consumer reads `topic2` and draws bar charts at 15, 30, 45 and 60 minutes.
5. **Enrichment:** An LLM writes one or two sentences on why each entity could be in the news. The model does not see the articles, so treat this text as a guess, not as a fact.

## How to Run
1. Open `Spark_Structured_Streaming.ipynb` in Google Colab.
2. Get free keys from [NewsAPI](https://newsapi.org/register) and [Groq](https://console.groq.com), and paste them in the two key cells. Do not commit them.
3. Set `NEWS_QUERY` to a topic.
4. Run the cells in order. The notebook installs the packages, starts Kafka in KRaft mode (no Zookeeper), and starts the producer and the Spark job. A full run takes about 60 minutes because of the timed charts.

---
Developed as a demonstration of real-time data engineering and distributed processing capabilities.
