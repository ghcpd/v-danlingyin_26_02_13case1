# Cache Utility

A lightweight in-memory cache implementation used across the project. Provides a generic `CacheManager` class with configurable maximum size and TTL (time‑to‑live) for entries. Designed for simple scenarios where manual eviction callbacks and statistics are useful.

## Installation

The cache code is included directly via `cacheManager.ts`. Import the types and class from that module:

```ts
import { CacheManager, CacheOptions, EvictionReason, OnEvictCallback } from "./cacheManager";
```

## Public API

### `CacheManager<T>`

Generic class representing the cache. Accepts any value type.

#### Constructor

```ts
new CacheManager<T>(options?: Partial<CacheOptions>)
```

- `options.maxSize` – maximum number of entries (defaults to 256).
- `options.ttlMs` – time to live in milliseconds (defaults to 60000).

#### Methods

- `set(key: string, value: T): void` – store a value under the given key. Evicts the oldest entry if the cache is full.
- `get(key: string): T | undefined` – retrieve a value, returning `undefined` if missing or expired.
- `has(key: string): boolean` – check for presence of a non-expired entry.
- `delete(key: string): boolean` – remove an entry, returning true if it existed.
- `clear(): void` – remove all entries.
- `size(): number` – current number of stored entries.
- `keys(): string[]` – list of keys currently in the cache.
- `getStats(): { size: number; maxSize: number; ttlMs: number }` – return runtime statistics.
- `onEvict(cb: OnEvictCallback<T>): void` – register a callback invoked when entries are evicted (`expired`, `overflow`, `manual`).

### `CacheOptions` (interface)

Defines options for cache construction.

- `maxSize: number` – capacity limit.
- `ttlMs: number` – entry time‑to‑live in milliseconds.

### `EvictionReason` (type)

Union `'expired' | 'overflow' | 'manual'` indicating why an entry was removed.

### `OnEvictCallback<T = any>` (type)

Signature for eviction callbacks: `(key: string, value: T, reason: EvictionReason) => void`.

## Example

```ts
import { CacheManager } from "./cacheManager";

const cache = new CacheManager<string>({ maxSize: 100, ttlMs: 5000 });
cache.onEvict((k, v, reason) => {
  console.log(`Evicted ${k} (${reason})`);
});

cache.set("foo", "bar");
console.log(cache.get("foo")); // "bar"
```

The cache file `cacheManager.ts` contains the source implementation.

## Notes

- Entries automatically expire after `ttlMs`.
- When the cache reaches `maxSize`, the oldest entry is evicted to make room.
- Callbacks registered with `onEvict` are optional and useful for logging or cleanup.
