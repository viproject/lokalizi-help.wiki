
[//]: # (Key List: Filter, Sort, Filter languages, Search)

## Content

* [About Translation Keys](#About-Translation-Keys)
* [Import Keys](#Import-Keys)
* [Add Keys manually](#Add-Keys-manually)
* [Key List](#Key-List)
* [Key Details. General Tab.](#Key-Details-General-Tab)
* [Key Details. Translations Tab.](#Key-Details-Translations-Tab)
* [Key Details. Advanced Tab.](#Key-Details-Advanced-Tab)




## About Translation Keys

>The translation key is an object that is used to reference the displayed text allowing the application to easily replace the text translation depending on the user's locale. The translation key is the main building block for application localization.

The main attributes of keys are:
1. Key ID
2. Source Text
3. Translation list (list of language-translation pairs)

In iOS applications if you use NSLocalizedString() macro the keys usually look like this:

```swift
//English (base) language
//"Key ID" = "Source Text";
"Add Page" = "Add Page";
```

```swift
//Spanish language
//"Key ID" = "Translation";
"Add Page" = "Añadir Página";
```

The left part `Add Page` in both English and Spanish versions is the `Key ID`. 
In the English version the right part `Add Page` is the `Source Text`. 
In the Spanish version the right part `Añadir Página` is the `Translation`.

The same principle is applied to the keys in Lokalizi app:

<p align="center">
  <img src="images/LokaliziKeyAbout.png" alt="Translation Key"/>
</p>


## Import Keys

<br />

<p align="center">
  <img src="images/LokaliziUploadButton.png" alt="Upload files"/>
</p>

To import translation keys you can use the `Upload files` button at the top of the main app screen or use the `T-Set -> Upload Files` main menu item to upload iOS .strings files and import translation keys (main menu available on macOS version only).

<br/><br/>

<p align="center">
  <img src="images/LokaliziNewTSetFinish.png" alt="Import Keys"/>
</p>

Click the `Upload iOS .strings` button on the screen that appears. Then, in the file selection dialog box select the files to upload. Lokalizi app will import the selected files and provide the import results on the screen.

<br/><br/>

<p align="center">
  <img src="images/LokaliziUploadResults.png" alt="Import Keys"/>
</p>

The imported keys for translation will appear on the T-Set details screen in the list of keys.

The following data is imported from iOS .strings files:
* Key ID
* Source Text
* Comments. Only developer-created comments are imported. Automatically generated comments like "No comment provided by engineer." are not imported.

The current version of Lokalizi app only supports English as the base (source) language. So only files for English locale (which contain Key ID and Source Text) should be imported. In case a file for another locale is imported translation results might be incorrect.

## Add Keys manually

<br />

<p align="center">
  <img src="images/LokaliziUploadButton.png" alt="Add Key"/>
</p>

To add a key manually, use the `Add Key` button at the top of the main app screen or use the `T-Set -> Add Key` main menu item (main menu available on macOS version only).

<br/><br/>

<p align="center">
  <img src="images/LokaliziAddKey.png" alt="Add Key"/>
</p>

On the screen that appears enter the Key ID and Source Text. Optionally you can enter translations (on Translations tab) and assign a new key to the imported file (on Advanced tab). The assigned key will be included into the export file when the keys are exported. More information about the Translation and Advanced tabs can be found in the section [Key Details](#Key-Details).

Then click on the `Save` button.

<br/><br/>

<p align="center">
  <img src="images/LokaliziAddKeyResults.png" alt="Add Key"/>
</p>

After you have created a new key it appears in the list of keys.

## Key List

Lokalizi app provides flexible options for managing your key list. You can filter and sort keys, perform text searches on keys, view key translations and edit keys on the Key Details screen.

<br/><br/>

<p align="center">
  <img src="images/LokaliziKeyListLanguageFilter.png" alt="Switch Translation Language"/>
</p>

**Switch Translation Language.** The translation language switch is located at the top of the screen. You can select the translation language from the drop-down list. Key translations in the selected language will be displayed in the list of keys.

<br/><br/>

<p align="center">
  <img src="images/LokaliziKeyListFilter.png" alt="Filter Keys"/>
</p>

**Filter Keys.** Keys can be filtered by the following parameters:
* Included in a particular file or not included in files (`Not In Files`)
* `Translated` or `Not Translated`
* `With Comments` or `Without Comments`

The selected filter can be saved for further use within this T-Set (buttons `Save Filter` and `Saved Filters`). Filters saved in other T-Sets cannot be used in the current T-Set.

**Sort Keys.** Keys can be sorted by Key ID and by key modification date. Use the `Sort Keys` button.

<br/><br/>

<p align="center">
  <img src="images/LokaliziKeyListSearch.png" alt="Search Keys"/>
</p>

**Search Keys.** At the top of the screen there is the `Type something here to search` field, which is used for a text search by Key ID, Source Text, and Translation.



<br/><br/>

<p align="center">
  <img src="images/LokaliziKeyListMenu.png" alt="Context Menu"/>
</p>

**Context Menu.** Context Menu is available by right-clicking on the row with the key information or by clicking on the `Menu` icon (on iPad version you should use long press on the row with the key information instead of right-clicking). Using the context menu you can perform the following actions:
* **`Key Details`.** Open the Key Details screen to edit the key.
* **`Search in Glossary`.** Open the Glossary screen to search for already translated phrases similar to this key. More information about the Glossary can be found on the [Glossary](#Glossary) page.
* **`Copy as`.** Copy the key as a string in an iOS .strings file or as a text to the clipboard.
* **`Copy Key`.** Copy the key in the Lokalizi format. Then the copied key can be pasted to duplicate the key in the same T-Set or the key can be pasted into another T-Set as a new key.
* **`Paste Key`.** Paste the copied key.
* **`Duplicate Key`.** Make a duplicate key.

**Copy Buttons (Icons).** Copy Source Text or Translation to the clipboard.

## Key Details. General Tab.

Key Details can be accessed in several ways:
* Double click on the row with the key information.
* Right click on the row with the key information, then selecting `Key Details` from the context menu that appears.
* Click on the `Edit Key` icon (located next to the `Menu` icon).

Below is a description of the General Tab of the Key Details screen.

<p align="center">
  <img src="images/LokaliziKeyDetailsGeneral.png" alt="Key Details. General."/>
</p>

On the General tab you can view and edit basic information about the key.

**Key ID.** Key ID. Editable field.

**Base language.** Source Text of the key. Editable field.

**Comment (uploaded).** Comment of the key uploaded from the imported file. Read only field.

**Current language.** Translation of the key into the current language (the selected language in the keys list). Editable field. For more information see [Key Details. Translations Tab.](#Key-Details-Translations-Tab)

**`Delete key` Button.** Deletes key.

**`Duplicate key` Button.** Creates key duplicate.

## Key Details. Translations Tab.

<br />

<p align="center">
  <img src="images/LokaliziKeyDetailsTranslations.png" alt="Key Details. Translations."/>
</p>

On the Translation tab you can view translations of the key, make new translations and edit existing translations.

**Base Language.** Source Text of the key. Editable field.

**Translation list.** You can view all translations of the key and use context menu to edit translations (click on the `Menu` icon to access the context menu). You can edit translation manually in the text field.

**Translation Menu.** Translation Menu is available by clicking on the Menu icon. Using the translation menu you can perform the following actions:

**`Copy`.** Copy translation text into the clipboard.

**`Translate with`.** Translate the key. You can choose a translation engine (provider) from a child menu. `DeepL`, `Amazon` and `Glossary` translations are available.

**`Show translations`.** Open the list of previously made translations. You can choose the active translation from the list.

**`Empty Translation`.** Empties the active translation. Please note, the translation is not removed completely. It will still appear in the translation list as inactive translation.

## Key Details. Advanced Tab.

<br />

<p align="center">
  <img src="images/LokaliziKeyDetailsAdvanced.png" alt="Key Details. Advanced."/>
</p>

On the Advanced tab you can assign a key to a file or remove the assignment. One key can be assigned to multiple files. Only keys assigned to files will be included into export in the iOS `.strings` format. Not assigned keys can be exported as `.csv` or `.txt` only.

