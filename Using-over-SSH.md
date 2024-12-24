Gitle allows you to use SSH dependencies.

```kotlin
import xyz.gmitch215.gitle.import
import xyz.gmitch215.gitle.ssh

dependencies {
    import(ssh("ssh://git@example.com:user/repository.git"))
    
    implementation("com.example:artifact:1.0.0")
}
```

The `ssh` function also allows you to include supported Git provider functions, such as `github`, if you want to clone a GitHub repository over SSH:

```kotlin
import xyz.gmitch215.gitle.github
import xyz.gmitch215.gitle.import
import xyz.gmitch215.gitle.ssh

dependencies {
    import(ssh(github("MyUser", "MyRepository")))
    
    implementation("com.example:artifact:1.0.0")
}
```