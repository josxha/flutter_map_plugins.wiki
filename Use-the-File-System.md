### Details 

This Cache Store is the most basic persistant store and stores the tile images to the file system.
- easy to use
- does not requires additional dependencies (except the `path_provider` package)

### Implementation

```dart
import 'dart:io';

import 'package:dio_cache_interceptor/dio_cache_interceptor.dart';
import 'package:dio_cache_interceptor_file_store/dio_cache_interceptor_file_store.dart';
import 'package:flutter/material.dart';
import 'package:flutter_map/flutter_map.dart';
import 'package:flutter_map_cache/flutter_map_cache.dart';
import 'package:path_provider/path_provider.dart';

class MyMap extends StatefulWidget {
  const MyMap({super.key});

  @override
  State<MyMap> createState() => _MyMapState();
}

class _MyMapState extends State<MyMap> {
  // create the cache store as a field variable
  CacheStore? _cacheStore;

  @override
  void initState() {
    // getTemporaryDirectory() is an asynchronous function
    getTemporaryDirectory().then((dir) {
      // Set the _cacheStore instance and refresh the screen.
      setState(() {
        // Care, that Platform.pathSeparator from dart:io does not work on web.
        _cacheStore = FileCacheStore(
          '${dir.path}${Platform.pathSeparator}FileCacheStore',
        );
      });
    });
    super.initState();
  }

  @override
  Widget build(BuildContext context) {
    // show a loading screen when _cacheStore hasn't been set yet
    if (_cacheStore == null) {
      return const Center(child: CircularProgressIndicator());
    }
    return FlutterMap(
      options: MapOptions(),
      children: [
        TileLayer(
          urlTemplate: 'https://tile.openstreetmap.org/{z}/{x}/{y}.png',
          tileProvider: CachedTileProvider(
            // use the store for your CachedTileProvider instance
            store: _cacheStore!,
          ),
        ),
      ],
    );
  }
}

```