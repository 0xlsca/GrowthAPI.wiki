As it stands, the `ABasegrowthProfile`-class offers the following endpoints:


***


### minLight
`minLight(int: min)` is a chaining-method and sets the minimum-required light-level the block must have in order to grow.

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
`maxLight(int: max)` is a chaining-method and sets the maximum-allowed light-level the block must have in order to grow.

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
`exactLight(int: exact)` is a chaining-method and sets the minimum- and maximum allowed light-level the block must have in order to grow.

If the block has a light-level which is **equal** to `exact`, it will grow.
If the block has a light-level which is **not equal** to `exact`, it will **not** grow.

**Example:**

```
someProfile.exactLight(12);
```

This profile will deny the block to grow if its light-level is **above or below** 12.
It will allow the block to grow once its light-level will be **exactly** 12.