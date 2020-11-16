Use of [Widgets](https://jupyter.org/widgets) require us to download supporting files from a 3rd party website.
The 3rd party websites are as follows:
* [jsDelivr](https://jsdelivr.com)
* [UNPGK](https://unpkg)

This can be configured in the settings as follows:
```json
"python.dataScience.widgetScriptSources": [ "jsdelivr.com", "unpkg.com"],
```

If the settings are not configured accordingly, Widgets might not render or function correctly.