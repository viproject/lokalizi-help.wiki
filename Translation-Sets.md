## Content

* [About Translation Sets](#About-Translation-Sets)
* [Creating new T-Set](#Creating-new-T-Set)
* [Translation Set Settings](#Translation-Set-Settings)

## About Translation Sets

Lokalizi app uses Translation Sets (T-Sets) to organize translation keys. T-Set is simply a group of keys that will be shown in one list and can be filtered, sorted and searched. Only keys from the same T-Set can be included in a single translation order. You can think of T-Set as а Project (the term Project is used in some other applications for the similar purposes).

_How many keys can be loaded into one T-Set?_ If your app has multiple iOS .strings files, you can load them into one T-Set, the keys will be grouped by file within the T-Set. You can also add keys manually that are not included in any of the files. Such keys can be filtered later (for export or translation) by mark `Not in Files`. More information on managing keys can be found on the [Manage Keys](Manage-Keys) page.

## Creating new T-Set

<br />

<p align="center">
  <img src="images/LokaliziNewTSet.png" alt="Add New T-Set"/>
</p>

You can create a new T-Set by clicking the `+` button at the top of the sidebar or by using the `T-Set -> New T-Set` main menu item.

<br /><br />

<p align="center">
  <img src="images/LokaliziTSetNew.png" alt="Translation Set Settings"/>
</p>

In the dialog box that appears, enter a title for a new T-Set, select the translation languages you wish to use and click `Next`. 

<br /><br />

<p align="center">
  <img src="images/LokaliziTSetFinish.png" alt="Add New T-Set"/>
</p>


On this screen you can either upload iOS .strings files and click `Done` or just click the `Done` button to finish T-Set creation and upload iOS .strings files later.

## Translation Set Settings

<br />

<p align="center">
  <img src="images/LokaliziUploadButton.png" alt="Upload files"/>
</p>

You can use the `Settings` button at the top of the main app screen, or use the `T-Set -> Settings` main menu item to open the `T-Set Settings` screen.

<br /><br />

<p align="center">
  <img src="images/LokaliziTSetSettings.png" alt="Translation Set Settings"/>
</p>

**Title.** Used just to identify a T-Set. It is shown in the list of T-Sets on the sidebar.

**Default Language.** A non-editable field, the default language (source language) for translations. In the current version of Lokalizi app the default language is English.

**Languages.** The list of translation languages in this T-Set. You can add or remove languages by pressing the `Add/Remove` button, or use the `x` button in the language line to remove them.

**Removing a T-Set.** You can delete a T-Set by pressing the `Move To Trash` button on the `Settings` screen. The T-Set is moved to the Trash. The Trash is managed in the `Trash` screen, which can be accessed by pressing the `Trash` button at the bottom of the sidebar.