# Live news streaming with Kafka and Spark

This pipeline reads live news, finds the people, places and organizations in it, and keeps a running top 10.

```
NewsAPI → Kafka → Spark Structured Streaming (spaCy) → Kafka → charts → LLM summaries
```

A one-hour run on news about "Hollywood" gave this result:

![Top 10 names in the news after 60 minutes](figures/top10_entities_60min.png)

## How it works

1. **Collect:** a Python producer gets articles from NewsAPI every 60 seconds and sends them to a Kafka topic.
2. **Process:** a Spark Structured Streaming job reads the topic, finds named entities with spaCy, and counts them.
3. **Publish:** the job sends the top 10 to a second Kafka topic after each batch.
4. **Show:** a consumer draws a chart at 15, 30, 45 and 60 minutes.
5. **Explain:** Llama 3.1, through Groq, writes one or two sentences about why each name is in the news.

## Limits

- The free NewsAPI plan allows few requests, so the counts are small. The top names in the run above appear 3 times.
- The language model sees only the name and not the article. Some of its explanations are wrong, so do not use them as facts. The fix is to send it the article text.
- Kafka and Spark run on one machine. This shows the design and is not a test of scale.

## Run it

Open `Spark_Structured_Streaming.ipynb` in Google Colab and run the cells in order. The notebook installs Kafka 3.7.1 (without ZooKeeper), Java 17, PySpark and spaCy.

You need two free keys: one from [NewsAPI](https://newsapi.org/register) and one from [Groq](https://console.groq.com). A full run takes about one hour, because of the chart snapshots.
