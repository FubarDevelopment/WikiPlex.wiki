# Scope Augmenters

_[Originally Posted](http://blog.eworldui.net/post/2010/03/Extending-WikiPlex-with-Scope-Augmenters.aspx) on March 10, 2010_

Extending WikiPlex will be done via macros, scope augmenters, and renderers.

1. Macros encapsulate rules for matching segments of content. 
2. Macro rules are regular expressions that map matches to scopes. 
3. Scopes are contextual identifiers. 
4. **Scope Augmenters insert/remove scopes per macro match.**
5. Renderers take scopes and expand them into a HTML formatted representation of the macro.

Scope Augmenters allow you to post process the collection of scopes to further augment, or insert/remove, new scopes prior to being rendered. 

**Why Its Needed**

The `{IndentationMacro}` allows for an arbitrary indentation level indicated by the number of colons that are placed a the beginning of the line. Let's take a look at the primary macro rule:

```csharp
new MacroRule(@"(^:+\s)[^\r\n](^_r_n)+((?:\r\n)?)$",
             new Dictionary<int, string>
             {
                {1, ScopeName.IndentationBegin},
                {2, ScopeName.IndentationEnd}
             });
```

As you can see, we're capturing any number of colons at the beginning, but our ending scope knows nothing of the how many defined levels there are. If you can imagine, knowing nothing about your the beginning scope when rendering to correctly render the ending is not a trivial task without context. This is the exact reason a Scope Augmenter is used, it has that context.

Ultimately, we would like the input

```wiki
:: I am content
```

to be rendered as 

<blockquote><blockquote>I am content</blockquote></blockquote>

**Create a Scope Augmenter**

Scope Augmenters can be as easy as you need to make it, but can also be fairly difficult - point of example, the supplied `{ListScopeAugmenter}` requires a complex algorithm to correctly identify levels, nested levels, and determining when to start new lists. When creating a Scope Augmenter, it will take in the associated macro, the current list of scopes, and the current content returning a new list of scopes to be rendered. In your solution, create a class called `{IndentationScopeAugmenter}` and extend it from `{WikIPlex.Parsing.IScopeAugmenter}`. You'll then implement the `{Augment}` method.

```c#
public IList<Scope> Augment(IMacro macro, IList<Scope> capturedScopes, string content)
{
   var augmentedScopes = new List<Scope>(capturedScopes.Count);

   int insertAt = 0;
   for (int i = 0; i < capturedScopes.Count; i = i + 2)
   {
       Scope begin = capturedScopes[i](i);
       Scope end = capturedScopes[i + 1](i-+-1);

       string beginContent = content.Substring(begin.Index, begin.Length);
       int depth = Utility.CountChars(':', beginContent);

       for (int j = 0; j < depth; j++)
       {
           augmentedScopes.Insert(insertAt, begin);
           augmentedScopes.Add(end);
       }

       insertAt = augmentedScopes.Count;
   }

   return augmentedScopes;
}
```

The Indentation begin / end scopes always come in a sequential pair, which is why I'm able to grab the begin and end scope in lines 8 and 9. Next, you'll see that we need to determine the depth to indent, so we grab the beginning content (which ultimately will be a string containing only colons). In line 12, we count the number of colons there are, which gives us our depth count. Lines 14 - 18 are adding the N-1 listing of IndentationBegin and IndentationEnd scopes. The method then returns this, newly augmented, list of scopes. Basically the augmentation goes from

```wiki
ScopeName.IndentationBegin,
ScopeName.IndentationEnd
```

to 

```wiki
ScopeName.IndentationBegin,
ScopeName.IndentationBegin,
ScopeName.IndentationEnd,
ScopeName.IndentationEnd
```

**Registering a Scope Augmenter**

Just as registering macros and renderers, there is (only) a static endpoint. Since augmenters should not rely on runtime dependencies, there is no runtime equivalent of using scope augmenters. When you register a Scope Augmenter, it is always associated with a single macro type, and during parsing, the WikiPlex parser will query for the Scope Augmenter that is associated with the current macro being used. To register your Scope Augmenter, have the following code in your application startup method

```csharp
ScopeAugmenters.Register<IndentationMacro, IndentationScopeMacro>();
```

When you call the `WikiEngine.Render("content")`, it will automatically pick up all registered Scope Augmenters and use them during parsing.

**Summary**

You now have a fully functioning macro / augmenter / renderer that will take an arbitrary depth and have it render correctly. As previously stated, WikiPlex also ships two other Scope Augmenters, `{ListScopeAugmenter}` and `{TableScopeAugmenter}`, which have a bit more logic associated with them. While Scope Augmenters allow you to manipulate the list of scopes prior to rendering, they should only be used in certain situations in which you cannot capture the correct set of conditions or are unable to contextually determine rendering based on separate scopes.