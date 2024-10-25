# Documentation

Below is the online documentation for WikiPlex. It includes [markup samples](#markup) of all the macros as well, [integrating WikiPlex](#integrating) into an existing application, and ways of [extending the API](#extending).

> *Note:* If you are looking for the API documentation, I recommend visiting the latest release ([release:51732]) to download the CHM.

## <a name="markup" />Writing WikiPlex Markup
The following macros are supported by WikiPlex. For usage of each macro, please see the [Markup Guide](Markup-Guide).

* [Text Formatting](Basic-Text-Formatting)
  * Bold
  * Italics
  * Underline
  * Strikethrough
  * Superscript
  * Subscript
* [Headings](Headings)
* [Images](Images)
* [Links](Links)
* [Tables](Tables)
* [Left / Right Aligned](Text-Alignment) and [Indented](Text-Alignment) text
* [Ordered and Unordered Lists](Lists)
* [RSS / Atom Feeds](RSS-Support)
* Source Code Blocks (both [syntax highlighted](Syntax-Highlighting), and [not](Code-Blocks))
* [Silverlight](Silverlight-Support)
* [Videos](Video Support) (Flash, Quicktime, Real, Windows Media, YouTube, Channel9, and Vimeo)

## <a name="integrating" />Integrating WikiPlex into an Application
Integrating WikiPlex is fairly trivial. Simply add a reference to `WikiPlex.dll` and use the following code to render markup

```c#
var engine = new WikiPlex.WikiEngine();
string output = engine.Render("This is my wiki source!");
```

If you would like to see a more complete sample, download (or [browse](http://wikiplex.codeplex.com/SourceControl/BrowseLatest) under `trunk/WikiPlex.Web.Sample`) the sample application.

## <a name="extending" />Extending the WikiPlex API
There are several ways you can extend WikiPlex. Below are walkthroughs on how to extend WikiPlex to add new macro / rendering functionality.
* [Custom Macros](Custom-Macros)
* [Scope Augmenters](Scope-Augmenters)
* [Custom Renderers](Custom-Renderers)
