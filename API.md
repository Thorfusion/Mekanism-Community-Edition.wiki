The Mekanism CE `API` classifier supplies the compile-time API for Forge add-ons on Minecraft 1.7.10 and 1.12.2. For a playable pack, install the matching Core and module jars or the combined `ALL` jar. [[Modpack guide|Modpack-guide]]

## Maven repositories

| Build | Download repository | Available versions |
| --- | --- | --- |
| Releases | `https://mavenfiles.thorfusion.com/thorfusion/` | [Release metadata](https://mavenfiles.thorfusion.com/thorfusion/mekanism/Mekanism-Community-Edition/maven-metadata.xml) |
| Development builds | `https://mavenfiles.thorfusion.com/dev/` | [Development metadata](https://mavenfiles.thorfusion.com/dev/mekanism/Mekanism-Community-Edition/maven-metadata.xml) |

The coordinates are `mekanism:Mekanism-Community-Edition:<minecraft-version>-<ce-version>:<classifier>`. A development build includes its build suffix in the version. Pin the full version when distributing a pack so that everyone downloads the same files.

## Gradle example

This example targets the published 1.12.2 release.

```groovy
repositories {
    maven { url = uri('https://mavenfiles.thorfusion.com/thorfusion/') }
}

dependencies {
    compileOnly 'mekanism:Mekanism-Community-Edition:1.12.2-9.12.17:API'
}
```

For the published 1.7.10 release, use `mekanism:Mekanism-Community-Edition:1.7.10-9.10.52:API`. Older ForgeGradle projects that declare dependencies with `compile` can use the same coordinate. To test a specific development build, use the development repository above and the full version from its metadata.

Examples of add-ons using the CE API include [TerralizationCompat](https://github.com/Thorfusion/TerralizationCompat) and [Titanpower](https://github.com/Thorfusion/Titanpower).
