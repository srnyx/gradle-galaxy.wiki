There are a number of built-in repositories that you can use so you don't have to memorize URLs or Google them all the time. You can access them via `Repository`, each with a doc with its URL. Unfortunately, due to how it works, `mavenLocal()` could not be integrated as a `Repository`.

## Usage

```kts
repositories {
    // You can continue adding as many as you want
    mavenQuick(Repository.MAVEN_CENTRAL, Repository.SPIGOT)

    // An alias of mavenQuick(...), may conflict with the default maven(...) method
    maven(Repository.JITPACK, Repository.SONATYPE_SNAPSHOTS_OLD)

    // This will add ALL repositories in Repository excluding ESSENTIALS_RELEASES and ESSENTIALS_SNAPSHOTS
    mavenAll(Repository.ESSENTIALS_RELEASES, Repository.ESSENTIALS_SNAPSHOTS)
}

// An alias of repositories.mavenQuick(...) except it doesn't need to be in the repositories block
repository(Repository.PROTOCOL_LIB, Repository.CODE_MC)

// Similar to repository(...) except uses plain URLs instead of Repository
repository("https://repo.triumphteam.dev/releases", "https://nexus.scarsz.me/content/groups/public")

// An alias of repositories.mavenAll(...) except it doesn't need to be in the repositories block
repositoryAll(Repository.ENGINE_HUB, Repository.REDEMPT)
```

# Dependency management

Similar to repository management, there are a few built-in dependencies you can use. However, it only includes Spigot-API, Spigot-NMS, and Paper. There are also some dependency handler methods added to more easily manage implemented dependencies.

## Usage

Using the built-in dependencies is a bit confusing at first, but it'll make more sense the more you use it, here are some examples:

```kts
dependencies {
    // This will add Spigot-API to compile-required dependencies. It will also add all of the necessary repositories and Java version needed for the provided version. project is required as it's used to calculate the repositories and Java version
    compileOnly(spigotAPI(project, "1.8.8"))

    // You can use any sort of dependency configuration desired
    implementation(spigotNMS(project, "1.19.2"))
}
```

Making use of the custom implementation methods is also a bit strange at first, here are some examples of that:

```kts
dependencies {
    // This will add bStats as an implementation dependency, as well as relocate org.bstats to {project.group}.{project.name}.libs.bstats
    // When using {project.name}, it'll first replace any non-alphanumeric (including . and _) with nothing to ensure a valid package
    implementationRelocate(project, "org.bstats:bstats-bukkit:3.0.0")

    // This is the same as above, except instead of relocating de.tr7zw, it'll relocate de.tr7zw.changeme.nbtapi to {project.group}.{project.name}.libs.nbtapi
    implementationRelocate(project, "de.tr7zw:nbt-api:2.11.3", "de.tr7zw.changeme.nbtapi")

   // The same as above, except it will relocate xyz.srnyx.annoyingapi to libs.annoyingapi instead of calculating from & to itself
   implementationRelocate(project, "xyz.srnyx:annoying-api:3.0.1", "xyz.srnyx.annoyingapi", "libs.annoyingapi")
}
```

# Scripts

Oh boy, there are TONS of scripts to make setting up your projects 10x easier! Most of them are geared towards Minecraft, but more will be added in the future.

## Getters

- `hasJavaPlugin()`: This will simply return whether or not the Java plugin (`java`) is applied, mainly used internally
- `hasShadowPlugin()`: This does the same as `hasJavaPlugin()` except with the Shadow plugin (`com.github.johnrengelman.shadow`)
- `getJavaExtension()`: Also used internally, this returns the `java` extension for the Java plugin

## Setters

- `setTextEncoding(encoding: String = "UTF-8")`: UTF-8 is almost always used, so this just makes it a lot easier to set
- `setJavaVersion(version: JavaVersion = JavaVersion.VERSION_1_8)`: Since it's either Java 8 or environment, and environment is default, this defaults to Java 8 and only needs to be set if a project requires a version that isn't the environment's
- `setShadowArchiveClassifier(classifier: String = "")`: This sets the archive/artifact classifier for the Shadow plugin, which is by default `-all`

