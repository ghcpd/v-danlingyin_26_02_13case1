# Cache Utility

Internal caching layer `cacheManager.ts` providing a small in-memory cache with TTL and eviction callbacks.

## 🚀 Quick Start

```ts
import { CacheManager, CacheOptions, EvictionReason, OnEvictCallback } from "./cacheManager";

// optional: override defaults
const options: Partial<CacheOptions> = { maxSize: 500, ttlMs: 5 * 60_000 };
const cache = new CacheManager<string>(options);

// register an eviction callback (fires on expired | overflow | manual)
cache.onEvict((key, value, reason: EvictionReason) => {
  console.log("evicted", { key, value, reason });
});

cache.set("greeting", "hello world");
console.log(cache.get("greeting")); // => "hello world"
console.log(cache.has("greeting")); // => true
console.log(cache.size()); // => 1
console.log(cache.keys()); // => ["greeting"]
console.log(cache.getStats()); // => { size: 1, maxSize: 500, ttlMs: 300000 }

cache.delete("greeting"); // triggers onEvict with reason "manual"
cache.clear(); // wipes all entries
```

> ℹ️ The cache enforces TTL per entry and a max size. When maxSize is reached, the **oldest** entry is evicted with reason `"overflow"`.

---

## ⚙️ Configuration (`CacheOptions` interface)

`CacheOptions` controls memory footprint and freshness. Defaults are applied when omitted.

| option     | type   | default | description |
|------------|--------|---------|-------------|
| `maxSize`  | number | `256`   | Maximum number of entries the cache may hold. When exceeded and inserting a **new** key, the oldest entry is evicted (`EvictionReason` = `"overflow"`). |
| `ttlMs`    | number | `60000` | Time-to-live in milliseconds per entry. When an entry is fetched after its TTL, it is considered **expired**, removed, and `onEvict` is fired with `"expired"`. |

Usage (with type inference):
```ts
const cache = new CacheManager<number>({ maxSize: 10, ttlMs: 10_000 });
```

---

## 📦 Types

### `EvictionReason` (type)
```ts
type EvictionReason = "expired" | "overflow" | "manual";
```
- `"expired"` — entry TTL exceeded on access.
- `"overflow"` — cache reached `maxSize`; oldest entry evicted during `set`.
- `"manual"` — explicit removal via `delete`.

### `OnEvictCallback<T>` (type)
```ts
type OnEvictCallback<T = any> = (key: string, value: T, reason: EvictionReason) => void;
```
Registered via `cache.onEvict(cb)` to observe eviction events.

### `CacheOptions` (interface)
```ts
interface CacheOptions { maxSize: number; ttlMs: number; }
```
See configuration table above for details on `maxSize` and `ttlMs`.

---

## 🧩 `CacheManager<T>` class API

> Source: `cacheManager.ts`

### Constructor
```ts
new CacheManager<T>(options?: Partial<CacheOptions>);
```
Merges provided options with defaults.

### Methods
- **`onEvict(cb: OnEvictCallback<T>): void`** — Register a single eviction callback. Subsequent calls overwrite the previous callback.
- **`set(key: string, value: T): void`** — Insert or replace a value. If `maxSize` reached and `key` is new, evicts **oldest** entry (`EvictionReason` = `"overflow"`).
- **`get(key: string): T | undefined`** — Retrieve a value. If the entry has exceeded `ttlMs`, it is removed and `undefined` is returned (`EvictionReason` = `"expired"`). Refreshes `lastAccessed` timestamp on hit.
- **`has(key: string): boolean`** — Returns `true` if a non-expired entry exists. Internally calls `get` (may evict expired entries).
- **`delete(key: string): boolean`** — Removes an entry if present; returns `true` when an entry was deleted. Triggers `onEvict` with `"manual"`.
- **`clear(): void`** — Clears **all** entries. (No eviction callbacks are fired for bulk clear.)
- **`size(): number`** — Current number of stored entries (including ones not yet expired; `get` purges expired entries lazily).
- **`keys(): string[]`** — Snapshot array of all keys currently stored.
- **`getStats(): { size: number; maxSize: number; ttlMs: number }`** — Lightweight stats for monitoring and debugging.

---

## 🧪 Testing Notes
- Behavior is verified via `vitest`. Run `npm test` to execute documentation tests.

## ✅ Tips & Best Practices
- Prefer **high-cardinality keys** to distribute load if used in larger apps.
- Avoid storing very large values; cache is in-memory.
- `get` performs TTL checks—accessing stale entries purges them. For eager cleanup, periodically call `keys()` and `get()` or implement a sweep.
