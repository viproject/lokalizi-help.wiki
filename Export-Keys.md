## Content

* [About Export](#About-Export)
* [How to export keys](#How-to-export-keys)

## About Export

Lokalizi app provides flexible key export options:

* export separately both Keys included in files and/or not included in any file.
* choose the translation languages for export.
* include only translated or all, as well as non-translated, keys in the export file.
* use 3 export formats: `iOS .strings`, `.csv`, `.txt`



Examples of exported keys:


```
// .csv format

key;base language (en);translation (de)
Add Pages;Add Pages;Seiten hinzufügen
Add Signature;Add Signature;Unterschrift hinzufügen
```

```
// .txt format

Key:
Add Pages

German (de):
Seiten hinzufügen
--------------------------------------------

Key:
Add Signature

German (de):
Unterschrift hinzufügen
--------------------------------------------
```

## How to export keys

<br />

<p align="center">
  <img src="images/LokaliziUploadButton.png" alt="Export Keys"/>
</p>


To start an export click the `Export Keys` button at the top of the main app screen.

<br /><br />

<p align="center">
  <img src="images/LokaliziExport1.png" alt="Export Keys"/>
</p>


On the screen that appears select the keys to be exported (included in a particular file or not included in any file) and then select all the translation languages you wish to be presented in the exported files. And click the `Next` button.

<br /><br />

<p align="center">
  <img src="images/LokaliziExport2.png" alt="Export Keys"/>
</p>

On the screen that appears you can see the statistics of the keys included in the export.

To continue with export switch on `Include Not Translated Keys` to include the keys that have not been translated or switch it off to not include them in the export, and select the export file format.
Then click the `Export` button and in the dialog box that appears select a disk location for saving the export files.