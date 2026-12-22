# Wikipedia, six builds in a row

A fork of [wikimedia/wikipedia-ios](https://github.com/wikimedia/wikipedia-ios) with one workflow added, for the [iOS build benchmark](https://github.com/xenobox-dev/ios-build-benchmark).

It answers one question: how long does a build take when the one before it has already run? It builds the last six commits that changed Swift code one after the other, as if they had been pushed one by one. The first build finds nothing. Each later one finds what the service kept of the build before it.

| Build | Commit |
|---|---|
| 1 | [e77a47eba](https://github.com/wikimedia/wikipedia-ios/commit/e77a47eba4a0f2ca84977fd5d4d0dd079ba8e2dc) Show the contributor count in the Japanese semantic search example |
| 2 | [817d842ae](https://github.com/wikimedia/wikipedia-ios/commit/817d842ae3d243363d96454eedc66c89ce429e10) Track the semantic search exposure separately from the assignment |
| 3 | [cbc3f94c9](https://github.com/wikimedia/wikipedia-ios/commit/cbc3f94c9b405d538cf90e956992c743f78d8ff7) Assign the semantic search experiment when search opens |
| 4 | [1a10d6b6e](https://github.com/wikimedia/wikipedia-ios/commit/1a10d6b6e1162592f95fbbb7d9e631d5f9d796d3) Skip the semantic search exposure while the entry point is hidden |
| 5 | [e2a11e272](https://github.com/wikimedia/wikipedia-ios/commit/e2a11e2726874b194447896dccdf7a6b2ac6c268) Mark the semantic search exposure sent when the event goes out |
| 6 | [07bfc4298](https://github.com/wikimedia/wikipedia-ios/commit/07bfc429843f01eb080f520f2a111513c020aa5b) Keep editor link searches out of the search instrumentation |

On GitHub a [cache step made for Xcode](https://github.com/irgaly/xcode-cache) keeps the build files between jobs. XenoBox keeps them by itself, so its workflow, xenobox.yml, has the same steps without that one. The commits, the Xcode version (26.6) and the build commands are the same.

The app belongs to its authors. Its code is on the [main](https://github.com/xenobox-dev/benchmark-wikipedia/tree/main) branch, unchanged.
