# images.dart Companion Note

## Purpose
This file compares decoding one network image without limits to a warmed, downsampled version.

## Flow
The Broken app loads the 8K-scale image directly 30 times. The Fixed app waits for `precacheImage()`, then uses `cacheWidth` and `cacheHeight` in 30 downsampled network images.

## Key APIs
- `Image.network`: loads and decodes a network image.
- `precacheImage`: warms the image cache before building the list.
- `cacheWidth` and `cacheHeight`: request a smaller decoded image.
- `FutureBuilder`: waits for cache preparation.

## Expected behavior
The Fixed app starts with a loading indicator, decodes less data, and should produce fewer UI-thread decode spikes.

## Common beginner mistakes
- Treating cache dimensions as a forced visual size.
- Pre-caching the same URL repeatedly.
- Assuming network-cache reuse means image decoding is free.

## Practice ideas
- Try cache dimensions around the visible box size.
- Measure a local asset version.
- Replace `FutureBuilder` with a loading placeholder that is useful sooner.
