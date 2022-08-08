## Content

* [About Glossary](#About-Glossary)
* [Glossary Screen](#Glossary-Screen)
* [Text Search Options](#Text-Search-Options)
* [Phrase Search Options](#Phrase-Search-Options)
* [Query String Options](#Query-String-Options)

## About Glossary

Lokalizi app Glossary contains about 68,000 terms. All these terms are already translated by Apple, and being used in Apple applications. Terms in the Glossary are translated into 36 languages. In total, the Glossary contains more than 1.5 million translation units.

Lokalizi app provides a full-text search in the Glossary with a large number of settings. If you find a suitable term in the Glossary you can add it along with its translations to the T-Set as a new key. 

You can also use the Glossary Search to get text and message ideas for the application you are developing. Most of the terms used in the application menus can be found in the Glossary.


## Glossary Screen

<br />

<p align="center">
  <img src="images/LokaliziGlosssaryScreen.png" alt="Glossary"/>
</p>

At the top of the screen there is a text field for entering a search query and a switch for the `Use Full-Text Search` and `Use Exact-Match Search` search settings.

In the sidebar of the screen there is a Full-Text Options block. The use of the settings is described in detail in the sections on this page below:

* [Text Search Options](#Text-Search-Options)
* [Phrase Search Options](#Phrase-Search-Options)
* [Query String Options](#Query-String-Options)

In the main part of the screen there is a list of search results. The list shows the terms found and additional information about the available translations of the term. Right-click (on Mac version) or long-press (on iPad version) on a term line to get the context menu or double click to open the `Glossary Unit Details` screen.

<br /><br />

<p align="center">
  <img src="images/LokaliziGlosssaryUnitDetails.png" alt="Glossary"/>
</p>

The `Glossary Unit Details` screen contains a list of all translations of the term. The term is shown on the very first line, and below you can see all its translations. From this screen you can copy Source Text and Translation to the clipboard (use a right-click (on Mac version) or long-press (on iPad version) on the translation line to get the context menu).


**`Add as Keys` Button.** Creates a new key based on the given term and its translations.


## Text Search Options

<br />

<p align="center">
  <img src="images/LokaliziGlosssaryTextOptions.png" alt="Glossary"/>
</p>

**Text Search Options.** If enabled, Lokalizi app performs full-text search using the following options:

* **Use Fuzzy Search** - Enables or disables fuzzy search. Find terms which are similar to the query text.
* **Max Edits** - Used if `Use Fuzzy Search` is enabled. Maximum number of single-character edits required to match the specified query text. Value can be 1 or 2.
* **Prefix Length** - Used if `Use Fuzzy Search` is enabled. Number of characters at the beginning of each word in the result that must exactly match.
* **Max Expansions** - Used if `Use Fuzzy Search` is enabled. The maximum number of variations to generate and search for.

## Phrase Search Options

<br />

<p align="center">
  <img src="images/LokaliziGlosssaryPhraseSearch.png" alt="Glossary"/>
</p>

**Phrase Search Options.** If enabled, Lokalizi app performs search for terms containing a sequence of words in the query text.

**Parameter `Slop`.** Allowable distance between words in the query text. Lower value allows less positional distance between the words and greater value allows more distance between the words to satisfy the query. The default is `0`, meaning that words must be exactly in the same position as the query text. 

Please note:
1. `slop = 0` means exact match search.
2. `slop` **doesn't mean** a character number or a word number.

Examples:

```
query: text search
slop: 0
Search returns 2 results:
- Text Search
- Item Text Search
```

```
query: text search
slop: 3
Search returns 9 results:
- Text Search
- Item Text Search
- Continue editing search text
- Search Text
- Enter search text.
- Find Text Entered in Search Field
... 
3 more results.
```

## Query String Options

**Query String Options.** Allows querying a combination of words using logical operators.

You can combine words using the following:

* `AND` - Indicates `AND` boolean operator. All search words (values) must be present for a term to be included in the results. 
* `OR` - Indicates `OR` boolean operator. At least one of the search words (values) must be present for a term to be included in the results.
* `NOT` - Indicates `NOT` boolean operator. Specified search word (value) must be absent for a term to be included in the results.
* `()` - Delimiters for subqueries. Use the parentheses to group words (values) to search.

Examples:

* `text AND enter` - searches for phrases that contain both words `text` and `enter`.
* `text AND (enter OR search)` - searches for phrases that contain `text` and one of `enter` or `search` words.
* `text AND NOT (enter OR search)` - searches for phrases that contain `text` and doesn't contain `enter` or `search` words.

**Please note, all logical operators have to be UPPERCASED.**


