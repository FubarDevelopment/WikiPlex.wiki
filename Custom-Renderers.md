# Custom Renderers

_[Originally Posted](http://blog.eworldui.net/post/2009/07/Extending-WikiPlex-with-Custom-Renderers.aspx) on July 30, 2009_

Extending WikiPlex will be done via macros, scope augmenters, and renderers.

* Macros encapsulate rules for matching segments of content. 
* Macro rules are regular expressions that map matches to scopes. 
* Scopes are contextual identifiers. 
* Scope Augmenters insert/remove scopes per macro match.
* *Renderers take scopes and expand them into a HTML formatted representation of the macro.*

*Scenario*

We would like to integrate WikiPlex into an existing application. The idea is to allow a user contributed area specifically for wiki content. The user should be allowed to use all out-of-the-box macros provided, but also have the ability to have inter-wiki links with the format of `[Title of Page]`. As you probably realized, there is currently no macro/renderer that will take that content and turn it into a inter-wiki link, so we'll have to extend WikiPlex adding this functionality.

Creating a renderer is actually the easiest portion of defining new wiki syntaxes, as it's as complicated as you need to make it. Again, a renderer simply takes in a scope (which is a contextual identifier), processes the content, and returns new content. Let's get started - so in your solution, create a class called `TitleLinkRenderer` and extend it from `WikiPlex.Formatting.Renderer`. You'll then implement the members it requires (`ScopeNames` and `PerformExpand`).

> *Note:* An Id value is generated based on the name of the class, minus "Renderer". This Id is used as a key for static renderer registration, so your class names should be unique and not clash.

Implement the `ScopeNames` property. This property returns a collection of strings that are the supported scope names for this renderer can expand (or render) the scope successfully. As the formatter is processing all scopes, it goes through the list of renderers in the formatter and finds the first match based on this list that can expand that particular scope. There is no guarantee of the order of checking renderers, so always unregister a renderer you're overriding its implementation for.

```c#
public ICollection<string> ScopeNames(string scopeName)
{
  get { return new[] { WikiScopeName.WikiLink }; }
}
```

Implement the `PerformExpand` method. This method will take in a scope name, the related input from the wiki source, and html / attribute encoding functions.

> *Note:* The reason we're passing in html / attribute encoding functions, is so that you can utilize a consistent encoding scheme across all of the renderers. Out of the box, WikiPlex uses `HttpUtility.HtmlEncode` and `HttpUtility.HtmlAttributeEncode`, but by creating & supplying your own formatter, you can change these to use another library (like AntiXss).

As previously stated, rendering is as hard as you need it to be. In the sample application example, we're just rendering a link utilizing the ASP.NET MVC UrlHelper (which is supplied via the constructor).

```c#
private const string LinkFormat = "<a href=\"{0}\">{1}</a>";

public string PerformExpand(string scopeName, string input,
                           Func<string, string> htmlEncode, 
                           Func<string, string> attributeEncode)
{
  string url = urlHelper.RouteUrl("Default", new { slug = SlugHelper.Generate(input) });
  return string.Format(LinkFormat, attributeEncode(url), htmlEncode(input));
}
```

Within the PerformExpand method, any exception that is thrown will render an unresolved macro content. Should an ArgumentException be thrown, it will render the content of `InvalidArgumentError` and any other exceptions will render the content of `InvalidMacroError`. If you would like to specify any addititional content on the error message raise a `WikiPlex.Common.RenderException` with the content.

*Registering a Renderer*

Just as registering a macro, you have a static and a dynamic way to register your renderers. If your renderer requires only static dependencies (or no external runtime dependencies), you should opt for statically registering your renderer. To do this, have the following code in your application startup method

```c#
Renderers.Register<TitleLinkRenderer>();
```

When you call the `WikiEngine.Render("content")`, it will automatically pick up all statically defined renderers and use them when formatting your scopes.

*Renderers with Runtime Dependencies*
A little bit of extra work is required when calling `WikiEngine.Render` - as you'll need to union the statically defined renderers with yours. Optionally, you can use the overload that specifies a `Formatter` with the list of renderers.

```c#
var siteRenderers = new IRenderer[] {new TitleLinkRenderer(Url)};
IEnumerable<IRenderer> allRenderers = Renderers.All.Union(siteRenderers);
var engine = new WikiEngine();
string output = engine.Render("content", allRenderers);
```

*Summary*

You now have a new fully functioning macro syntax. Obviously, this example is trivial - but I guarantee if you embed WikiPlex into your application and need any cross-page linking, you'll utilize this macro & renderer. Again, the possibilities are endless with what you can do, so long as you have a syntax, regex, and rendering code - you can allow your users to simply include expansive macros.