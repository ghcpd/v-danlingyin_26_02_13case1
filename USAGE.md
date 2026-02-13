# Cache Utility

A small, in-memory cache utility used by the project. It provides a simple Map-backed cache with TTL (time-to-live), automatic eviction when the cache reaches `maxSize`, and a callback hook for evictions.

Source file: `cacheManager.ts`

This document covers quick usage, configuration options, behavioral details, and examples for the exported `CacheManager` API.

---

## Features ✅

- TTL-based expiration for individual entries
- Bounded size with oldest-entry eviction on overflow
- Eviction callback with reason (`expired` | `overflow` | `manual`)
- Simple synchronous API: `set`, `get`, `has`, `delete`, `clear`, `keys`, `size`, `getStats`

---

## Quick start — example

```ts
import { CacheManager } from './cacheManager';

const cache = new CacheManager<string>({ maxSize: 100, ttlMs: 30_000 });

cache.set('user:1', 'Alice');
console.log(cache.get('user:1')); // 'Alice'

// TTL expiry
setTimeout(() => console.log(cache.get('user:1')), 31_000); // undefined (expired)

// Eviction callback
cache.onEvict((key, value, reason) => {
  console.log(`evicted ${key} (${reason})`, value);
});

// Size limit eviction: oldest entry removed when `maxSize` exceeded
```

---

## Configuration

- `maxSize` (number): maximum number of entries stored before oldest entries are evicted. Default: `256`.
- `ttlMs` (number): time-to-live in milliseconds for each entry. Entries older than `ttlMs` are considered expired and removed on access. Default: `60000` (60 seconds).

You can pass a partial `CacheOptions` object to the `CacheManager` constructor to override these defaults.

---

## Behavioral notes 🔧

- Eviction on overflow removes the oldest-inserted entry (Map insertion order). This is a FIFO-style eviction for size control.
- Expiration is checked at `get()` time — expired entries are removed when accessed.
- `has()` returns `false` for expired or missing entries.
- `clear()` removes all entries immediately (no eviction callbacks are fired by `clear()`).
- The cache is synchronous and intended for single-process in-memory use.

---

## API summary

- `new CacheManager<T>(options?: Partial<CacheOptions>)` — create a cache instance.
- `set(key: string, value: T): void` — store a value; updates timestamps.
- `get(key: string): T | undefined` — returns value if present and not expired.
- `has(key: string): boolean` — true if a non-expired entry exists.
- `delete(key: string): boolean` — remove an entry; returns true if removed.
- `clear(): void` — remove all entries.
- `size(): number` — current number of stored entries.
- `keys(): string[]` — array of keys currently stored.
- `getStats(): { size: number; maxSize: number; ttlMs: number }` — runtime stats.
- `EvictionReason`: union type (`'expired' | 'overflow' | 'manual'`).
- `onEvict(cb: OnEvictCallback<T>): void` — register an eviction callback.

---

## Testing

Run the unit tests with:

```bash
npm test
```

All tests in this repository should pass after updating docs.

---

## When to use this cache

- Short-lived caches where simplicity and low overhead matter
- Caching read-heavy computed values with predictable TTLs

Do not use this for cross-process caching, persistence, or large binary payloads.
