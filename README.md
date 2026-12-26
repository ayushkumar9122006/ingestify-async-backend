# Ingestify

**An asynchronous file-processing backend: upload a file, get a job id at once, and follow the work while Celery does it in the background.**

The project is about the pipeline: queues, retries, cancellation, tracing and rate limits.

> **Current scope of processing:** text, CSV, JSON, XML and Markdown files are read and their words counted. For PDF, Word, image and media files, extraction is **simulated**: the page and word counts are estimates from the file size, and the summary is placeholder text. The checksum and file size are real for every type.

## Architecture

```mermaid
flowchart LR
    C[Client] -->|POST /jobs/upload| A[FastAPI]
    A -->|202 + job id| C
    A -->|file| S[(Shared storage)]
    A -->|job record| P[(PostgreSQL)]
    A -->|"urgent or up to 1 MB"| H[[high-priority queue]]
    A -->|other files| D[[default queue]]
    H --> W1[Priority worker<br/>4 processes]
    D --> W1
    D --> W2[Default worker<br/>2 processes]
    W1 & W2 --> S
    W1 & W2 -->|status, results| P
```

Redis is the Celery broker, and Flower shows the queues.

## Features

- **Two queues.** Small or urgent files do not wait behind large ones.
- **Retries.** A failing job is retried after 5, 10 and 20 seconds, then marked `FAILED` with its error.
- **Cancellation.** A pending or running job can be cancelled; the worker also checks for this before and during processing.
- **Tracing.** Each request gets an `X-Request-ID`, which appears in the response, the logs and the worker's task.
- **Rate limit.** Five uploads a minute per IP address, counted in Redis. If Redis is down, uploads are allowed.
- **Statistics** on success rate, processing time and file types.

## Run it

```bash
git clone https://github.com/ayushkumar9122006/ingestify-async-backend.git
cd ingestify-async-backend
docker compose up --build
```

| Service | Address |
|---|---|
| API documentation | <http://localhost:8000/docs> |
| Flower | <http://localhost:5555> |

The compose file uses development passwords. Replace them, and `SECRET_KEY`, before using it anywhere else.

## Try it

```bash
curl -F "file=@notes.txt" http://localhost:8000/api/v1/jobs/upload
```

```bash
curl http://localhost:8000/api/v1/jobs/<job_id>
```

The other routes list jobs (`GET /jobs/`), cancel one (`POST /jobs/{job_id}/cancel`), return statistics and handle accounts. All are described in `/docs`.

## Structure

```text
app/
  api/v1/endpoints/   jobs, analytics, auth
  services/           job routing, file storage, document processing
  workers/            Celery app and task
  core/               settings, database, rate limiter, request ids
  models/, schemas/
tests/
```

Built with FastAPI, Celery, Redis, PostgreSQL 15, SQLAlchemy and Docker Compose.

## Tests

```bash
pip install -r requirements.txt
pytest
```

There are 12 tests covering uploads, queue choice, listing, cancellation, tracing, the rate limit and statistics. Celery and Redis are mocked, so the worker itself is not tested.

## Limitations

- No real extraction for PDF, Word, image or media files. This is the next step.
- The worker includes a fixed 1.5-second pause that stands in for heavy work, so processing times are not a benchmark.
- Accounts exist, but the job routes do not require sign-in.
- The rate limiter trusts `X-Forwarded-For`, so it is only reliable behind a proxy that sets that header.
