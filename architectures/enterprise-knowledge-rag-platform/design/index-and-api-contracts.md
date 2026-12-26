# Index Schema and API Contracts — Knowledge Platform

## Logical index schema
| Field | Type | Purpose |
|---|---|---|
| id | String key | Stable source-document-chunk key |
| sourceDocumentId | String/filterable | Source identity |
| sourceUri | String | Citation target |
| sourceSystem | String/filterable | Connector |
| title | String/searchable | Title |
| content | String/searchable | Chunk text |
| contentVector | Vector | Embedding, dimensions match model |
| chunkNumber | Integer | Chunk ordering |
| sourceVersion | String | Source revision |
| sourceModifiedUtc | DateTime | Freshness |
| classification | String/filterable | Data classification |
| tenantOrPartition | String/filterable | Isolation key where required |
| allowedPrincipals | String collection/filterable | ACL principals for security-trimming pattern |
| ownerId | String | Content owner |
| retentionUntil | DateTime | Lifecycle |
| language | String | Language |

This is a logical schema. Validate vector configuration, API version, ACL support and field capabilities against selected service.

## Retrieval API
POST /v1/knowledge/query. Request contains query, approved filters, top and opaque correlation ID. Identity is established from validated auth context, not a userId supplied in request. Response contains only authorized chunks, source IDs/URIs, version, score, freshness and retrieval policy version.

## Ingestion event
Use a versioned CloudEvents-compatible envelope with event ID, source, type, subject, time and minimal data (sourceDocumentId, sourceVersion, changeType, classification). Do not broadcast document bodies or full ACL lists.

## ACL pattern selection
| Pattern | Appropriate when | Validate |
|---|---|---|
| Native document-level access | Source/API version explicitly supported | Permission subset, GA/preview, region, ingestion semantics |
| Delegated source retrieval | Source supports caller-delegated access | Token flow, latency, throttling and source availability |
| Security trimming filters | ACL metadata can be reliably synchronized | Group expansion, ACL lag, filter bypass, deletions |
| Index partition by security domain | Strong isolation needed | Cost and operational scale |

## API controls
Validate token audience/scopes; allowlist filters; reject raw user-supplied OData; cap query size/top-k; rate-limit; timeout; correlate. Ingestion uses idempotent upsert keyed by source ID/version. Deletion events are durable and monitored to completion.
