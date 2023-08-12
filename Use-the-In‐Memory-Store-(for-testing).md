### Details

The In-Memory Story keeps it cached tiles in memory and starts empty on every app start or hot restart.

- easiest to use
- not persistent

### Implementation

```dart
// create the cache store as a field variable
final _cacheStore = MemCacheStore();

@override
Widget build(BuildContext context) {
  return FlutterMap(
    options: MapOptions(),
    children: [
      TileLayer(
        urlTemplate: 'https://tile.openstreetmap.org/{z}/{x}/{y}.png',
        tileProvider: CachedTileProvider(
          // use the store for your CachedTileProvider instance
          store: _cacheStore,
        ),
      ),
    ],
  );
}
```