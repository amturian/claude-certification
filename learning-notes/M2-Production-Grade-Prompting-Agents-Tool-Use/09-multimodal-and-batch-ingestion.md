# 09 – Multimodal and Batch Ingestion

Status: draft; technical review pending.

| Method | When to use | Trade-off |
|---|---|---|
| Inline base64 | One-off image | Larger payload |
| URL | Stable accessible hosted asset | Availability dependency |
| Files API | Reused image/PDF | Upload and file lifecycle; inference still consumes tokens |

For immediate user-visible results, use standard Messages API. For offline high-volume workloads with flexible completion time, consider Message Batches API for lower inference cost. Synchronous requests in a loop are not the Batches API. Requests per batch and tokens per request are different units.

Course image estimate: ceil(width/28) × ceil(height/28) before model-specific resizing/ceilings. Verify formula, model limits, batch limits, pricing, platform support and current Files API status before implementation.

Recall: one-off screenshot; repeated PDF; overnight classification; immediate classification. Distinguish payload transfer from inference token costs.
