Are you stuck on the v4 escape menu when trying to select v1 or v2? To fix this, you just have to open the FastFlag editor and add these flags with their values set to `False`:

```
FFlagEnableMenuControlsABTest
FFlagEnableMenuModernizationABTest
FFlagEnableMenuModernizationABTest2
FFlagEnableV3MenuABTest3
```

Like so:

![image](https://github.com/pizzaboxer/bloxstrap/assets/41478239/4f9b9137-cc99-4685-85de-6f2c6af9164e)

This is a minor oversight on my part for forgetting to disable the A/B test flags when reworking the preset system. Sorry about that. It'll be fixed in the next version.