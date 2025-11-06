# 🎥 Video Downloader & Converter – Distributed System Design

This system enables users to download videos from external URLs (like YouTube), choose resolutions, and convert them into required formats (video/audio/DASH).  
It uses **microservices, queues, Redis tracking, and Server-Sent Events (SSE)** for a reliable, real-time workflow.

---

## 🧩 **Architecture Overview**

<img width="1550" height="692" alt="image" src="https://github.com/user-attachments/assets/9bd43c62-fae4-4ca5-8cf4-e47b4439219e" />

---

### 🏗️ Components
| Component | Role |
|------------|------|
| **Client** | Sends URL and selects format/resolution. Receives real-time progress updates via SSE. |
| **HTTP Server** | Entry point for client requests. Generates pre-signed S3 URLs, manages SSE connections, and pushes jobs into RabbitMQ. |
| **RabbitMQ Cluster** | Acts as a distributed message broker. Handles reliable queueing of video processing jobs and buffering tasks. |
| **Decoder Worker** | Downloads and decodes video chunks from the pre-signed S3 URL. Pushes raw data to buffer queue. |
| **Buffer Data Queue** | Temporary holding area for decoded video/audio chunks before encoding. |
| **Encoder Worker** | Converts buffered chunks into target formats (video/audio/DASH) and uploads the final output to S3. |
| **Redis Pub/Sub** | Publishes live job status to the HTTP server for real-time SSE updates. |
| **Redis Progress Tracker** | Tracks progress of each job (chunks processed, current stage, error state). Enables crash recovery and resuming. |
| **Database** | Stores metadata of completed jobs — user, input URL, output file paths, duration, formats, etc. |
| **S3 (Pre-signed URLs)** | Used for both uploading and fetching intermediate/final video data securely. |

---

## ⚙️ **Workflow**

1. **Client Request**
   - User pastes a video URL and selects desired format (e.g., 1080p MP4).
   - HTTP server validates and generates **pre-signed S3 URLs** for temporary uploads.

2. **Job Creation**
   - The server creates a new **job ID** and stores it in Redis Progress Tracker:
     ```json
     job:1234 -> {
       "status": "queued",
       "stage": "waiting",
       "processed_chunks": 0,
       "total_chunks": 0
     }
     ```
   - The job is then pushed to **RabbitMQ**.

3. **Decoding Stage**
   - The **Decoder Worker** picks up the job.
   - Downloads from source URL, decodes into chunks, and uploads each chunk to a **buffer queue**.
   - Updates progress to **Redis Tracker**:
     ```
     HSET job:1234 processed_chunks 45 stage "decoding"
     PUBLISH job:updates '{"job_id":"1234","progress":45}'
     ```

4. **Encoding Stage**
   - The **Encoder Worker** consumes from the **buffer queue**.
   - Encodes chunks into requested formats.
   - Uploads completed segments to the **pre-signed S3 URL**.
   - Updates the progress in Redis and pushes real-time status via Pub/Sub.

5. **Completion**
   - Once encoding is complete, encoder updates Redis:
     ```
     HSET job:1234 status "completed" stage "uploading" s3_url "<output>"
     ```
   - Publishes completion event → HTTP server → SSE → Client.

6. **Client Updates**
   - The client receives **Server-Sent Events (SSE)** in real time:
     ```
     data: {"job_id":"1234","progress":85,"stage":"encoding"}
     ```
   - Displays a live progress bar until 100%.

---

## 💾 **Redis Job Progress Tracker**

Each job has its own Redis hash key:
```
job:<job_id>
 ├── status: queued | processing | completed | failed
 ├── stage: decoding | encoding | uploading
 ├── processed_chunks: N
 ├── total_chunks: M
 ├── last_updated: <timestamp>
 ├── s3_url: <output_path>
```

### Features
- Fast updates per chunk (HINCRBY operations)
- Worker resume support on crash
- Automatic expiry after N hours using `EXPIRE`
- Real-time publish to SSE

---

## ⚡ **Crash Recovery**

When a worker dies mid-processing:
1. New worker reads progress from `job:<id>` in Redis.
2. Determines last processed chunk index.
3. Resumes from that chunk instead of restarting.
4. Redis ensures **atomic updates** → prevents double processing.

RabbitMQ ensures job persistence even if workers go offline temporarily.

---

## 🚀 **Real-Time Communication**
- Redis **Pub/Sub** is used for emitting progress messages.
- The **HTTP Server** subscribes to Redis channels and streams updates via **SSE** to connected clients.
- SSE guarantees continuous updates without reloading the page.

---

## ⚖️ **Bottlenecks & How They’re Handled**

| Bottleneck | Cause | Mitigation |
|-------------|--------|-------------|
| **Network latency** | Large video downloads | Chunked transfer + async download workers |
| **Worker crash / restart** | Hardware or code failure | Redis Progress Tracker restores state and resumes from last chunk |
| **Queue overflow** | Too many jobs | RabbitMQ clustering + consumer scaling |
| **I/O bottleneck (S3 upload)** | Parallel uploads | Pre-signed URLs + async multipart uploads |
| **Memory overload in workers** | Large video chunks | Stream-based processing and buffer limits |
| **Slow client updates** | Polling inefficiency | Switched to Server-Sent Events (SSE) with Redis Pub/Sub |
| **Duplicate processing** | Concurrent worker reads | RabbitMQ message acknowledgment (ACK/NACK) and Redis locking |

---

## 🧮 **Scalability**

- **Horizontal scaling**: Add more Decoder/Encoder workers.
- **Stateless HTTP server**: Easy to scale across multiple instances.
- **Distributed Redis and RabbitMQ clusters** for fault tolerance.
- **Chunk-based processing** enables fine-grained load balancing.

---

## ✅ **Key Benefits**

- Real-time user updates (no polling)
- Resumable jobs even after worker crash
- Reliable, message-driven pipeline
- Fast progress tracking (Redis)
- Secure file handling (S3 presigned URLs)
- Modular design — easily extendable to add thumbnails, captions, etc.

---

## 🧰 **Tech Stack**
- **Backend**: FastAPI / Node.js (Express)
- **Message Queue**: RabbitMQ
- **Cache & Tracker**: Redis
- **Storage**: AWS S3
- **Database**: PostgreSQL / MongoDB (for metadata)
- **Frontend**: React (with SSE client)

---

## 🪶 **Example SSE Update**
```json
data: {
  "job_id": "1234",
  "status": "processing",
  "stage": "encoding",
  "progress": 78,
  "remaining_time": "00:01:12"
}
```

---
