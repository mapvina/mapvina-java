<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://avatars.githubusercontent.com/u/282217237?s=400&u=edd583b269cdb491b5775bdf10978cde217b841e&v=4">
    <source media="(prefers-color-scheme: light)" srcset="https://avatars.githubusercontent.com/u/282217237?s=400&u=edd583b269cdb491b5775bdf10978cde217b841e&v=4">
    <img alt="MapVina Logo" src="https://avatars.githubusercontent.com/u/282217237?s=400&u=edd583b269cdb491b5775bdf10978cde217b841e&v=4" width="200">
  </picture>
</p>

# MapVina Java

[![Maven Central geojson](https://img.shields.io/maven-central/v/io.github.mapvina/android-sdk-geojson?label=android-sdk-geojson)](https://central.sonatype.com/artifact/io.github.mapvina/android-sdk-geojson)
[![Maven Central turf](https://img.shields.io/maven-central/v/io.github.mapvina/android-sdk-turf?label=android-sdk-turf)](https://central.sonatype.com/artifact/io.github.mapvina/android-sdk-turf)

This repository hosts the Java utility libraries required by the [MapVina Native Android SDK](https://github.com/mapvina/mapvina-native):

| Module | Maven artifact | Description |
|---|---|---|
| `services-geojson` | `io.github.mapvina:android-sdk-geojson` | GeoJSON serialization and deserialization |
| `services-turf` | `io.github.mapvina:android-sdk-turf` | Turf spatial analysis utilities |

## Usage

Add the dependencies to your `build.gradle`:

```gradle
dependencies {
    implementation 'io.github.mapvina:android-sdk-geojson:1.0.1'
    implementation 'io.github.mapvina:android-sdk-turf:1.0.1'
}
```

Note that the [MapVina Native Android SDK](https://github.com/mapvina/mapvina-native) already pulls in these artifacts transitively — you usually only need to declare them directly when using the utilities standalone.

## Build

This library uses Gradle to build the root and the sub-projects:

```bash
./gradlew clean build
```

## Documentation

- [Android SDK integration guide](https://github.com/mapvina/mapvina-document-android) (Vietnamese) — covers how these utilities fit into the SDK

## License

**MapVina Java** is licensed under the [MIT License](LICENSE).
