# High-Frequency Market Data Ingestion Engine

A low-latency, real-time market data ingestion layer built in Rust. This system connects to high-frequency live market feeds via WebSockets, processes streaming data concurrently, maintains an in-memory Limit Order Book (LOB), and calculates execution metrics with microsecond precision.

Inspired by real-world infrastructure challenges found in Quantitative Trading firms and high-throughput Edge environments.

## 🏛️ Architecture & Core Concepts

- **Asynchronous Ingestion Engine:** Powered by `tokio`, leveraging a multi-threaded work-stealing scheduler to handle high-density streaming loops without blocking.
- **Zero-Copy Binary/JSON Parsing:** Streamlined deserialization of live tick feeds directly into stack-allocated structures using `serde` to minimize Heap allocations and avoid Garbage Collection pressure.
- **Lock-Free / Shared-State Concurrency:** Efficient state distribution using atomic references (`Arc`) and specialized synchronization primitives (`RwLock`) to allow concurrent reads from trading models while writing updates.
- **Backpressure & Failover Management:** Manual stream flow control and automatic reconnection logic with exponential backoff to recover gracefully when WebSocket feeds drop.

## 🛠️ Tech Stack

- **Language:** Rust (Stable)
- **Asynchronous Runtime:** `tokio`
- **Networking/WebSockets:** `tokio-tungstenite` / `futures-util`
- **Serialization/Deserialization:** `serde` / `serde_json`
- **Data Structures:** `std::collections::BTreeMap` (for predictable $O(\log n)$ Order Book sorting)
