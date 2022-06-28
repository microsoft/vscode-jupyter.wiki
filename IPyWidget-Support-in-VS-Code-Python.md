Use of [Widgets](https://jupyter.org/widgets) require us to download supporting files from a 3rd party website.
The 3rd party websites are as follows:
* [jsDelivr](https://jsdelivr.com)
* [UNPKG](https://unpkg.com)

This can be configured in the settings as follows:
```json
"jupyter.widgetScriptSources": ["jsdelivr.com", "unpkg.com"],
```

If the settings are not configured accordingly, Widgets might not render or function correctly. If you already have this setting configured correctly and the widget is still not displaying, it could be because that widget (or specific version) is not available from those sources.