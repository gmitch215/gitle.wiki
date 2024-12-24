Gitle, by default, uses the default result from `git clone`, or the default branch for dependencies.

You can specify a revision as apart of your provider's function. It supports parameters passed to `git checkout`, which are branches, tags, or commit hashes.

```kotlin
import xyz.gmitch215.gitle.import
import xyz.gmitch215.gitle.https

dependencies {
    import(https("git.example.com/user/repository.git", checkout = "1.0.2"))
    
    implementation("com.example:artifact:1.0.0")
}
```

```kotlin
import xyz.gmitch215.gitle.import
import xyz.gmitch215.gitle.gitlab

dependencies {
    import(gitlab("gitlab.example.com", "user/project/subproject", checkout = "a0b1c2d3e4f5g6h7i8"))
    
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