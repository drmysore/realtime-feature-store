# Real-time Feature Store

Production feature store for ML-driven trading systems. Provides sub-millisecond feature serving with exactly-once semantics for real-time and batch feature pipelines.

## Overview

Enterprise-grade feature management:

- **Real-time Serving**: Sub-ms point lookups
- **Stream Processing**: Kafka/Flink integration
- **Feature Registry**: Versioned feature definitions
- **Time Travel**: Point-in-time correct joins

## Key Features

### Storage Layer
- Redis Cluster for online serving
- Apache Hudi for offline storage
- DuckDB for embedded analytics
- Parquet for archival

### Compute Engine
- Apache Flink for streaming
- Apache Spark for batch
- Pandas UDFs for custom logic
- Ray for distributed Python

### ML Integration
- Feature versioning and lineage
- Drift detection
- A/B testing support
- Model feature contracts

## Installation

```bash
pip install realtime-feature-store

# With all backends
pip install realtime-feature-store[all]
```

## Quick Start

```python
from feature_store import FeatureStore, FeatureView, Entity

# Initialize feature store
fs = FeatureStore(
    online_store="redis://localhost:6379",
    offline_store="s3://bucket/features/"
)

# Define entity
stock = Entity(name="stock", join_keys=["symbol"])

# Define feature view
@fs.feature_view(
    entities=[stock],
    ttl=timedelta(minutes=5),
    online=True
)
def stock_features(data):
    return {
        "return_1m": data.close.pct_change(1),
        "return_5m": data.close.pct_change(5),
        "volatility_1h": data.close.rolling(60).std(),
        "volume_zscore": (data.volume - data.volume.rolling(100).mean()) /
                         data.volume.rolling(100).std(),
        "spread": (data.ask - data.bid) / data.mid,
        "imbalance": (data.bid_size - data.ask_size) /
                     (data.bid_size + data.ask_size)
    }

# Real-time serving
features = fs.get_online_features(
    feature_refs=["stock_features:return_1m", "stock_features:volatility_1h"],
    entity_rows=[{"symbol": "AAPL"}, {"symbol": "MSFT"}]
)

# Batch retrieval with point-in-time join
training_data = fs.get_historical_features(
    entity_df=trades_df,
    feature_refs=["stock_features:return_1m", "stock_features:spread"],
    timestamp_column="timestamp"
)
```

## Architecture

```
feature_store/
    ingestion/    # Data ingestion pipelines
    compute/      # Feature transformation
    serving/      # Online/offline serving
    registry/     # Feature metadata
```

## Performance

| Operation | Latency (p99) | Throughput |
|-----------|---------------|------------|
| Online lookup | 0.8 ms | 100K QPS |
| Batch ingest | - | 1M rows/sec |
| Streaming | 50 ms | 500K events/sec |

## License

MIT License

## Author

Dr. Supreeth Mysore
