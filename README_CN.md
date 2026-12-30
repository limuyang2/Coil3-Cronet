# Coil3-Cronet

[English](README.md) · [Maven Central](https://central.sonatype.com/artifact/io.github.limuyang2/coil3-cronet) · [示例应用](app/src/main/java/com/github/limuyang/coil3_cronet/App.kt) · [MIT 许可](LICENSE)

Coil3-Cronet 让 Android 上的 Coil 3 通过 Cronet 加载网络图片。在 `ImageLoader` 中注册一次，页面里就可以照常使用 `AsyncImage` 或 `ImageView.load`。

Coil 负责图片解码和缓存，[okcronet](https://github.com/limuyang2/okcronet) 通过 [Cronet](https://developer.android.com/develop/connectivity/cronet) 发送请求。Cronet 支持 HTTP/1.1 和 HTTP/2，在服务器和网络条件允许时还可以协商使用基于 QUIC 的 HTTP/3。

## 接入

**1.0.4** 要求应用的 `minSdk` 至少为 24，`compileSdk` 至少为 37.1。AAR 的 JVM 编译目标为 21。SDK 和工具链的配置可以参考[示例应用的构建脚本](app/build.gradle.kts)。

在仓库配置中加入 `google()` 和 `mavenCentral()`。使用 Compose 的应用在 App 模块中添加以下依赖。

```kotlin
dependencies {
    implementation("io.github.limuyang2:coil3-cronet:1.0.4")
    implementation("io.coil-kt.coil3:coil-compose:3.7.0")
    implementation("org.chromium.net:cronet:500.1.0")
    implementation("org.chromium.net:cronet-bundled:500.1.0")
}
```

如果只使用 Android Views，将 `coil-compose` 那一行改为 `implementation("io.coil-kt.coil3:coil:3.7.0")`。

Coil3-Cronet 会传递引入 `coil-network-core:3.7.0` 和 `okcronet:2.1.0`。Cronet 由应用提供，示例中的 `cronet-bundled` 会将原生引擎打包进 APK。

### 从 1.0.3 升级

如果沿用了旧版示例，请把直接声明的 `cronet-api`、`cronet-common` 和 `cronet-embedded` 换成上面的两项 Cronet 依赖。

## 配置图片加载器

让 `Application` 实现 `SingletonImageLoader.Factory`。下面的示例在首次使用时创建一个共享引擎。如果应用已有 `CronetEngine`，可以直接传给 `CronetNetworkFetcherFactory`。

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

在 `AndroidManifest.xml` 中声明网络权限，并在已有的 `<application>` 节点上设置 `android:name`。请将 `.App` 换成应用实际使用的类名。

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />
    <application android:name=".App" />
</manifest>
```

<details>
<summary>在 Application.onCreate() 中使用 SingletonImageLoader.setSafe</summary>

两种注册方式任选其一。使用 `setSafe` 时，请在首次调用 Coil 的图片加载 API 之前完成注册。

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

## 加载图片

Compose 和 Android Views 共用已配置的 `ImageLoader`。将图片的 HTTPS 地址传给 `url` 即可。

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

## 复用已有客户端

如果应用自行构建 `ImageLoader`，在它的 `components { }` 中选择一行注册即可。传入已有的 okcronet 客户端时，图片请求也会经过该客户端的拦截器。

| 应用中已有的对象 | 注册方式 |
| --- | --- |
| `org.chromium.net.CronetEngine` | `add(CronetNetworkFetcherFactory(engine))` |
| `okcronet.CronetClient` | `add(CronetNetworkFetcherFactory(client))` |
| `okcronet.Call.Factory` | `add(CronetNetworkFetcherFactory(factory))` |
| 返回 `okcronet.Call.Factory` 的函数 | `add(CronetNetworkFetcherFactory(callFactory = { provideFactory() }))` |

通过函数提供 `Call.Factory` 时，还可以传入 `cacheStrategy` 和 `connectivityChecker`。如果需要自己构建 Coil 的 `NetworkFetcher.Factory`，可以用 `Call.Factory.asNetworkClient()` 将 okcronet 请求工厂转换为 Coil 的网络客户端。

[工厂函数重载](coil3_cronet/src/main/java/io/github/limuyang2/coil3/cronet/CronetNetworkFetcher.kt) · [Coil 图片加载器文档](https://coil-kt.github.io/coil/image_loaders/)
