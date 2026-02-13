# Cache Utility

Internal caching layer implemented in `cacheManager.ts`.

## Quick Start

```ts
import {
  CacheManager,
  type CacheOptions,
  type EvictionReason,
  type OnEvictCallback,
} from "./cacheManager";

// Initialize with partial CacheOptions — defaults are maxSize: 256, ttlMs: 60_000
const cache = new CacheManager<string>({ maxSize: 128, ttlMs: 30_000 });

// Optional: observe evictions (reasons: "expired" | "overflow" | "manual")
cache.onEvict((key, value, reason) => {
  console.log({ key, value, reason });
});

// Basic CRUD
cache.set("token", "abc123");
const token = cache.get("token"); // => "abc123" until TTL expires
const exists = cache.has("token"); // TTL-aware check

// Removal
cache.delete("token"); // returns true if it existed
cache.clear(); // purge everything

// Introspection
cache.set("foo", "bar");
console.log(cache.size()); // current entry count
console.log(cache.keys()); // iterable of keys in insertion order
console.log(cache.getStats()); // { size, maxSize, ttlMs }
```

> ℹ️ **TTL behavior**: Expiration is enforced lazily on `get`/`has`. When TTL has passed, the entry is deleted and the eviction callback (if registered) runs with reason `"expired"`.

## Public API Reference

### `CacheManager<T>` (class)
A small, in-memory cache with TTL and bounded size. Uses a `Map` internally; eviction on overflow removes the oldest key (FIFO by insertion order).

**Constructor**
- `new CacheManager(options?: Partial<CacheOptions>)`
  - `options.maxSize` (number): maximum live entries; defaults to **256**. When exceeded, the oldest entry is evicted with reason `"overflow"`.
  - `options.ttlMs` (number): time-to-live in milliseconds per entry; defaults to **60_000**.

**Instance Methods**
- `set(key: string, value: T): void`
  - Adds or replaces a value. If the cache is full and the key is new, evicts the oldest entry (`EvictionReason = "overflow"`).
- `get(key: string): T | undefined`
  - Retrieves the value. If the entry is expired, it is removed, `onEvict` is triggered with reason `"expired"`, and `undefined` is returned.
- `has(key: string): boolean`
  - TTL-aware existence check; internally calls `get`, so it also cleans up expired entries.
- `delete(key: string): boolean`
  - Removes an entry if present; triggers `onEvict` with reason `"manual"`.
- `clear(): void`
  - Removes all entries (no eviction callbacks are fired for `clear`).
- `size(): number`
  - Returns the current number of stored entries.
- `keys(): string[]`
  - Returns an array of keys in insertion order.
- `getStats(): { size: number; maxSize: number; ttlMs: number }`
  - Returns runtime stats, including the configured `maxSize` and `ttlMs`.
- `onEvict(cb: OnEvictCallback<T>): void`
  - Registers a single eviction callback. Subsequent calls overwrite the previous callback.

### `CacheOptions` (interface)
Configuration object accepted by `CacheManager`.
- `maxSize: number` — maximum number of entries before triggering an `"overflow"` eviction.
- `ttlMs: number` — time-to-live per entry in milliseconds. Checked on `get`/`has`.

### `EvictionReason` (type)
Union of string literals indicating why an entry was removed:
- `"expired"` — TTL elapsed; removal occurs during `get`/`has`.
- `"overflow"` — capacity reached; oldest entry evicted during `set` of a new key.
- `"manual"` — explicit removal via `delete`.

### `OnEvictCallback<T>` (type)
Function signature invoked when an entry is evicted:
```ts
(key: string, value: T, reason: EvictionReason) => void
```

## Additional Notes
- **Thread safety**: This is an in-memory, single-process cache. It is not distributed.
- **Performance**: `Map` operations are O(1). TTL enforcement is lazy; consider periodic reads or a sweeper if you need eager cleanup.
- **Typing**: `CacheManager<T>` is generic; specify `T` to get typed values back from `get`.
