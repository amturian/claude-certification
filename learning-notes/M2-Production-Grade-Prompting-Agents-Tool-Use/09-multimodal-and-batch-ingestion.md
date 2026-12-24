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

## File upload versus inference

Upload file bytes in a separate call, receive file_id, then reference it in subsequent message source blocks. The reference avoids re-transmitting the bytes; Claude still processes the referenced content.

Illustration: a 20 MB PDF representing 15,000 input tokens, used in ten independent requests without caching. Repeated raw transfer is 200 MB versus roughly 20 MB plus references with one upload (ignoring base64 and other overhead); PDF input tokens total 150,000 in either case. Bytes are not tokens. Transfer latency may improve; inference latency and cost do not automatically improve.

## Block types and batch lifecycle

- Image: image block; PDF: document block. PDF title and context are optional; no required name field in the supplied course.
- Source options in the course: base64, accessible URL, or file reference, subject to platform support.
- Batch: submit requests, obtain batch ID, poll status, retrieve results. Course limits: 100,000 requests or 256 MB total, whichever comes first; up to 24 hours. Verify current limits before implementation.
- Image token example from course: ceil(1000/28)^2 = 1,296 visual tokens before any model-specific scaling.
- For visual ambiguity, specify how to handle overlap, occlusion and uncertainty.
- The course describes Files API as beta. Beta features may be usable with opt-in headers; historical example: anthropic-beta: files-api-2025-04-14. Current release status, header requirements, SDK namespace and platform support must be checked against https://platform.claude.com/docs/en/build-with-claude/files rather than assumed from course or prior conversation.

## Delayed recall

Explain without notes: why file_id saves bytes but not context tokens; why caching is different; which block type sends a PDF; why a loop of async requests is not the Batches API; how image resizing affects cost.
