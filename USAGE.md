# Cache Utility

A lightweight, in-memory caching utility for TypeScript/JavaScript applications. This module provides a simple yet powerful cache manager with TTL (time-to-live), size limits, and eviction callbacks.

## Features

- **TTL Support**: Automatic expiration of cache entries based on time.
- **Size Limits**: Configurable maximum cache size with LRU-style eviction.
- **Eviction Callbacks**: Register callbacks to handle evicted entries.
- **TypeScript Support**: Fully typed with generics for type safety.
- **Statistics**: Get runtime statistics about cache usage.

## Installation

This is an internal module. Include `cacheManager.ts` in your project.

## Quick Start

```typescript
import { CacheManager } from './cacheManager';

// Create a cache with default options (maxSize: 256, ttlMs: 60000)
const cache = new CacheManager();

// Set a value
cache.set('key1', 'value1');

// Get a value
const value = cache.get('key1'); // 'value1'

// Check if key exists
if (cache.has('key1')) {
  console.log('Key exists');
}

// Delete a key
cache.delete('key1');

// Clear all entries
cache.clear();
```

## API Reference

### Interfaces

#### `CacheOptions`

Configuration options for the cache.

```typescript
interface CacheOptions {
  maxSize: number;  // Maximum number of entries in the cache
  ttlMs: number;    // Time-to-live in milliseconds for each entry
}
```

#### `OnEvictCallback<T>`

Callback function called when an entry is evicted from the cache.

```typescript
type OnEvictCallback<T = any> = (
  key: string,        // The key of the evicted entry
  value: T,           // The value of the evicted entry
  reason: EvictionReason  // Reason for eviction
) => void;
```

### Types

#### `EvictionReason`

Possible reasons for cache entry eviction.

```typescript
type EvictionReason = "expired" | "overflow" | "manual";
```

- `"expired"`: Entry was evicted due to TTL expiration.
- `"overflow"`: Entry was evicted due to cache size limit.
- `"manual"`: Entry was manually deleted.

### Classes

#### `CacheManager<T = any>`

The main cache manager class.

##### Constructor

```typescript
constructor(options?: Partial<CacheOptions>)
```

Creates a new cache manager with optional configuration.

- `options`: Partial configuration options. Defaults to `{ maxSize: 256, ttlMs: 60000 }`.

##### Methods

###### `onEvict(cb: OnEvictCallback<T>): void`

Register a callback that fires whenever an entry is evicted.

- `cb`: The callback function to register.

###### `set(key: string, value: T): void`

Store a value under the given key. Evicts the oldest entry when the cache is full.

- `key`: The key to store the value under.
- `value`: The value to store.

###### `get(key: string): T | undefined`

Retrieve a value by key. Returns `undefined` if the key doesn't exist or has expired.

- `key`: The key to retrieve.
- Returns: The cached value or `undefined`.

###### `has(key: string): boolean`

Check whether a non-expired entry exists for the key.

- `key`: The key to check.
- Returns: `true` if the key exists and is not expired, `false` otherwise.

###### `delete(key: string): boolean`

Remove an entry by key.

- `key`: The key to remove.
- Returns: `true` if the key existed and was removed, `false` otherwise.

###### `clear(): void`

Remove all entries from the cache.

###### `size(): number`

Return the number of entries currently stored.

- Returns: The current number of entries.

###### `keys(): string[]`

Return all keys in the cache.

- Returns: An array of all keys.

###### `getStats(): { size: number; maxSize: number; ttlMs: number }`

Return runtime statistics about the cache.

- Returns: An object with `size`, `maxSize`, and `ttlMs`.

## Examples

### Custom Options

```typescript
const cache = new CacheManager({
  maxSize: 100,
  ttlMs: 300000  // 5 minutes
});
```

### Eviction Callback

```typescript
const cache = new CacheManager();

cache.onEvict((key, value, reason) => {
  console.log(`Evicted ${key} (${reason}):`, value);
});

cache.set('temp', 'data');
// After 60 seconds, it will be evicted and the callback will fire
```

### Statistics

```typescript
const cache = new CacheManager({ maxSize: 10 });

cache.set('a', 1);
cache.set('b', 2);

console.log(cache.getStats()); // { size: 2, maxSize: 10, ttlMs: 60000 }
```

## Notes

- The cache uses a simple Map internally, so keys are compared by reference for objects.
- Eviction on overflow removes the oldest entry (based on insertion order).
- TTL is checked on `get()` calls, not automatically in the background.
- The cache is not thread-safe; use appropriate synchronization in multi-threaded environments.
