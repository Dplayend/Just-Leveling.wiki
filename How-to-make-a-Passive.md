<h3><a href="https://github.com/Dplayend/Just-Leveling/blob/main/Passive%20Example/build.gradle" target="_blank">1. Implement Just Leveling to your mod (Press here to see the code)</a></h3>
<p>Insert this into your build.gradle and then refresh your gradle project, finally regenerate your run configs:</p>
<pre>
plugins {
    id 'org.spongepowered.mixin' version '0.7.+'
}
</pre>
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
    implementation fg.deobf("curse.maven:JustLeveling-923753:4810299")
}
</pre>

<h3><a href="https://github.com/Dplayend/Just-Leveling/blob/main/Passive%20Example/src/main/java/com/dplayend/example/registry/Register.java" target="_blank">2. Create a class to registry Passives (Press here to see the code)</a></h3>
The code for new Passive is this:
<pre>
new Passive(
    // This is the passive name key
    new ResourceLocation(MyExampleMod.MOD_ID, "new_passive"),
    // This is the Aptitude of the passive
    RegistryAptitudes.CONSTITUTION.get(),
    // Here is the texture for the passive
    new ResourceLocation(MyExampleMod.MOD_ID, "textures/skills/new_passive.png"),
    // Here put the Attribute that will be affected
    Attributes.MAX_HEALTH,
    // This is a random uuid that will be attribute uuid
    "96a891fe-5919-418d-8205-f50464391400",
    // Here is the max value at max level
    100,
    // Here is the level required for the player can level up the passive (put as many as you want)
    2, 4, 6, 8, 10
)
</pre>
<img src="https://github.com/Dplayend/Just-Leveling/assets/69760998/0557cac2-f031-4c89-b0c8-3b79c6c8c6f8.png" width="1300" height="413"/>

<h3><a href="https://github.com/Dplayend/Just-Leveling/blob/main/Passive%20Example/src/main/java/com/dplayend/example/MyExampleMod.java" target="_blank">3. Registry the Passives in the Main Mod class (Press here to see the code)</a></h3>
<img src="https://github.com/Dplayend/Just-Leveling/assets/69760998/cac8d0ea-5cb3-44c5-9d08-2c795ae9daa7.png" width="1300" height="228"/>

<h3><a href="https://github.com/Dplayend/Just-Leveling/tree/main/Passive%20Example/src/main/resources/assets/example" target="_blank">4. Add lang and texture to the assets mod (Press here to see the code)</a></h3>
<pre>
{
 "passive.example.new_passive" : "New Passive Example",
 "passive.example.new_passive.description" : "Increase the hearts."
}
</pre>
<p>The texture sprite has to be 20x20 pixels</p>

![image](https://github.com/Dplayend/Just-Leveling/assets/69760998/9c3a463d-541b-4736-80c1-d94e94d4c690)

<h3><a href="https://github.com/Dplayend/Just-Leveling/tree/main/Passive%20Example" target="_blank">5. Check if the Passive is Ready (Press here to see the code)</a></h3>

[![]()](https://github.com/Dplayend/Just-Leveling/assets/69760998/5a8aaa6e-fab2-49db-b4c0-2f24a19f522a.mp4)