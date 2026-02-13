# Cache Utility

A lightweight, in-memory cache manager with TTL (time-to-live) support, automatic eviction, and configurable size limits. Exported from `cacheManager.ts`.

## Overview

The `CacheManager` class provides a type-safe, generic caching solution with the following features:

- **TTL Support**: Entries automatically expire after a configurable time interval
- **Eviction Callbacks**: Register callbacks to monitor when entries are removed
- **Size Limits**: Enforce maximum cache size with overflow eviction (oldest entry removed first)
- **Type Safety**: Full TypeScript support with generics for type-safe value storage

## Installation

Import from `cacheManager.ts`:

```typescript
import { CacheManager, CacheOptions, EvictionReason, OnEvictCallback } from './cacheManager';
```

## Core Concepts

### CacheOptions

Configuration interface for creating a `CacheManager` instance:

```typescript
interface CacheOptions {
  maxSize: number;    // Maximum number of entries (default: 256)
  ttlMs: number;      // Time-to-live in milliseconds (default: 60,000ms)
}
```

- **maxSize**: When the cache reaches this limit, the oldest entry is evicted on the next insertion.
- **ttlMs**: Entries older than this duration are automatically expired when accessed.

### EvictionReason

Enumeration of reasons why an entry was removed from the cache:

```typescript
type EvictionReason = "expired" | "overflow" | "manual";
```

- **expired**: Entry exceeded its TTL and was removed on access
- **overflow**: Cache reached `maxSize` and entry was evicted to make room
- **manual**: Entry was explicitly deleted via `delete()` or `clear()`

### OnEvictCallback

Callback function signature fired whenever an entry is evicted:

```typescript
type OnEvictCallback<T = any> = (
  key: string,
  value: T,
  reason: EvictionReason
) => void;
```

## API Reference

### Constructor

```typescript
const cache = new CacheManager<string>({ maxSize: 512, ttlMs: 120_000 });
```

Create a new cache with optional `CacheOptions`. Uses default options if not provided.

### set(key: string, value: T): void

Store a value in the cache. If the cache is full, the oldest entry is evicted.

```typescript
cache.set('user:123', { name: 'Alice', email: 'alice@example.com' });
```

### get(key: string): T | undefined

Retrieve a value by key. Returns `undefined` if the key doesn't exist or has expired.

```typescript
const user = cache.get('user:123');
if (user) {
  console.log(user.name);
}
```

### has(key: string): boolean

Check if a non-expired entry exists for the given key.

```typescript
if (cache.has('user:123')) {
  console.log('User is cached');
}
```

### delete(key: string): boolean

Manually remove an entry from the cache. Returns `true` if the entry existed, `false` otherwise.

```typescript
const deleted = cache.delete('user:123');
```

### clear(): void

Remove all entries from the cache at once.

```typescript
cache.clear();
```

### size(): number

Get the current number of entries in the cache.

```typescript
console.log(`Cached entries: ${cache.size()}`);
```

### keys(): string[]

Get all keys currently stored in the cache (excluding expired entries).

```typescript
const allKeys = cache.keys();
```

### onEvict(cb: OnEvictCallback<T>): void

Register a callback to be called whenever an entry is evicted. Useful for cleanup, logging, or updating external state.

```typescript
cache.onEvict((key, value, reason) => {
  console.log(`Evicted ${key} (${reason})`);
});
```

### getStats(): { size: number; maxSize: number; ttlMs: number }

Return runtime statistics about the cache configuration and current state.

```typescript
const stats = cache.getStats();
console.log(`Cache: ${stats.size}/${stats.maxSize} entries, TTL: ${stats.ttlMs}ms`);
```

## Usage Examples

### Basic Caching

```typescript
import { CacheManager } from './cacheManager';

const cache = new CacheManager<string>({ maxSize: 100, ttlMs: 30_000 });

cache.set('greeting', 'Hello, World!');
console.log(cache.get('greeting')); // "Hello, World!"
console.log(cache.has('greeting')); // true
```

### With Eviction Monitoring

```typescript
const cache = new CacheManager<any>({ maxSize: 50, ttlMs: 60_000 });

cache.onEvict((key, value, reason) => {
  if (reason === 'expired') {
    console.log(`Session expired: ${key}`);
  } else if (reason === 'overflow') {
    console.log(`Evicted oldest entry: ${key}`);
  }
});

cache.set('session:abc', { userId: 123 });
```

### Generic Type Safety

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

const userCache = new CacheManager<User>({ maxSize: 200, ttlMs: 120_000 });

userCache.set('user:1', { id: 1, name: 'Alice', email: 'alice@example.com' });
const user = userCache.get('user:1'); // Type: User | undefined
if (user) {
  console.log(user.name); // Type-safe access
}
```

### Cache Statistics

```typescript
const cache = new CacheManager({ maxSize: 1000 });

cache.set('a', 1);
cache.set('b', 2);

const stats = cache.getStats();
console.log(stats); // { size: 2, maxSize: 1000, ttlMs: 60000 }
```

## Default Configuration

If no options are provided, the cache uses:

```typescript
{
  maxSize: 256,    // Maximum 256 entries
  ttlMs: 60_000    // 60 second expiration
}
```

## Notes

- Expired entries are only removed when accessed (lazy eviction).
- The oldest entry (by creation time) is evicted on overflow, not by last access time.
- All callbacks are executed synchronously during the operation that triggered the eviction.
