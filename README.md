# Coil3-Cronet

[中文](README_CN.md) · [Maven Central](https://central.sonatype.com/artifact/io.github.limuyang2/coil3-cronet) · [Sample app](app/src/main/java/com/github/limuyang/coil3_cronet/App.kt) · [MIT license](LICENSE)

Coil3-Cronet lets Coil 3 load network images through Cronet on Android. Register the fetcher once on your `ImageLoader`, then use `AsyncImage` or `ImageView.load` as usual.

Coil handles image decoding and caching. [okcronet](https://github.com/limuyang2/okcronet) sends requests through [Cronet](https://developer.android.com/develop/connectivity/cronet), which supports HTTP/1.1 and HTTP/2. When the server and network allow it, Cronet can also negotiate HTTP/3 over QUIC.

## Installation

Version **1.0.4** requires `minSdk` 24 or higher and `compileSdk` 37.1 or higher. The AAR targets JVM 21. See the [sample Gradle configuration](app/build.gradle.kts) for the SDK and toolchain settings.

Enable `google()` and `mavenCentral()` in your repository settings. For a Compose app, add these dependencies to the app module.

```kotlin
dependencies {
    implementation("io.github.limuyang2:coil3-cronet:1.0.4")
    implementation("io.coil-kt.coil3:coil-compose:3.7.0")
    implementation("org.chromium.net:cronet:500.1.0")
    implementation("org.chromium.net:cronet-bundled:500.1.0")
}
```

For a Views-only app, replace the `coil-compose` line with `implementation("io.coil-kt.coil3:coil:3.7.0")`.

Coil3-Cronet brings in `coil-network-core:3.7.0` and `okcronet:2.1.0` transitively. The app supplies Cronet. In this example, `cronet-bundled` packages the native engine in the APK.

### Upgrading from 1.0.3

If you used the previous example, replace the three direct dependencies on `cronet-api`, `cronet-common`, and `cronet-embedded` with the two Cronet dependencies above.

## Configure the image loader

Implement `SingletonImageLoader.Factory` on your `Application`. The example creates one engine on first use. If your app already has a `CronetEngine`, pass it to `CronetNetworkFetcherFactory` directly.

```kotlin
import android.app.Application
import android.content.Context
import coil3.ImageLoader
import coil3.SingletonImageLoader
import coil3.request.crossfade
import io.github.limuyang2.coil3.cronet.CronetNetworkFetcherFactory
import org.chromium.net.CronetEngine

class App : Application(), SingletonImageLoader.Factory {
    private val engine by lazy {
        CronetEngine.Builder(this).enableQuic(true).build()
    }

    override fun newImageLoader(context: Context): ImageLoader =
        ImageLoader.Builder(context)
            .crossfade(true)
            .components {
                add(CronetNetworkFetcherFactory(engine))
            }
            .build()
}
```

Declare the internet permission in `AndroidManifest.xml` and set `android:name` on the existing `<application>` element. Adjust `.App` to match your application class.

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />
    <application android:name=".App" />
</manifest>
```

<details>
<summary>Alternative setup with SingletonImageLoader.setSafe</summary>

Choose one registration method. If you configure Coil in `Application.onCreate()`, call `setSafe` before the first use of Coil.

```kotlin
import android.app.Application
import coil3.ImageLoader
import coil3.SingletonImageLoader
import io.github.limuyang2.coil3.cronet.CronetNetworkFetcherFactory
import org.chromium.net.CronetEngine

class App : Application() {
    override fun onCreate() {
        super.onCreate()
        SingletonImageLoader.setSafe { context ->
            val engine = CronetEngine.Builder(context).enableQuic(true).build()
            ImageLoader.Builder(context)
                .components { add(CronetNetworkFetcherFactory(engine)) }
                .build()
        }
    }
}
```

</details>

## Load an image

Both examples use the singleton `ImageLoader`. Pass an HTTPS image URL as `url`.

### Jetpack Compose

```kotlin
import androidx.compose.runtime.Composable
import coil3.compose.AsyncImage

@Composable
fun Avatar(url: String, description: String) {
    AsyncImage(model = url, contentDescription = description)
}
```

### Android Views

```kotlin
import android.widget.ImageView
import coil3.load

fun showAvatar(view: ImageView, url: String) {
    view.load(url)
}
```

## Reuse an existing client

If you already build your own `ImageLoader`, add one of these calls to its `components { }` block. Passing your existing okcronet client also applies its interceptors to image requests.

| Available in your app | Registration |
| --- | --- |
| `org.chromium.net.CronetEngine` | `add(CronetNetworkFetcherFactory(engine))` |
| `okcronet.CronetClient` | `add(CronetNetworkFetcherFactory(client))` |
| `okcronet.Call.Factory` | `add(CronetNetworkFetcherFactory(factory))` |
| A provider that returns `okcronet.Call.Factory` | `add(CronetNetworkFetcherFactory(callFactory = { provideFactory() }))` |

The provider overload also accepts `cacheStrategy` and `connectivityChecker`. To build your own Coil `NetworkFetcher.Factory`, use `Call.Factory.asNetworkClient()` to adapt an okcronet factory.

[Factory overloads](coil3_cronet/src/main/java/io/github/limuyang2/coil3/cronet/CronetNetworkFetcher.kt) · [Coil image loaders](https://coil-kt.github.io/coil/image_loaders/)
