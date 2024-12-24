# GitHub Dependency

Gitle allows you to easily add GitHub repositories with the `github` function.

```kotlin
import xyz.gmitch215.gitle.import
import xyz.gmitch215.gitle.github

dependencies {
    import(github("MyUser", "MyArtifact"))
    
    implementation("com.example:artifact:1.0.0")
}
```

## Private Repositories

To access private repositories, you need to pass a [personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token) to the `github` function. It must have permissions to clone the specified repository.

```kotlin
import xyz.gmitch215.gitle.import
import xyz.gmitch215.gitle.github

dependencies {
    val githubToken: String? by project
    import(github("MyUser/PrivateRepository", githubToken))
    
    implementation("com.example:artifact:1.0.0")
}
```

Alternatively, if a `GITHUB_TOKEN` environment variable is available, Gitle will attempt to use that as the access token. This is useful for CI servers.

```kotlin
import xyz.gmitch215.gitle.import
import xyz.gmitch215.gitle.github

dependencies {
    // `GITHUB_TOKEN` exists in the environment
    import(github("MyUser/PrivateRepository"))
    
    implementation("com.example:artifact:1.0.0")
}
```