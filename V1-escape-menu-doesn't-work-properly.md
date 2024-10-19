As time goes on, the V1 menu becomes more progressively broken as more inadvertent breaking changes are made to how the escape menu functions. It's now come to the point where we can't really keep up with the changes needed to Bloxstrap's V1 menu configuration for each version we release.

You can, in the meantime, fix it yourself.

Scroll to the bottom of the Engine Settings page, open the Fast Flag editor (be sure you read the warning), click Import, and paste this JSON in:
```json
{
    "FFlagFixReportButtonCutOff": "False",
    "FFlagSettingsHubIndependentBackgroundVisibility": "False"
}
```

It should fix it for the time being. If it breaks again, come back here and we should have an updated configuration.