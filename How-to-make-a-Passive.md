<h3><a href="https://github.com/Dplayend/Just-Leveling/wiki/How-to-make-a-Passive#description" target="_blank">1. Implement Just Leveling to your mod</a></h3>
Insert this into your build.gradle
<pre>
<span class="pl-en">repositories</span> {
    maven {
        url "https://cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }
}
</pre>
<pre>
dependencies {
    // Forge dependencies
    minecraft "net.minecraftforge:forge:${minecraft_version}-${forge_version}"
    // Just Leveling
    implementation fg.deobf("curse.maven:JustLeveling-923753:4805228")
}
</pre>