## Adders

- `addBuildShadowTask()`: This makes the `build` tasks depend on the `shadowJar` task, so that when you run `gradle build`, it uses Shadow
- `addJavadocSourcesJars(javadocClassifier: String? = null, sourcesClassifier: String? = null)`: Includes the Javadoc and sources JAR file when building, allowing their classifiers to be configured (`-javadoc` and `-sources` by default)
- `addReplacementsTask(replacements: Map<String, () -> String> = mapOf("name" to name::toString, "version" to version::toString)`: This is super useful for Spigot plugins for their `plugin.yml`. This will replace all instances of `${property}` with the provided property in all YML resources. The default properties are name and version, but are configurable
- `addCompilerArgs(vararg args: String)`: Adds the specified arguments to java compilation, useful for some JDA (Java Discord API) libraries

## Setups

### `setupPublishing(...)`

A simple task that will set up a semi-advanced configuration of publishing for Maven. It'll apply the `maven-publish` plugin, create a new `MavenPublication` using the specified parameters, and configure it further with the provided configuration

- `groupId`: The groups ID to use when publishing
- `artifactId`: The ID the artifact should use
- `version`: The version being published
- `withJavadocsSourcesJars`: Whether `addJavadocSourcesJars()` should be called or not
- `component`: The `SoftwareComponent` to load from
- `artifacts`: The artifacts that should be published
- `name`: The name of the project
- `description`: The description of the project
- `url`: The URL that leads to the homepage/documentation of the project
- `licenses`: The licenses of the project
- `developers`: Developers & contributors that worked on the project
- `scm`: Source Control Management (SCM) information to be included
- `configuration`: Any other configuration information to be applied (after everything else is set)

**Examples:**
```kts
group = "xyz.srnyx"
version = "3.0.1"
name = "AnnoyingAPI"
description = "General purpose API with tons of features"

// None of the parameters are required, as they can all be grabbed from the project itself
setupPublishing()

// Just a few extra parameters to add more details (don't use DeveloperData.srnyx)
setupPublishing(
    artifactId = "annoying-api",
    url = "https://annoying-api.srnyx.com",
    licenses = listOf(LicenseData.MIT),
    developers = listOf(DeveloperData.srnyx))
```

### `setupMC(...)`

This sets up basically your entire project for Minecraft (although it'll still work for anything else). If Shadow is installed, it'll run `addBuildShadowTask()`

- `group`: The group ID of your project (example: `xyz.srnyx`)
- `version`: The current version of your project (example: `1.0.0`)
- `dependency`: This is mainly meant for the different dependency management methods such as `spigotAPI(...)`, however, any dependency can be used (for `compileOnly`)
- `javaVersion`: The Java version the project should use, leave default/`null` to not set (use environment version)
- `replacements`: The replacement properties that will be expanded onto YML resource files
- `textEncoding`: The text encoding to use when compiling, defaults to UTF-8
- `archiveClassifier`: Sets the archive classifier if the Shadow plugin is applied

**Examples:**
```kts
// group is the only required parameter
setupMC("xyz.srnyx")

// But it's highly recommended to have something like this:
setupMC("xyz.srnyx", "3.0.1", spigotAPI("1.8.8"))
```

### `setupAnnoyingAPI(...)`

- `annoyingAPIVersion`: [The version to use for Annoying API](https://annoying-api.srnyx.com/jitpack)
- *The rest of the parameters come from [`setupMC(...)`](#setupmc)*

**Examples:**
```kts
// Once again, group is required, but so is annoyingAPIVersion
setupAnnoyingAPI("3.0.1", "xyz.srnyx")

// Also, once again, it's recommended to include more:
setupAnnoyingAPI("3.0.1", "xyz.srnyx", "2.0.0", spigotAPI("1.19.2"))
```