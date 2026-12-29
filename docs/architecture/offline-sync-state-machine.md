<!--
SPDX-License-Identifier: AGPL-3.0-or-later
See ../../NOTICE for original authorship and attribution.
-->

# Offline sync state machine

The PWA saves relief locations, supplies and demands in IndexedDB before
sending them to the API. Each record has its own `syncStatus`. A temporary
connection or infrastructure failure must preserve the local record for retry.

## The four stored values

| `syncStatus` | Meaning for one record |
| --- | --- |
| `pending` | Saved locally and waiting to be sent. |
| `syncing` | Included in a batch that is being sent. |
| `synced` | The sync response accepted this record. It stays on the device. |
| `failed` | The attempt failed or the server rejected this record. Check `lastSyncError` and the sync issues panel. |

**Casing is part of the contract.** Use the lowercase values in
[`LocalSyncStatus`](../../src/db/localTypes.ts). The
[batch builder](../../src/db/offlineQueue.ts) selects the exact strings
`pending` and `failed` from the index. Writing `Pending` can leave a record
out of the next payload. Renaming, recasing or adding states requires
coordinating the stored data, counts, filters and payload builder.

## One successful attempt

`pending` → `syncing` → `synced`

Once the device is online and the API health check succeeds, the
[sync engine](../../src/shared/hooks/useSyncEngine.ts) can start an attempt.
The [sync service](../../src/features/sync/syncService.ts) marks the selected
records `syncing` before posting to `/api/v1/sync/batch`. A new batch gets
a new `clientBatchId`. Each record keeps its `clientOperationId` across retries.

## Recovering from a temporary failure

`syncing` → `failed` → `pending` → `syncing` → `synced`

A timeout, a lost connection or an HTTP error such as 408, 429 or 503 can
interrupt a batch. The PWA records a failure for the affected items and
reports zero business rejections for that failed request.

Before building another batch, three triggers [return recognized transient
failures to `pending`](../../src/db/offlineSyncIssues.ts) and clear the old error.

- **Manual sync** when an operator requests synchronization.
- **Network ready** when both the device and API become available.
- **Periodic sync** on the three-minute cycle while the app is running and ready.

A local storage change can also trigger sync. It skips that preparation step
and observes a cooldown after a failed attempt.

## When the server rejects an item

A business rejection means the API evaluated the operation against its rules.
For example, a partial response can accept a location and reject one supply.
The location becomes `synced`. The supply stays on the device as `failed`
with its own error. Review the reason before retrying.

The issues panel can requeue one failed record or all failed records.
A regular sync can also pick up a `failed` record directly because the batch
builder selects both `pending` and `failed`. A retry alone cannot correct
invalid data.
