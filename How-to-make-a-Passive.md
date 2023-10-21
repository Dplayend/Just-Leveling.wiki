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

<h3><a href="https://github.com/Dplayend/Just-Leveling/wiki/How-to-make-a-Passive#description" target="_blank">2. Create a class to registry Passives</a></h3>
<div class="highlight highlight-source-java notranslate position-relative overflow-auto">
<pre>
import com.dplayend.example.MyExampleMod;
import com.dplayend.justleveling.registry.RegistryAptitudes;
import com.dplayend.justleveling.registry.RegistryPassives;
import com.dplayend.justleveling.registry.passive.Passive;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.world.entity.ai.attributes.Attributes;
import net.minecraftforge.eventbus.api.IEventBus;
import net.minecraftforge.registries.DeferredRegister;
import net.minecraftforge.registries.RegistryObject;

public class Register {
    public static final DeferredRegister<Passive> REGISTER = DeferredRegister.create(RegistryPassives.PASSIVES_KEY, MyExampleMod.MOD_ID);

    public static final RegistryObject<Passive> NEW_HEALTH_ATTRIBUTE = REGISTER.register("new_passive", () -> new Passive(
            new ResourceLocation(MyExampleMod.MOD_ID, "new_passive"),
            RegistryAptitudes.CONSTITUTION.get(),
            new ResourceLocation(MyExampleMod.MOD_ID, "textures/skills/new_passive.png"),
            Attributes.MAX_HEALTH,
            "96a891fe-5919-418d-8205-f50464391400",
            100,
            2, 4, 6, 8, 10
    ));

    public static void load(IEventBus eventBus) {
        REGISTER.register(eventBus);
    }
}
</pre>
</div>

<pre class="language-ts" tabindex="0"><code class="code-highlight language-ts"><span class="token comment">/** @type {import('next').NextConfig} */</span>
<span class="token keyword">const</span> nextConfig <span class="token operator">=</span> <span class="token punctuation">{</span>
  transpilePackages<span class="token operator">:</span> <span class="token punctuation">[</span><span class="token string">'@mdxeditor/editor'</span><span class="token punctuation">,</span> <span class="token string">'react-diff-view'</span><span class="token punctuation">]</span><span class="token punctuation">,</span>
  reactStrictMode<span class="token operator">:</span> <span class="token boolean">true</span><span class="token punctuation">,</span>
  <span class="token function-variable function">webpack</span><span class="token operator">:</span> <span class="token punctuation">(</span>config<span class="token punctuation">)</span> <span class="token operator">=&gt;</span> <span class="token punctuation">{</span>
    <span class="token comment">// this will override the experiments</span>
    config<span class="token punctuation">.</span>experiments <span class="token operator">=</span> <span class="token punctuation">{</span> <span class="token operator">...</span>config<span class="token punctuation">.</span>experiments<span class="token punctuation">,</span> topLevelAwait<span class="token operator">:</span> <span class="token boolean">true</span> <span class="token punctuation">}</span><span class="token punctuation">;</span>
    <span class="token comment">// this will just update topLevelAwait property of config.experiments</span>
    <span class="token comment">// config.experiments.topLevelAwait = true </span>
    <span class="token keyword">return</span> config<span class="token punctuation">;</span>
  <span class="token punctuation">}</span><span class="token punctuation">,</span>
<span class="token punctuation">}</span>

module<span class="token punctuation">.</span>exports <span class="token operator">=</span> nextConfig
</code></pre>