## LocalizationHelper
**Kind**: member of the `xd-localization-helper` module

* [LocalizationHelper](#LocalizationHelper)
    * [new LocalizationHelper()](#new_LocalizationHelper_new)
    * [.lang](#LocalizationHelper.lang) ⇒ <code>string</code>
    * [.hasTranslation](#LocalizationHelper.hasTranslation) ⇒ <code>boolean</code>
    * [.unload()](#LocalizationHelper.unload)
    * [.load([translationFolderLocation], [config])](#LocalizationHelper.load) ⇒ <code>Promise.&lt;boolean&gt;</code>
    * [.get(key)](#LocalizationHelper.get) ⇒ <code>string</code>

<a name="new_LocalizationHelper_new"></a>

### new LocalizationHelper()
The main LocalizationHelper class

<a name="LocalizationHelper.lang"></a>

### LocalizationHelper.lang ⇒ <code>string</code>
The currently used language

**Kind**: static property of [<code>LocalizationHelper</code>](#LocalizationHelper)
**Returns**: <code>string</code> - The language code
<a name="LocalizationHelper.hasTranslation"></a>

### LocalizationHelper.hasTranslation ⇒ <code>boolean</code>
Determines if the current language has a translation (in general, not for a specific key)

**Kind**: static property of [<code>LocalizationHelper</code>](#LocalizationHelper)

**Returns**: <code>boolean</code> - Translation exists for the current language
<a name="LocalizationHelper.unload"></a>

### LocalizationHelper.unload()
"Unloads" the library (with all translations)

**Kind**: static method of [<code>LocalizationHelper</code>](#LocalizationHelper)
<a name="LocalizationHelper.load"></a>

### LocalizationHelper.load([translationFolderLocation], [config]) ⇒ <code>Promise.&lt;boolean&gt;</code>
Initializes the helper. Must be completed before calling [get](#LocalizationHelper.get)

**Kind**: static method of [<code>LocalizationHelper</code>](#LocalizationHelper)

**Returns**: <code>Promise.&lt;boolean&gt;</code> - Promise that resolves when the translations loaded successfully (resolves to true if it was successful)

| Param | Default | Description |
| --- | --- | --- |
| [translationFolderLocation] | <code>&#x27;lang&#x27;</code> | The translation folder name (in the plugin folder) |
| [config] |  | Further configuration |
| [config.overrideLanguage] | <code>null</code> | Overrides the language (to use another translation instead of the app's UI language) |

<a name="LocalizationHelper.get"></a>

### LocalizationHelper.get(key) ⇒ <code>string</code>
Gets the correct string for a key

**Kind**: static method of [<code>LocalizationHelper</code>](#LocalizationHelper)

**Returns**: <code>string</code> - The correct translation or the default value for the key

**Throws**:

- An error if neither a translation nor a default value for the key are specified


| Param | Description |
| --- | --- |
| key | The key of the string |