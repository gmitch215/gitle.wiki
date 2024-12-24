You can pass a plain URL to the `import` Gitle function.

```kotlin
import xyz.gmitch215.gitle.import

dependencies {
    import("git.example.org/user/repository/subrepository.git")
    
    implementation("com.example:artifact:1.0.0")
}
```

If you need to specify a revision, use the `http` or `https` function.

> [!WARNING]
> The `http` is marked as deprecated in favor of `https`.
> However, it is provided if you need to access a Git server that is insecure or hosted on the machine.

```kotlin
import xyz.gmitch215.gitle.import
import xyz.gmitch215.gitle.http

dependencies {
    import(http("localhost:8081/user/repository.git", checkout = "2.3.4"))
    
    implementation("com.example:artifact:1.0.0")
}
```

```kotlin
import xyz.gmitch215.gitle.import
import xyz.gmitch215.gitle.https

dependencies {
    import(https("git.example.org/user/repository/subrepository.git", checkout = "2.3.4"))
    
    implementation("com.example:artifact:1.0.0")
}
```