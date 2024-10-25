>**Page Quicklinks:** [News](#news) | [Macros](#macros) | [Usage](#usage) | [Current Status](#status) | [Support](#support)

WikiPlex is a regular expression based wiki engine that allows developers to integrate a wiki experience into an existing .NET application seamlessly and with little effort. Built and used by the CodePlex team, WikiPlex has been thoroughly tested in real-world scenarios!

# <a name="news" />News
[Sample Site on AppHarbor](http://wikiplex.apphb.com)
[WikiPlex v2.0 Released](http://www.eworldui.net/blog/post/2010/11/09/WikiPlex-20-Released.aspx)

# <a name="macros" />Macro Support
To view the supported macros that WikiPlex releases with, visit the [documentation](documentation) for more information.

# <a name="usage" />Usage
To use WikiPlex, add a reference to {{WikiPlex.dll}} in your project. Then, simply use it in any of your classes

```c#
var engine = new WikiPlex.WikiEngine();
string output = engine.Render("This is my wiki source!");
```

For a more complete sample, view the [latest source](http://wikiplex.codeplex.com/SourceControl/BrowseLatest) under [WikiPlex.Web.Sample](../tree/main/WikiPlex.Web.Sample).

# <a name="status" />Current Status

WikiPlex has released version [release:51732](release_51732)

# <a name="support" />Support

If you are running into errors using WikiPlex, please use our [discussion forum](http://wikiplex.codeplex.com/discussions) for help.
If you have any feature requests or rendering bugs please use our [issue tracker](http://wikiplex.codeplex.com/WorkItem/List.aspx), creating work items if needed **with a sample** of the bad markup.
