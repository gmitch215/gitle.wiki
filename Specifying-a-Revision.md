Gitle, by default, uses the default result from `git clone`, or the default branch for dependencies.

You can specify a revision as apart of your provider's function. It supports parameters passed to `git checkout`, which are branches, tags, or commit hashes.

```kotlin
import xyz.gmitch215.gitle.import
import xyz.gmitch215.gitle.https

dependencies {
    import(https("git.example.com/user/repository.git", checkout = "master"))
    
    implementation("com.example:artifact:1.0.0")
}
```

```kotlin
import xyz.gmitch215.gitle.import
import xyz.gmitch215.gitle.github

dependencies {
    import(github("gmitch215", "gitle", checkout = "master"))
    
    implementation("com.example:artifact:1.0.0")
}
```