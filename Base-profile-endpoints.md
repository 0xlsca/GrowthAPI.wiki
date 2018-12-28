As it stands, the `ABasegrowthProfile`-class offers the following endpoints:


***


### minLight
`minLight(min: int)` is a [chaining-method](https://en.wikipedia.org/wiki/Method_chaining) and sets the minimum-required light-level the block must have in order to grow.

If the block has a light-level **equal to** or **above** the level of `min`, it will grow.
If the block has a light-level which is **below** this level, the block will not grow.

**Example:**

```
someProfile.minLight(12);
```

This profile will deny the block to grow if its light-level is **below** 12.
It will allow the block to grow once its light-level will be **at least** 12 **or higher**.

***

### maxLight
`maxLight(max: int)` is a [chaining-method](https://en.wikipedia.org/wiki/Method_chaining) and sets the maximum-allowed light-level the block must have in order to grow.

If the block has a light-level **equal to** or **below** the level of `max`, it will grow.
If the block has a light-level which is **above** this level, the block will not grow.

**Example:**

```
someProfile.maxLight(12);
```

This profile will deny the block to grow if its light-level is **above** 12.
It will allow the block to grow once its light-level will be between 0 and 12.

***

### exactLight
`exactLight(exact: int)` is a [chaining-method](https://en.wikipedia.org/wiki/Method_chaining) and sets the minimum- and maximum allowed light-level the block must have in order to grow.

If the block has a light-level which is **equal** to `exact`, it will grow.
If the block has a light-level which is **not equal** to `exact`, it will **not** grow.

**Example:**

```
someProfile.exactLight(12);
```

This profile will deny the block to grow if its light-level is **above or below** 12.
It will allow the block to grow once its light-level will be **exactly** 12.

***

### whitelistBiome
`whitelistBiome(biomes: (Biome...)` is a [chaining-method](https://en.wikipedia.org/wiki/Method_chaining) and sets the biomes out of which the block needs one to have in order to grow.

If the block's biome is **not** part of the `biomes`-[vararg](https://www.geeksforgeeks.org/variable-arguments-varargs-in-java/), it will **not** grow.
If the block's biome **is** part of the `biomes`-[vararg](https://www.geeksforgeeks.org/variable-arguments-varargs-in-java/), it **will** grow.

**Example:**

Let's assume we have three biomes:

```
Biome biomeA = ...;
Biome biomeB = ...;
Biome biomeC = ...;
```

Now we whitelist them:

```
someProfile.whitelistBiome(biomeA, biomeB, biomeC);
```

With this, the profile will install the following behavior:

- if the block's biome is **not** one of the mentioned biomes (let's say it's biomeD), the block will **not** be allowed to grow.
- if the block's biome is one of the mentioned biomes (let's say it's biomeA), the block **will** be allowed to grow.

***

### blacklistBiome

`blacklistBiome(biomes: Biome...)` is a [chaining-method](https://en.wikipedia.org/wiki/Method_chaining) and sets the biomes which the block **must not have** in order to grow.

It behaves in all other regards analogous to `whitelistBiome`.

***

### whitelistBiomes

`whitelistBiomes(biomes: List<Biome>)` is a [chaining-method](https://en.wikipedia.org/wiki/Method_chaining) and list-based wrapper for `whitelistBiome`.

***

### blacklistBiomes

`blacklistBiomes(biomes: List<Biome>)` is a [chaining-method](https://en.wikipedia.org/wiki/Method_chaining) and list-based wrapper for `blacklistBiome`.

***

### skyAffinity

`skyAffinity(skyAffinity: Boolean)` is a [chaining-method](https://en.wikipedia.org/wiki/Method_chaining) and sets the block's sky affinity.

This method installs the following behavior:

- if `skyAffinity` is `true`, the block will only be allowed to grow if it has a clear line of sight (los) to the sky.
- if `skyAffinity` is `false`, the block will only be allowed to grow if it **does not** have a los to the sky.
- if `skyAffinity` is `null`, the block will grow regardless of whether or not it has a los to the sky (don't care behavior)