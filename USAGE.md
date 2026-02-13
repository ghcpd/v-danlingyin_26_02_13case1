# Cache Utility

Internal caching layer with TTL (time-to-live) support and automatic eviction.

## Overview

The `CacheManager` class (exported from `cacheManager.ts`) provides an in-memory key-value cache with configurable size limits and automatic expiration. When the cache reaches its maximum size, the oldest entry is evicted. Entries also expire automatically after their TTL (time-to-live) period.

## Quick Start

```typescript
import { CacheManager } from "./cacheManager";

// Create a cache with default options (maxSize: 256, ttlMs: 60000)
const cache = new CacheManager();

// Store values
cache.set("user:123", { name: "Alice", email: "alice@example.com" });

// Retrieve values
const user = cache.get("user:123");
console.log(user); // { name: "Alice", email: "alice@example.com" }

// Check if a key exists
if (cache.has("user:123")) {
  console.log("User found in cache");
}

// Remove a specific entry
cache.delete("user:123");

// Clear all entries
cache.clear();
```

## API Reference

### CacheOptions

Configuration options for the cache.

**Properties:**
- `maxSize: number` - Maximum number of entries the cache can hold. Default: `256`
- `ttlMs: number` - Time-to-live in milliseconds for each entry. Default: `60000` (60 seconds)

```typescript
const cache = new CacheManager<string>({
  maxSize: 100,
  ttlMs: 5 * 60 * 1000 // 5 minutes
});
```

### CacheManager<T>

Generic cache manager class. The type parameter `T` specifies the type of values stored in the cache.

#### Constructor

```typescript
new CacheManager<T>(options?: Partial<CacheOptions>)
```

Creates a new cache instance with optional configuration. If options are not provided, defaults are used.

#### Methods

##### set(key: string, value: T): void

Store a value under the given key. If the cache is at maximum capacity and the key doesn't already exist, the oldest entry is evicted first.

```typescript
cache.set("session:abc", { userId: 42, token: "xyz" });
```

##### get(key: string): T | undefined

Retrieve a value by key. Returns `undefined` if the entry doesn't exist or has expired. Accessing an entry updates its last-accessed timestamp.

```typescript
const session = cache.get("session:abc");
if (session) {
  // Session exists and is not expired
}
```

##### has(key: string): boolean

Check whether a non-expired entry exists for the given key. Returns `true` if the entry exists and hasn't expired, `false` otherwise.

```typescript
if (cache.has("session:abc")) {
  console.log("Session is active");
}
```

##### delete(key: string): boolean

Remove an entry by key. Returns `true` if the entry existed and was removed, `false` if it didn't exist. Triggers the eviction callback with reason `"manual"`.

```typescript
const removed = cache.delete("session:abc");
```

##### clear(): void

Remove all entries from the cache. Does not trigger eviction callbacks.

```typescript
cache.clear();
```

##### size(): number

Return the number of entries currently stored in the cache.

```typescript
const count = cache.size();
console.log(`Cache contains ${count} entries`);
```

##### keys(): string[]

Return an array of all keys currently in the cache.

```typescript
const allKeys = cache.keys();
console.log("Cached keys:", allKeys);
```

##### getStats(): { size: number; maxSize: number; ttlMs: number }

Return runtime statistics about the cache, including current size, maximum size, and TTL configuration.

```typescript
const stats = cache.getStats();
console.log(`Cache: ${stats.size}/${stats.maxSize} entries, TTL: ${stats.ttlMs}ms`);
```

##### onEvict(cb: OnEvictCallback<T>): void

Register a callback function that fires whenever an entry is evicted from the cache.

```typescript
cache.onEvict((key, value, reason) => {
  console.log(`Evicted ${key} due to ${reason}`);
});
```

### EvictionReason

Type alias for the reason an entry was evicted.

```typescript
type EvictionReason = "expired" | "overflow" | "manual";
```

- `"expired"` - Entry exceeded its TTL
- `"overflow"` - Entry was evicted to make room for new entries (cache at maxSize)
- `"manual"` - Entry was explicitly removed via `delete()`

### OnEvictCallback<T>

Callback function type for eviction notifications.

```typescript
type OnEvictCallback<T = any> = (
  key: string,
  value: T,
  reason: EvictionReason
) => void;
```

## Examples

### Basic Usage

```typescript
import { CacheManager } from "./cacheManager";

const cache = new CacheManager<string>();

cache.set("greeting", "Hello, World!");
console.log(cache.get("greeting")); // "Hello, World!"

setTimeout(() => {
  console.log(cache.get("greeting")); // undefined (expired)
}, 65000); // After default TTL of 60 seconds
```

### Custom Configuration

```typescript
const cache = new CacheManager<number>({
  maxSize: 50,
  ttlMs: 30000 // 30 seconds
});

for (let i = 0; i < 100; i++) {
  cache.set(`item:${i}`, i);
}

console.log(cache.size()); // 50 (only last 50 items retained)
```

### Eviction Monitoring

```typescript
const cache = new CacheManager<any>({
  maxSize: 3,
  ttlMs: 5000
});

cache.onEvict((key, value, reason) => {
  console.log(`[${reason}] Evicted: ${key} = ${JSON.stringify(value)}`);
});

cache.set("a", 1);
cache.set("b", 2);
cache.set("c", 3);
cache.set("d", 4); // Logs: [overflow] Evicted: a = 1

cache.delete("b"); // Logs: [manual] Evicted: b = 2

setTimeout(() => {
  cache.get("c"); // Logs: [expired] Evicted: c = 3
}, 6000);
```

## Source

See `cacheManager.ts` for the complete implementation.
