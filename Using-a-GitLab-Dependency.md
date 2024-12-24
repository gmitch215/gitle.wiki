Gitle supports providing GitLab dependencies, along if they are hosted on a custom server.

Note that the first parameter is for the `server`, which is `gitlab.com`. Use the slug format if you don't have a custom server.

```kotlin
import xyz.gmitch215.gitle.import
import xyz.gmitch215.gitle.gitlab

dependencies {
    import(gitlab("MyUser/MyProject"))
    
    implementation("com.example:artifact:1.0.0")
}
```


```kotlin
import xyz.gmitch215.gitle.import
import xyz.gmitch215.gitle.gitlab

dependencies {
    import(gitlab("gitlab.example.com", "MyUser/MyProject"))
    
    implementation("com.example:artifact:1.0.0")
}
```

## Private Repositories

To access private repositories, you must provide a `loginUsername` and a `token` supported by GitLab for cloning.


```kotlin
import xyz.gmitch215.gitle.import
import xyz.gmitch215.gitle.gitlab

dependencies {
    val loginUsername: String? by project
    val gitlabToken: String? by project

    import(gitlab("gitlab.example.com", "MyUser/Private", loginUsername, gitlabToken))
    
    implementation("com.example:artifact:1.0.0")
}
```