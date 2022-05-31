Your project needs to contain multiple source sets. To be precise you need `main`, `debug` and `release`.

## `main` source set

Create a class named `InterceptorFactory` and paste this to the newly created class:

```kotlin
abstract class InterceptorFactory {
    protected abstract val context: Context
    abstract fun create(): Interceptor
}
```

## `debug` source set

1) Switch your project to the debug variant. 
2) Click on "Android" in the top left corner of the Project tab. 
3) Switch to "Project". 
4) Navigate to your module where you've just created the `InterceptorFactory`.
5) Right click on the module and select "New > Directory" and enter `src/debug/java/com/your/package` (ex. `src/debug/java/gecko/ui`).
6) Right click on the module and select "New > Directory" and enter `src/release/java/com/your/package` (ex. `src/debug/java/gecko/ui`).
7) Right click on the newly bottom-most directory created in `debug` source set and create a new class `InterceptorFactoryImpl`
8) Paste following into the newly created file

```kotlin
class InterceptorFactoryDefault(
    override val context: Context
) : InterceptorFactory() {

    override fun create(): Interceptor {
        return GeckoInterceptor(context.geckoAndroid())
    }

}
```

## `release` source set

> Please follow debug source set's step 6)

1) Switch your active variant to `release`
2) Switch to "Project" (as per step 3) in `debug`)
3) Navigate to the release source set and create a new class `InterceptorFactoryImpl` in the same exact package (**!important!**)
4) Paste following into the newly created file

```kotlin
class InterceptorFactoryDefault(
    override val context: Context
) : InterceptorFactory() {

    override fun create(): Interceptor {
        return Interceptor { it.proceed(it.request()) }
    }

}
```

## Back to `main` source set

Locate the OkHttp builder and add Gecko as the last interceptor:

```kotlin
OkHttpClient.Builder()
    .addInterceptor(RandomInterceptor())
    .addInterceptor(AnotherInterceptor())
    .addInterceptor(YetAnotherInterceptor())
    // more interceptors here
    .addInterceptor(InterceptorFactoryDefault(context).create()) // <--
    .build()
```

## Test!

Run `./gradlew assemble` on your project and observe if any errors occur. Nothing? Nice! You're now all set up.

## What did you just do?

You managed to successfully implement Gecko as a Debug only library. There will be **absolutely no trace** of Gecko in your release builds.