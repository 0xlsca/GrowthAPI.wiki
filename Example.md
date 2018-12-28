In this example, we'll cover the very basic interaction with the API.

### Step 1: Setting up a profile
In this example, we will try to alter the circumstances under which Minecraft's wheat grows.

For this we will use a growth-profile for eased usage. Go ahead and make use of the provided implementation of `IGrowthProfile`, namely `CropGrowthProfile` in the `implementations` package of the mod:

`CropGrowthProfile wheatProfile = new CropGrowthProfile();`

### Step 2: Modifying a profile
The default implementation allows for chaining of the respective setter-methods via dedicated, shortened signatures:

```
wheatProfile.exactLight(13);
wheatProfile.skyAffinity(false);
```


Chaining means that you can call another chaining-method after the last call:

`wheatProfile.exactLight(13).skyAffinity(false);`

In the first example, we set the light-level, under which wheat grows, to 13 and it will only grow in case it has this very light-level. 

In the second example, we did the same as we did in the first, however we have made use of the chaining-option and directly called another chaining-method after the first one. Nifty, isn't it?!

### Step 3: Registering a profile
Now that we're done with setting up and modifying the profile, we can register it in the registry. For this, we request the currently used registry and then register our profile:

`GrowthAPI.getRegistry().registerCropGrowPreProfile(WHEAT.getClass(), wheatProfile);`


### Step 4: Results

![The image shows that wheat grows only on light-level 13, which corelates with the profile we created](https://i.imgur.com/VzofKK7.gif)


### Summary (try this at home!):

```
CropGrowthProfile wheatProfile = new CropGrowthProfile();

wheatProfile.exactLight(13).skyAffinity(false);

GrowthAPI.getRegistry().registerCropGrowPreProfile(WHEAT.getClass(), wheatProfile);
```
