In this example, we'll cover the very basic interaction with the API.

### Step 1: Setting up a profile
We will use a growth-profile for eased usage. Go ahead and make use of the provided implementation of `IGrowthProfile`, namely `CropGrowthProfile` in the `implementations` package of the mod:

`CropGrowthProfile wheatProfile = new CropGrowthProfile();`


### Step 2: Modifying a profile
The default implementation allows for chaining of the respective setter-methods via dedicated, shortened signatures:

`wheatProfile.exactLight(13);`


### Step 3: Registering a profile
Now that we're done with modifying the profile, we can register it in the registry. For this, we request the currently used registry and then register our profile:

`GrowthAPI.getRegistry().registerCropGrowPreProfile(WHEAT.getClass(), wheatProfile);`


### Step 4: Results

![The image shows that wheat grows only on light-level 13, which corelates with the profile we created](https://i.imgur.com/8SajPzg.gif)


### Summary:

```
CropGrowthProfile wheatProfile = new CropGrowthProfile();

wheatProfile.exactLight(13);

GrowthAPI.getRegistry().registerCropGrowPreProfile(WHEAT.getClass(), wheatProfile);
```
