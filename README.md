# Nominatim Geocoding Pipeline

An asynchronous Python pipeline to geocode millions of addresses using a self-hosted **Nominatim + PostgreSQL** server.  
Designed for large-scale address-to-latitude/longitude conversion with high efficiency, batching, and fault tolerance.

---

## 🚀 Features
- Geocode **millions of addresses** efficiently (~4M tested).
- Uses **asyncio + aiohttp** for concurrent requests.
- Processes addresses in **batches** to avoid server overload.
- Implements **retry mechanism** for failed lookups.
- Stores results in CSV/JSON with **latitude & longitude**.
- Optimized with **PgBouncer connection pooling** for PostgreSQL.

---