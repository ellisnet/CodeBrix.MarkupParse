================================================================================
AGENT-README: CodeBrix.MarkupParse
A Guide for AI Coding Agents — CONSUMING the CodeBrix.MarkupParse.MitLicenseForever NuGet package
================================================================================


OVERVIEW
========

CodeBrix.MarkupParse is a fully managed, dependency-free, cross-platform
HTML/markup parsing library for .NET 10 or later. It parses HTML strings,
streams and URLs into a fully navigable DOM (Document Object Model) tree that
you can query with CSS selectors, traverse, modify, and serialize back to HTML.

What it supports:

  * Parse HTML strings, streams, char arrays, ReadOnlyMemory<char>, a
    TextSource, or a URL into a complete DOM tree (IHtmlDocument).
  * Query elements using CSS selectors (QuerySelector, QuerySelectorAll),
    including typed generic overloads.
  * Query elements using LINQ over the document's All collection, and with the
    classic GetElementById / GetElementsByClassName / GetElementsByTagName /
    GetElementsByName methods.
  * Traverse the DOM tree (parent, children, siblings, descendants,
    ancestors).
  * Manipulate the DOM (create, append, insert, remove, replace, clone
    elements and nodes).
  * Read and modify element attributes, classes, IDs and text content.
  * Read and write InnerHtml, OuterHtml and TextContent on any element.
  * Serialize the DOM back to HTML with four formatters: standard,
    pretty-printed, minified and XHTML.
  * Parse HTML fragments (partial HTML without a full document).
  * Parse only the <head> section of a document.
  * Track source positions of parsed elements (line, column, offset).
  * Register callbacks for element creation and token events during parsing.
  * Load documents from URLs asynchronously (with WithDefaultLoader()) and
    handle cookies (with WithDefaultCookies()).
  * Around 70 typed IHtml*Element interfaces, so <a>, <input>, <select>,
    <table>, <img>, <meta> and friends expose their real properties instead of
    raw attribute strings.
  * Form handling: reading and setting field values, validation, and
    submission.
  * SVG and MathML elements inside HTML documents.

Provenance: this library is a fork of the open source AngleSharp library, which
is MIT-licensed. The API surface is very similar, but ALL namespaces are rooted
at "CodeBrix.MarkupParse" instead of "AngleSharp". Do NOT
write `using AngleSharp;` or any other `AngleSharp.*` using directive -- those
namespaces do not exist in this package - and do not reference both libraries
from the same project: the type names collide and nothing will convert between
them. The mapping is mechanical:

    AngleSharp                 ->  CodeBrix.MarkupParse
    AngleSharp.Html.Parser     ->  CodeBrix.MarkupParse.Html.Parser
    AngleSharp.Html.Dom        ->  CodeBrix.MarkupParse.Html.Dom
    AngleSharp.Dom             ->  CodeBrix.MarkupParse.Dom
    AngleSharp.<anything else> ->  CodeBrix.MarkupParse.<anything else>

Type and member names are otherwise unchanged, so upstream sample code and
upstream documentation remain accurate once the using directives are swapped.


INSTALLATION
============

NuGet package id:  CodeBrix.MarkupParse.MitLicenseForever

    dotnet add package CodeBrix.MarkupParse.MitLicenseForever

Or, in a .csproj (NuGet resolves the latest version):

    <PackageReference Include="CodeBrix.MarkupParse.MitLicenseForever" />

The package id carries the ".MitLicenseForever" suffix but the assembly and the
namespaces do NOT - they are simply `CodeBrix.MarkupParse`. The suffix is a
CodeBrix family convention that records the license the package will always be
published under. Always use the full package id when installing.

  Assembly:       CodeBrix.MarkupParse.dll
  Root namespace: CodeBrix.MarkupParse
  Target:         .NET 10 or later (net10.0). No multi-targeting.
  Dependencies:   none. The package references no other NuGet package and no
                  native library.
  License:        MIT. PackageRequireLicenseAcceptance is true, so a restore
                  will ask the user to accept.
  Platforms:      any platform .NET 10 runs on - Windows, Linux and macOS -
                  with no platform-specific code paths.

There is nothing to initialize or register at start-up for plain parsing:
construct an `HtmlParser` and call `ParseDocument`. Loading documents over HTTP
is the one feature that needs configuration - see CONFIGURATION below.


KEY NAMESPACES / USINGS
=======================

    using CodeBrix.MarkupParse;              //Configuration, BrowsingContext,
                                             //ConfigurationExtensions,
                                             //BrowsingContextExtensions,
                                             //FormatExtensions (ToHtml)
    using CodeBrix.MarkupParse.Html.Parser;  //HtmlParser, HtmlParserOptions,
                                             //HtmlParserExtensions
    using CodeBrix.MarkupParse.Html.Dom;     //IHtmlDocument and all ~70
                                             //IHtml*Element interfaces,
                                             //FormExtensions
    using CodeBrix.MarkupParse.Dom;          //IDocument, IElement, INode,
                                             //INodeList, QueryExtensions,
                                             //SelectorExtensions,
                                             //NodeExtensions,
                                             //ParentNodeExtensions,
                                             //AdjacentPosition
    using CodeBrix.MarkupParse.Html;         //HtmlMarkupFormatter,
                                             //PrettyMarkupFormatter,
                                             //MinifyMarkupFormatter
    using CodeBrix.MarkupParse.Xhtml;        //XhtmlMarkupFormatter
    using CodeBrix.MarkupParse.Css.Dom;      //ISelector and CSS selector types
    using CodeBrix.MarkupParse.Css.Parser;   //CssSelectorParser
    using CodeBrix.MarkupParse.Text;         //TextPosition, TextRange,
                                             //TextSource
    using CodeBrix.MarkupParse.Io;           //LoaderOptions, IRequester,
                                             //DefaultHttpRequester

See COMMON USING STATEMENT COMBINATIONS below for the ready-made blocks to copy
for each kind of task.


CORE API REFERENCE
==================

1. PARSING HTML (HtmlParser)
----------------------------

The primary entry point is the `HtmlParser` class, in
`CodeBrix.MarkupParse.Html.Parser`. It can be instantiated directly without any
configuration.

    public HtmlParser()
    public HtmlParser(HtmlParserOptions options)
    public HtmlParser(HtmlParserOptions options, IBrowsingContext context)

    public HtmlParserOptions Options { get; }

    public IHtmlDocument ParseDocument(string source)
    public IHtmlDocument ParseDocument(Stream source)
    public IHtmlDocument ParseDocument(char[] source, int length = 0)
    public IHtmlDocument ParseDocument(ReadOnlyMemory<char> chars)
    public IHtmlDocument ParseDocument(TextSource source)
    public IHtmlHeadElement ParseHead(string source)
    public IHtmlHeadElement ParseHead(Stream source)
    public INodeList ParseFragment(string source, IElement contextElement)
    public INodeList ParseFragment(Stream source, IElement contextElement)

    public Task<IHtmlDocument> ParseDocumentAsync(string source,
                                                 CancellationToken cancel)
    public Task<IHtmlDocument> ParseDocumentAsync(Stream source,
                                                 CancellationToken cancel)
    public Task<IHtmlHeadElement> ParseHeadAsync(string source,
                                                 CancellationToken cancel)
    public Task<IHtmlHeadElement> ParseHeadAsync(Stream source,
                                                 CancellationToken cancel)

`HtmlParser` also raises `Parsing`, `Parsed` and `Error` events (of type
`DomEventHandler`) if you need to observe the parse.

In use:

    using CodeBrix.MarkupParse.Html.Parser;

    //Create a parser (it can be reused for multiple documents)
    var parser = new HtmlParser();

    //Parse a string to a full document
    IHtmlDocument document = parser.ParseDocument(
        "<html><body><p>Hello</p></body></html>");

    //Parse a stream
    using var stream = File.OpenRead("page.html");
    IHtmlDocument document = parser.ParseDocument(stream);

    //Parse a char array
    char[] chars = html.ToCharArray();
    IHtmlDocument document = parser.ParseDocument(chars);

    //Parse ReadOnlyMemory<char>
    ReadOnlyMemory<char> memory = html.AsMemory();
    IHtmlDocument document = parser.ParseDocument(memory);

    //Async parsing
    IHtmlDocument document = await parser.ParseDocumentAsync(htmlString);
    IHtmlDocument document = await parser.ParseDocumentAsync(stream);

The no-cancellation-token async forms above come from `HtmlParserExtensions`,
in the same namespace:

    public static Task<IHtmlDocument> ParseDocumentAsync(
        this IHtmlParser parser, string source)
    public static Task<IHtmlDocument> ParseDocumentAsync(
        this IHtmlParser parser, Stream source)
    public static Task<IHtmlHeadElement> ParseHeadAsync(
        this IHtmlParser parser, string source)
    public static Task<IHtmlHeadElement> ParseHeadAsync(
        this IHtmlParser parser, Stream source)
    public static Task<IDocument> ParseDocumentAsync(
        this IHtmlParser parser, IDocument document)

Each simply forwards `CancellationToken.None`. Call the parser's own overloads
directly when you have a token to pass.

IMPORTANT: `HtmlParser` does NOT implement IDisposable. You do NOT need a
`using` statement for the parser itself, and parser instances can be reused.

IMPORTANT: `IDocument` (and therefore `IHtmlDocument`) DOES implement
IDisposable. You SHOULD dispose documents when finished, especially when using
a BrowsingContext with document loading. For simple string parsing disposal is
less critical, but it is still good practice.

2. PARSING FRAGMENTS
--------------------

Parse partial HTML without creating a full document structure. A fragment needs
a context element, because HTML parsing rules depend on where the markup would
sit:

    var parser = new HtmlParser();
    var document = parser.ParseDocument("");
    var body = document.Body;
    INodeList nodes = parser.ParseFragment("<li>Item 1</li><li>Item 2</li>",
                                           body);

3. PARSING ONLY THE HEAD
------------------------

Parse just the <head> section when you only need metadata:

    var parser = new HtmlParser();
    IHtmlHeadElement head = parser.ParseHead(
        "<html><head><title>My Page</title></head><body>...</body></html>");
    //head.QuerySelector("title").TextContent == "My Page"

4. PARSER OPTIONS (HtmlParserOptions)
-------------------------------------

`HtmlParserOptions` is a struct in `CodeBrix.MarkupParse.Html.Parser`; every
member is a settable property and every default is `false` / `null`.

    var parser = new HtmlParser(new HtmlParserOptions
    {
        //Keep references to original source positions on elements
        IsKeepingSourceReferences = true,

        //Treat parse errors as exceptions
        IsStrictMode = false,

        //Preserve original attribute name casing (normally lowercased)
        IsPreservingAttributeNames = false,

        //Allow custom elements everywhere (not just where the spec allows)
        IsAcceptingCustomElementsEverywhere = false,

        //Disable frame support (ignore <frame>, respect <noframes>)
        IsNotSupportingFrames = false,

        //Avoid consuming character references (e.g. &amp;)
        IsNotConsumingCharacterReferences = false,

        //Parse XML processing instructions into DOM nodes
        IsSupportingProcessingInstructions = false,

        //Callback when each element is created during parsing
        OnCreated = (IElement element, TextPosition position) =>
        {
            //Called for every element during parsing
        },

        //Callback when each token is read during tokenization
        OnToken = (HtmlToken token, TextRange range) =>
        {
            //Called for every token during parsing
        },
    });

The struct also carries these lesser-used members: `IsEmbedded`,
`IsScripting`, `DisableElementPositionTracking`, `ShouldEmitAttribute` (a
`ShouldEmitAttribute` delegate), and the tokenizer skip switches `SkipComments`,
`SkipPlaintext`, `SkipRCDataText`, `SkipCDATA`, `SkipProcessingInstructions`,
`SkipDataText`, `SkipScriptText` and `SkipRawText`. The skip switches drop the
corresponding content instead of materializing it, which is how you strip
comments or script bodies at parse time rather than afterwards.

5. LOADING DOCUMENTS FROM URLS (BrowsingContext)
------------------------------------------------

To load documents from URLs you need a `BrowsingContext` with a loader
configured:

    using CodeBrix.MarkupParse;
    using CodeBrix.MarkupParse.Dom;
    using System.Linq;

    //Configure with the default HTTP loader
    var config = Configuration.Default.WithDefaultLoader();

    //Create a browsing context and load a URL
    var context = BrowsingContext.New(config);
    var document = await context.OpenAsync("https://example.com");

    //Query the loaded document
    var title = document.Title;
    var links = document.QuerySelectorAll("a")
        .Select(a => a.GetAttribute("href"));

IMPORTANT: You MUST call `.WithDefaultLoader()` on the configuration to enable
document loading from URLs. Without it, `OpenAsync()` will fail or return an
empty document.

Cookies:

    var config = Configuration.Default
        .WithDefaultLoader()
        .WithDefaultCookies();

Virtual responses (no network at all - useful for tests and for building a
document that still has a context):

    var context = BrowsingContext.New();
    var document = await context.OpenAsync(req => req.Content("<h1>Hello</h1>"));

A blank document:

    var document = await context.OpenNewAsync();

The `OpenAsync` overloads, from `BrowsingContextExtensions`
(namespace CodeBrix.MarkupParse), each take an optional CancellationToken:

    Task<IDocument> OpenAsync(this IBrowsingContext context, string address,
                              CancellationToken cancellation = default)
    Task<IDocument> OpenAsync(this IBrowsingContext context, Url url,
                              CancellationToken cancel = default)
    Task<IDocument> OpenAsync(this IBrowsingContext context,
                              Action<VirtualResponse> request,
                              CancellationToken cancel = default)
    Task<IDocument> OpenAsync(this IBrowsingContext context, IResponse response,
                              CancellationToken cancel = default)
    Task<IDocument> OpenAsync(this IBrowsingContext context,
                              DocumentRequest request,
                              CancellationToken cancel = default)
    Task<IDocument> OpenNewAsync(this IBrowsingContext context,
                                 string url = null,
                                 CancellationToken cancellation = default)


QUERYING THE DOM
================

1. CSS SELECTORS (QuerySelector / QuerySelectorAll)
---------------------------------------------------

    //Returns the FIRST matching element, or null
    IElement element = document.QuerySelector("div.content");

    //Returns ALL matching elements
    IHtmlCollection<IElement> elements = document.QuerySelectorAll("li.blue");

    //Can be called on any element, not just the document
    var nav = document.QuerySelector("nav");
    var navLinks = nav.QuerySelectorAll("a");

    //Typed queries (results are cast to a specific element type)
    var form = document.QuerySelector<IHtmlFormElement>("form");
    var anchors = document.QuerySelectorAll<IHtmlAnchorElement>("a");

`IDocument` and `IElement` both implement `IParentNode`, which declares
`QuerySelector(string)` and `QuerySelectorAll(string)` directly. The typed
generic forms (`QuerySelector<T>`/`QuerySelectorAll<T>` on an `IParentNode`)
come from `ParentNodeExtensions`, and the `INodeList` forms and the
pre-compiled `ISelector` forms from `QueryExtensions`, both in
`CodeBrix.MarkupParse.Dom`; `QueryExtensions` also supplies
`GetElementsByClassName`, `GetElementsByTagName` (with an optional
namespaceUri) and a scope-node parameter:

    public static IElement QuerySelector(this INodeList nodes,
        string selectorText, INode scopeNode = null)
    public static IHtmlCollection<IElement> QuerySelectorAll(this INodeList nodes,
        string selectorText, INode scopeNode = null)
    public static IHtmlCollection<IElement> GetElementsByClassName(
        this INodeList elements, string classNames)
    public static IHtmlCollection<IElement> GetElementsByTagName(
        this INodeList elements, string tagName)

Supported CSS selector syntax includes:

  - Type selectors: div, p, span, a
  - Class selectors: .classname
  - ID selectors: #myid
  - Attribute selectors: [href], [type="text"], [class~="foo"],
    [lang|="en"], [href^="https"], [src$=".png"], [title*="hello"]
  - Pseudo-classes: :first-child, :last-child, :nth-child(2n+1),
    :nth-of-type(odd), :not(.excluded), :empty, :checked, :enabled,
    :disabled, :hover (always false - no renderer), :focus, :link,
    :visited, :scope, and more
  - Pseudo-elements: ::before, ::after, ::first-line, ::first-letter
  - Combinators: descendant (space), child (>), adjacent sibling (+),
    general sibling (~)
  - Compound selectors: div.class#id[attr]
  - Selector lists: h1, h2, h3 (comma-separated)
  - Universal selector: *
  - Namespace selectors

2. LINQ-BASED QUERYING
----------------------

    using System.Linq;

    //The document.All collection contains every element in the document
    var allDivs = document.All.Where(e => e.LocalName == "div");

    //Find elements by class using ClassList
    var blueItems = document.All
        .Where(e => e.LocalName == "li" && e.ClassList.Contains("blue"));

    //Built-in DOM query methods
    var byId = document.GetElementById("myId");
    var byClass = document.GetElementsByClassName("highlight");
    var byTag = document.GetElementsByTagName("p");
    var byName = document.GetElementsByName("email");

3. SELECTOR EXTENSION METHODS
-----------------------------

`SelectorExtensions` (namespace `CodeBrix.MarkupParse.Dom`) provides jQuery-like
helper methods over any `IEnumerable<T>` of nodes:

    public static T Eq<T>(this IEnumerable<T> elements, int index)
    public static IEnumerable<T> Gt<T>(this IEnumerable<T> elements, int index)
    public static IEnumerable<T> Lt<T>(this IEnumerable<T> elements, int index)
    public static IEnumerable<T> Even<T>(this IEnumerable<T> elements)
    public static IEnumerable<T> Odd<T>(this IEnumerable<T> elements)
    public static IEnumerable<T> Filter<T>(this IEnumerable<T> elements,
                                           string selectorText)
    public static IEnumerable<T> Not<T>(this IEnumerable<T> elements,
                                        string selectorText)
    public static IEnumerable<IElement> Children(
        this IEnumerable<IElement> elements, string selectorText = null)
    public static IEnumerable<IElement> Siblings(
        this IEnumerable<IElement> elements, string selectorText = null)
    public static IEnumerable<IElement> Parent(
        this IEnumerable<IElement> elements, string selectorText = null)
    public static IEnumerable<IElement> Next(
        this IEnumerable<IElement> elements, string selectorText = null)
    public static IEnumerable<IElement> Previous(
        this IEnumerable<IElement> elements, string selectorText = null)

Each of `Not`/`Children`/`Siblings`/`Parent`/`Next`/`Previous` also has an
overload taking a pre-parsed `ISelector` instead of selector text (`Filter`
takes selector text only), plus
`Is<T>(ISelector)`. In use:

    var elements = document.QuerySelectorAll("li");

    var third = elements.Eq(2);          //element at index
    var afterThird = elements.Gt(2);     //elements after index
    var beforeThird = elements.Lt(2);    //elements before index
    var evenItems = elements.Even();
    var oddItems = elements.Odd();


DOM TRAVERSAL
=============

Every `INode` provides navigation properties:

    //Parent
    INode parent = element.Parent;
    IElement parentEl = element.ParentElement;

    //Children
    INodeList children = element.ChildNodes;
    INode first = element.FirstChild;
    INode last = element.LastChild;

    //Siblings
    INode next = element.NextSibling;
    INode prev = element.PreviousSibling;

    //For IElement specifically (via IChildNode and INonDocumentTypeChildNode)
    IElement nextEl = element.NextElementSibling;
    IElement prevEl = element.PreviousElementSibling;

    //Containment (INode member)
    bool contains = parent.Contains(child);

Extension methods in `NodeExtensions` (namespace `CodeBrix.MarkupParse.Dom`):

    public static INode GetRoot(this INode node)
    public static IEnumerable<INode> GetDescendants(this INode parent)
    public static IEnumerable<INode> GetDescendantsAndSelf(this INode parent)
    public static IEnumerable<INode> GetAncestors(this INode node)
    public static IEnumerable<INode> GetInclusiveAncestors(this INode node)
    public static T GetAncestor<T>(this INode node)
    public static bool IsDescendantOf(this INode node, INode parent)
    public static bool IsAncestorOf(this INode parent, INode node)
    public static bool IsInclusiveDescendantOf(this INode node, INode parent)
    public static bool IsInclusiveAncestorOf(this INode parent, INode node)
    public static bool IsSiblingOf(this INode node, INode element)
    public static bool IsPreceding(this INode before, INode after)
    public static bool IsFollowing(this INode after, INode before)
    public static int Index(this INode node)
    public static int IndexOf(this INode parent, INode node)
    public static TNode FindChild<TNode>(this INode parent)
    public static TNode FindDescendant<TNode>(this INode parent,
                                              int maxDepth = 1024)
    public static bool HasTextNodes(this INode node)
    public static int GetElementCount(this INode parent)
    public static Url HyperReference(this INode node, string url)
    public static string Text(this INode node)
    public static T Text<T>(this T nodes, string text)

`GetDescendants` walks in tree order and excludes the node itself;
`GetDescendantsAndSelf` includes it. `HyperReference` resolves a relative URL
against the node's base URL, which is how you turn a raw `href` attribute into
an absolute address.


DOM MANIPULATION
================

1. CREATING NODES
-----------------

`IDocument` is the factory for every node type:

    IElement CreateElement(string name)
    IElement CreateElement(string namespaceUri, string name)
    IText CreateTextNode(string data)
    IComment CreateComment(string data)
    IDocumentFragment CreateDocumentFragment()
    IAttr CreateAttribute(string name)
    IAttr CreateAttribute(string namespaceUri, string name)

    IElement p = document.CreateElement("p");
    IText textNode = document.CreateTextNode("Hello World");
    IComment comment = document.CreateComment("This is a comment");
    IElement svgEl = document.CreateElement("http://www.w3.org/2000/svg", "svg");

2. APPENDING AND INSERTING
--------------------------

    //INode members
    document.Body.AppendChild(p);
    parent.InsertBefore(newNode, referenceNode);

    //IParentNode members
    parent.Append(node1, node2);            //params INode[]
    parent.Prepend(node1, node2);           //params INode[]

    //IChildNode members
    child.Before(node1, node2);
    child.After(node1, node2);

    //ParentNodeExtensions (namespace CodeBrix.MarkupParse.Dom)
    parent.PrependNodes(node1, node2);      //params INode[]
    parent.AppendNodes(node1, node2);
    child.InsertBefore(node1, node2);
    child.InsertAfter(node1, node2);

3. REMOVING AND REPLACING
-------------------------

    //Remove a child
    parent.RemoveChild(child);

    //Replace a child
    parent.ReplaceChild(newChild, oldChild);

    //Remove self (IChildNode member)
    element.Remove();

    //Replace self with other nodes (IChildNode member)
    element.Replace(newNode1, newNode2);

4. MODIFYING ATTRIBUTES
-----------------------

    //Get/set attributes
    string href = element.GetAttribute("href");
    element.SetAttribute("class", "highlight active");
    element.RemoveAttribute("style");
    bool hasHref = element.HasAttribute("href");

    //ID and class shortcuts
    element.Id = "myElement";
    element.ClassName = "foo bar";
    element.ClassList.Add("baz");
    element.ClassList.Remove("foo");
    element.ClassList.Toggle("active");
    bool hasClass = element.ClassList.Contains("bar");

    //Access all attributes
    INamedNodeMap attrs = element.Attributes;
    foreach (var attr in attrs)
    {
        Console.WriteLine($"{attr.Name} = {attr.Value}");
    }

5. MODIFYING CONTENT
--------------------

    //Text content (strips all HTML; gets/sets plain text)
    string text = element.TextContent;
    element.TextContent = "New text content";

    //Inner HTML (gets/sets the HTML content inside the element)
    string inner = element.InnerHtml;
    element.InnerHtml = "<strong>Bold</strong> text";

    //Outer HTML (the element itself including its tag)
    string outer = element.OuterHtml;

    //Insert adjacent HTML - IElement.Insert(AdjacentPosition, string)
    element.Insert(AdjacentPosition.BeforeBegin, "<p>Before</p>");
    element.Insert(AdjacentPosition.AfterBegin, "<p>First child</p>");
    element.Insert(AdjacentPosition.BeforeEnd, "<p>Last child</p>");
    element.Insert(AdjacentPosition.AfterEnd, "<p>After</p>");

6. CLONING
----------

`INode.Clone(bool deep = true)` - note that the default is a DEEP clone:

    INode deepClone = element.Clone(deep: true);     //includes descendants
    INode shallowClone = element.Clone(deep: false); //element only


TYPED HTML ELEMENT INTERFACES
=============================

Namespace: `CodeBrix.MarkupParse.Html.Dom`

Every HTML element in a parsed document is really one of ~70 typed interfaces,
each of which extends `IHtmlElement` (and therefore `IElement` and `INode`).
Casting to the typed interface - normally with the generic query overloads -
gives you real, typed properties instead of raw attribute strings:

    var anchors = document.QuerySelectorAll<IHtmlAnchorElement>("a");
    var input = document.QuerySelector<IHtmlInputElement>("input[name=email]");
    var table = document.QuerySelector<IHtmlTableElement>("table");

The complete set:

    IHtmlElement                    (the base for all of the below)
    IHtmlAnchorElement              IHtmlAreaElement
    IHtmlAudioElement               IHtmlBaseElement
    IHtmlBodyElement                IHtmlBreakRowElement
    IHtmlButtonElement              IHtmlCanvasElement
    IHtmlCommandElement             IHtmlDataElement
    IHtmlDataListElement            IHtmlDetailsElement
    IHtmlDialogElement              IHtmlDivElement
    IHtmlEmbedElement               IHtmlFieldSetElement
    IHtmlFormElement                IHtmlHeadElement
    IHtmlHeadingElement             IHtmlHrElement
    IHtmlHtmlElement                IHtmlImageElement
    IHtmlInlineFrameElement         IHtmlInputElement
    IHtmlKeygenElement              IHtmlLabelElement
    IHtmlLegendElement              IHtmlLinkElement
    IHtmlListItemElement            IHtmlMapElement
    IHtmlMarqueeElement             IHtmlMediaElement
    IHtmlMenuElement                IHtmlMenuItemElement
    IHtmlMetaElement                IHtmlMeterElement
    IHtmlModElement                 IHtmlObjectElement
    IHtmlOptionElement              IHtmlOptionsGroupElement
    IHtmlOrderedListElement         IHtmlOutputElement
    IHtmlParagraphElement           IHtmlParamElement
    IHtmlPictureElement             IHtmlPreElement
    IHtmlProgressElement            IHtmlQuoteElement
    IHtmlScriptElement              IHtmlSelectElement
    IHtmlSlotElement                IHtmlSourceElement
    IHtmlSpanElement                IHtmlStyleElement
    IHtmlTableCaptionElement        IHtmlTableCellElement
    IHtmlTableColumnElement         IHtmlTableDataCellElement
    IHtmlTableElement               IHtmlTableHeaderCellElement
    IHtmlTableRowElement            IHtmlTableSectionElement
    IHtmlTemplateElement            IHtmlTextAreaElement
    IHtmlTimeElement                IHtmlTitleElement
    IHtmlTrackElement               IHtmlUnknownElement
    IHtmlUnorderedListElement       IHtmlVideoElement

Note the non-obvious names: `<br>` is `IHtmlBreakRowElement`, `<iframe>` is
`IHtmlInlineFrameElement`, `<optgroup>` is `IHtmlOptionsGroupElement`, `<ol>`
and `<ul>` are `IHtmlOrderedListElement` / `IHtmlUnorderedListElement`, `<li>`
is `IHtmlListItemElement`, `<blockquote>`/`<q>` are `IHtmlQuoteElement`,
`<ins>`/`<del>` are `IHtmlModElement`, `<hr>` is `IHtmlHrElement`, and an
unrecognized tag is `IHtmlUnknownElement`.

The most-used typed members:

    IHtmlAnchorElement       Href (from IUrlUtilities), Target, Download,
                             Relation, RelationList, TargetLanguage, Type, Text
    IHtmlLinkElement         Href, Relation, RelationList, Media, Type, Sizes,
                             Integrity, CrossOrigin, IsDisabled
    IHtmlImageElement        Source, ActualSource, SourceSet, Sizes,
                             AlternativeText, DisplayWidth, DisplayHeight,
                             OriginalWidth, OriginalHeight, IsMap, IsCompleted
    IHtmlMetaElement         Name, Content, Charset, HttpEquivalent
    IHtmlScriptElement       Source, Text, Type, IsAsync, IsDeferred,
                             CharacterSet, Integrity, CrossOrigin
    IHtmlInputElement        Type, Name, Value, DefaultValue, HasValue,
                             ValueAsNumber, ValueAsDate, IsChecked, IsDisabled,
                             IsReadOnly, IsRequired, Accept, Files, Form, Labels
    IHtmlTextAreaElement     Value, DefaultValue, Name, Rows, Columns, Wrap,
                             TextLength, IsDisabled, IsReadOnly, IsRequired,
                             Form, Labels
    IHtmlSelectElement       Value, Options, SelectedOptions, SelectedIndex,
                             Length, Size, IsMultiple, IsRequired, IsDisabled,
                             Name, Form, Labels
    IHtmlOptionElement       Value, Text, Label, Index, IsSelected,
                             IsDefaultSelected, IsDisabled, Form
    IHtmlTableElement        Rows, Bodies, Head, Foot, Caption, Border
    IHtmlTemplateElement     Content (an IDocumentFragment - template children
                             are NOT ordinary descendants, so QuerySelector on
                             the template itself will not find them)

Aside from the IHtml* set there are typed SVG interfaces in
`CodeBrix.MarkupParse.Svg.Dom`, reached the same way. MathML elements surface
only as the public `MathElement` class (namespace
`CodeBrix.MarkupParse.Mathml.Dom`), with no typed interfaces.


FORMS
=====

Namespace: `CodeBrix.MarkupParse.Html.Dom`

`IHtmlFormElement` is the entry point:

    string AcceptCharset { get; set; }
    string Action { get; set; }
    string Autocomplete { get; set; }
    string Enctype { get; set; }
    string Encoding { get; set; }
    string Method { get; set; }
    string Name { get; set; }
    bool NoValidate { get; set; }
    string Target { get; set; }
    int Length { get; }
    IHtmlFormControlsCollection Elements { get; }
    IElement this[int index] { get; }
    IElement this[string name] { get; }

    Task<IDocument> SubmitAsync();
    Task<IDocument> SubmitAsync(IHtmlElement sourceElement);
    DocumentRequest GetSubmission();
    DocumentRequest GetSubmission(IHtmlElement sourceElement);
    void Reset();
    bool CheckValidity();
    bool ReportValidity();
    void RequestAutocomplete();

`FormExtensions`, in the same namespace, adds the convenience layer:

    public static IHtmlFormElement SetValues(this IHtmlFormElement form,
        IDictionary<string, string> fields, bool createMissing = false)
    public static Task<IDocument> SubmitAsync(this IHtmlFormElement form,
        object fields)
    public static Task<IDocument> SubmitAsync(this IHtmlFormElement form,
        IDictionary<string, string> fields, bool createMissing = false)
    public static Task<IDocument> SubmitAsync(this IHtmlElement element,
        object fields = null)
    public static Task<IDocument> SubmitAsync(this IHtmlElement element,
        IDictionary<string, string> fields, bool createMissing = false)

`SetValues` matches each dictionary key against the `name` of a form control
and assigns the value; `createMissing: true` adds a hidden input for any key
that has no matching control instead of ignoring it. The `object fields`
overloads take an anonymous object and turn its properties into that
dictionary, which is the shortest form:

    var form = document.QuerySelector<IHtmlFormElement>("form");
    var result = await form.SubmitAsync(new { q = "CodeBrix.MarkupParse" });

The `IHtmlElement` overloads of `SubmitAsync` submit the form that the given
element belongs to, using that element as the submitter - which is how you
model "the user clicked THIS submit button".

Submission performs a real HTTP request, so it needs a loaded document from a
BrowsingContext configured with `.WithDefaultLoader()`. `GetSubmission()`
returns the `DocumentRequest` that WOULD be sent, without sending it - inspect
its `Method`, `Target`, `MimeType`, `Headers` and `Body` to check the encoded
submission in a test.

Reading values back is done through the controls themselves - there is no
GetValues counterpart to `SetValues`:

    var values = form.Elements
        .OfType<IHtmlInputElement>()
        .ToDictionary(i => i.Name, i => i.Value);


HTML SERIALIZATION (OUTPUT FORMATTING)
======================================

Four built-in markup formatters serialize the DOM back to HTML:

  1. HtmlMarkupFormatter (default) - standard HTML5 serialization
  2. PrettyMarkupFormatter          - indented, human-readable output
  3. MinifyMarkupFormatter          - whitespace-minimized output
  4. XhtmlMarkupFormatter           - XHTML-compliant output

The first three live in `CodeBrix.MarkupParse.Html`; `XhtmlMarkupFormatter`
lives in `CodeBrix.MarkupParse.Xhtml`. `HtmlMarkupFormatter` and
`XhtmlMarkupFormatter` each expose a shared `public static readonly
IMarkupFormatter Instance`; `PrettyMarkupFormatter` and
`MinifyMarkupFormatter` carry per-instance options, so construct those.

    using CodeBrix.MarkupParse;
    using CodeBrix.MarkupParse.Html;
    using CodeBrix.MarkupParse.Xhtml;

    //Default HTML output (what ToHtml(), OuterHtml and InnerHtml use)
    string html = document.ToHtml();
    //or equivalently:
    string html = document.ToHtml(HtmlMarkupFormatter.Instance);

    //Pretty-printed output
    string pretty = document.ToHtml(new PrettyMarkupFormatter());

    //Minified output
    string minified = document.ToHtml(new MinifyMarkupFormatter());

    //XHTML output
    string xhtml = document.ToHtml(XhtmlMarkupFormatter.Instance);

    //Any IMarkupFormattable node can use ToHtml()
    string elementHtml = element.ToHtml();
    string prettyElement = element.ToHtml(new PrettyMarkupFormatter());

    //Shorthands for the two option-less cases
    string quickMin = document.Minify();      //== ToHtml(new MinifyMarkupFormatter())
    string quickPretty = document.Prettify(); //== ToHtml(new PrettyMarkupFormatter())

    //Write to a TextWriter or Stream
    document.ToHtml(textWriter);
    document.ToHtml(textWriter, new PrettyMarkupFormatter());
    await document.ToHtmlAsync(textWriter);
    await document.ToHtmlAsync(stream);

PrettyMarkupFormatter options
-----------------------------

    public string Indentation { get; set; }   //default "\t" (a tab)
    public string NewLine { get; set; }       //default "\n"

    var formatter = new PrettyMarkupFormatter
    {
        Indentation = "  ",    //two spaces instead of a tab
        NewLine = "\n",
    };

It also has a constructor taking `IEnumerable<INode> preserveTextFormatting`,
listing nodes whose inner whitespace must be left exactly as parsed (<pre>,
<textarea> and friends).

MinifyMarkupFormatter options
-----------------------------

    public IEnumerable<string> PreservedTags { get; set; }
    public bool ShouldKeepStandardElements { get; set; }
    public bool ShouldKeepComments { get; set; }
    public bool ShouldKeepAttributeQuotes { get; set; }
    public bool ShouldKeepEmptyAttributes { get; set; }
    public bool ShouldKeepImpliedEndTag { get; set; }

    var formatter = new MinifyMarkupFormatter
    {
        ShouldKeepStandardElements = false,  //remove implied html/head/body
        ShouldKeepComments = false,          //strip comments
        ShouldKeepAttributeQuotes = false,   //remove unnecessary quotes
        ShouldKeepEmptyAttributes = false,   //drop attributes with an empty
                                             //value, e.g. class=""
        ShouldKeepImpliedEndTag = false,     //keep </li>, </p> etc. that HTML
                                             //allows to be omitted
    };

`PreservedTags` names the tags whose inner text must not be collapsed - set it
when your markup has whitespace-significant content the default list does not
cover.

XhtmlMarkupFormatter options
----------------------------

    public XhtmlMarkupFormatter()               //empty tags become self-closing
    public XhtmlMarkupFormatter(bool emptyTagsToSelfClosing)
    public bool IsSelfClosingEmptyTags { get; }

    var formatter = new XhtmlMarkupFormatter();       //<div /> for empty divs
    var formatter = new XhtmlMarkupFormatter(false);  //<div></div> instead


SOURCE POSITION TRACKING
========================

Track where each element appeared in the original source. There are three ways
in, and they answer slightly different questions.

    using CodeBrix.MarkupParse.Html.Parser;
    using CodeBrix.MarkupParse.Dom;
    using CodeBrix.MarkupParse.Text;

    //Option 1: via ISourceReference (requires IsKeepingSourceReferences)
    var parser = new HtmlParser(new HtmlParserOptions
    {
        IsKeepingSourceReferences = true,
    });
    var document = parser.ParseDocument("<!doctype html><body>");
    var bodyPos = document.Body.SourceReference.Position;
    //bodyPos.Line == 1, bodyPos.Column == 16, bodyPos.Position == 16

    //Option 2: via the OnCreated callback
    var bodyPos = TextPosition.Empty;
    var parser = new HtmlParser(new HtmlParserOptions
    {
        OnCreated = (IElement element, TextPosition position) =>
        {
            if (element.TagName == "BODY")
            {
                bodyPos = position;
            }
        },
    });

    //Option 3: via the OnToken callback (start AND end positions)
    var parser = new HtmlParser(new HtmlParserOptions
    {
        OnToken = (HtmlToken token, TextRange range) =>
        {
            if (token.Name == "body")
            {
                var start = range.Start;  //TextPosition
                var end = range.End;      //TextPosition
            }
        },
    });

`TextPosition` is a readonly struct in `CodeBrix.MarkupParse.Text`:

    public int Line { get; }       //1-based line number
    public int Column { get; }     //1-based column number
    public int Position { get; }   //1-based character offset from the start
    public int Index { get; }      //Position - 1, i.e. the 0-based offset
    public static readonly TextPosition Empty

It also supports comparison (`<`, `>`, `CompareTo`, `Equals`) and
`Shift(int columns)` / `After(char)` / `After(string)` for advancing a
position. `TextRange` pairs two of them as `Start` and `End`.

Note that `Index` is the property you want when slicing the original source
string; `Position` is 1-based and will be off by one.


CONFIGURATION
=============

`Configuration` is immutable and fluent. Each With/Without call returns a NEW
configuration instance - assign the result, never rely on mutation.

    using CodeBrix.MarkupParse;
    using CodeBrix.MarkupParse.Io;

    //Default configuration (no HTTP loading, no cookies)
    var config = Configuration.Default;

    //Enable HTTP document loading
    var config = Configuration.Default.WithDefaultLoader();

    //Enable HTTP loading with resource loading (images, stylesheets, etc.)
    var config = Configuration.Default.WithDefaultLoader(new LoaderOptions
    {
        IsResourceLoadingEnabled = true,
    });

    //Enable cookies
    var config = Configuration.Default.WithDefaultLoader().WithDefaultCookies();

    //Set culture/locale
    var config = Configuration.Default.WithCulture("en-US");

    //Enable meta refresh handling
    var config = Configuration.Default.WithMetaRefresh();

    //Enable locale-based encoding detection
    var config = Configuration.Default.WithLocaleBasedEncoding();

    //Add a custom service
    var config = Configuration.Default.With(myService);

    //Remove a service type
    var config = Configuration.Default.Without<IRequester>();

    //Check whether a service is registered
    bool hasLoader = config.Has<IDocumentLoader>();

The full `ConfigurationExtensions` surface (namespace CodeBrix.MarkupParse):

    IConfiguration With(this IConfiguration configuration, object service)
    IConfiguration With(this IConfiguration configuration,
                        IEnumerable<object> services)
    IConfiguration With<TService>(this IConfiguration configuration,
                        Func<IBrowsingContext, TService> creator)
    IConfiguration WithOnly<TService>(this IConfiguration configuration,
                        TService service)
    IConfiguration WithOnly<TService>(this IConfiguration configuration,
                        Func<IBrowsingContext, TService> creator)
    IConfiguration Without(this IConfiguration configuration, object service)
    IConfiguration Without(this IConfiguration configuration,
                        IEnumerable<object> services)
    IConfiguration Without<TService>(this IConfiguration configuration)
    bool Has<TService>(this IConfiguration configuration)
    IConfiguration WithDefaultLoader(this IConfiguration configuration,
                        LoaderOptions setup = null)
    IConfiguration WithDefaultCookies(this IConfiguration configuration)
    IConfiguration WithCulture(this IConfiguration configuration, string name)
    IConfiguration WithCulture(this IConfiguration configuration,
                        CultureInfo culture)
    IConfiguration WithMetaRefresh(this IConfiguration configuration,
                        Predicate<Url> shouldRefresh = null)
    IConfiguration WithLocaleBasedEncoding(this IConfiguration configuration)

`LoaderOptions` (namespace CodeBrix.MarkupParse.Io) is a sealed class with
three settable members:

    public bool IsNavigationDisabled { get; set; }
    public bool IsResourceLoadingEnabled { get; set; }
    public Predicate<Request> Filter { get; set; }

`Filter` is the hook for allowing or blocking individual requests - return
false to refuse one.


KEY DOCUMENT PROPERTIES
=======================

After parsing, `IDocument` / `IHtmlDocument` provides:

    document.Title                //The <title> text
    document.Head                 //The <head> element (IHtmlHeadElement)
    document.Body                 //The <body> element (IHtmlElement)
    document.DocumentElement      //The <html> root element
    document.All                  //All elements in the document
    document.Forms                //All <form> elements
    document.Images               //All <img> elements
    document.Scripts              //All <script> elements
    document.Anchors              //All <a name="..."> elements
    document.Links                //All <a href> and <area href> elements
    document.Url                  //The document URL
    document.CharacterSet         //The character encoding
    document.ContentType          //The MIME type
    document.Doctype              //The DOCTYPE declaration
    document.ReadyState           //Loading state
    document.Cookie               //Document cookies
    document.Referrer             //The referrer URL
    document.Source               //The underlying TextSource

    //Query methods
    document.GetElementById("id")
    document.GetElementsByClassName("class")
    document.GetElementsByTagName("tag")
    document.GetElementsByName("name")
    document.QuerySelector("css-selector")
    document.QuerySelectorAll("css-selector")

    //Creation methods
    document.CreateElement("tag")
    document.CreateTextNode("text")
    document.CreateComment("comment")
    document.CreateDocumentFragment()
    document.CreateAttribute("name")


KEY ELEMENT PROPERTIES
======================

Every `IElement` provides:

    element.TagName                //Tag name in uppercase (e.g. "DIV")
    element.LocalName              //Tag name in lowercase (e.g. "div")
    element.Id                     //The id attribute value
    element.ClassName              //The class attribute value
    element.ClassList              //ITokenList of class names
    element.Attributes             //INamedNodeMap of all attributes
    element.InnerHtml              //HTML content inside this element
    element.OuterHtml              //This element's complete HTML
    element.TextContent            //All text content (no HTML tags)
    element.NamespaceUri           //The element's namespace
    element.Prefix                 //The namespace prefix, if any
    element.Parent                 //Parent INode
    element.ParentElement          //Parent IElement
    element.ChildNodes             //All child INodes
    element.Children               //Child IElements only (IParentNode)
    element.FirstChild             //First child INode
    element.LastChild              //Last child INode
    element.FirstElementChild      //First child IElement (IParentNode)
    element.LastElementChild       //Last child IElement (IParentNode)
    element.NextSibling            //Next sibling INode
    element.PreviousSibling        //Previous sibling INode
    element.NextElementSibling     //Next sibling IElement
    element.PreviousElementSibling //Previous sibling IElement
    element.ChildElementCount      //Number of child elements (IParentNode)
    element.NodeType               //NodeType enum value
    element.NodeName               //Same as TagName for elements
    element.SourceReference        //ISourceReference (if tracking is enabled)


EXTENSION METHODS REFERENCE
===========================

Always include the correct `using` directive to reach these.

--- FormatExtensions (namespace: CodeBrix.MarkupParse) ---

    string html = node.ToHtml();                //Serialize to an HTML string
    string html = node.ToHtml(formatter);       //Serialize with a formatter
    node.ToHtml(textWriter);                    //Write to a TextWriter
    node.ToHtml(textWriter, formatter);         //Write with a formatter
    string html = node.Minify();                //Minified, default options
    string html = node.Prettify();              //Pretty, default options
    await node.ToHtmlAsync(textWriter);         //Async write to a TextWriter
    await node.ToHtmlAsync(stream);             //Async write to a Stream

--- NodeExtensions (namespace: CodeBrix.MarkupParse.Dom) ---

    string text = element.Text();               //Text content (== TextContent)
    elements.Text("new text");                  //Set text on many elements
    INode root = node.GetRoot();                //Root node
    IEnumerable<INode> d = node.GetDescendants();
    IEnumerable<INode> a = node.GetAncestors();
    bool isDesc = node.IsDescendantOf(parent);
    bool isAnc = parent.IsAncestorOf(node);
    Url url = node.HyperReference("relative/path");  //Resolve a relative URL

--- ParentNodeExtensions (namespace: CodeBrix.MarkupParse.Dom) ---

    parent.QuerySelector<IHtmlFormElement>("css");     //typed queries
    parent.QuerySelectorAll<IHtmlAnchorElement>("css");
    parent.PrependNodes(node1, node2);
    parent.AppendNodes(node1, node2);
    child.InsertBefore(node1, node2);
    child.InsertAfter(node1, node2);

--- QueryExtensions (namespace: CodeBrix.MarkupParse.Dom) ---

    nodes.QuerySelector("css");                 //also generic + ISelector forms
    nodes.QuerySelectorAll("css");
    nodes.GetElementsByClassName("cls");
    nodes.GetElementsByTagName("tag");

--- SelectorExtensions (namespace: CodeBrix.MarkupParse.Dom) ---

    elements.Eq(index)      elements.Gt(index)      elements.Lt(index)
    elements.Even()         elements.Odd()
    elements.Filter("css")  elements.Not("css")
    elements.Children()     elements.Siblings()     elements.Parent()
    elements.Next()         elements.Previous()

--- FormExtensions (namespace: CodeBrix.MarkupParse.Html.Dom) ---

    form.SetValues(fieldDictionary, createMissing: false)
    await form.SubmitAsync(new { name = "value" })
    await form.SubmitAsync(fieldDictionary, createMissing: false)
    await submitButton.SubmitAsync()

--- BrowsingContextExtensions (namespace: CodeBrix.MarkupParse) ---

    await context.OpenAsync("https://example.com");
    await context.OpenAsync(req => req.Content("<html>"));
    await context.OpenNewAsync();

--- ConfigurationExtensions (namespace: CodeBrix.MarkupParse) ---

    config.WithDefaultLoader()          config.WithDefaultCookies()
    config.WithCulture("en-US")         config.WithMetaRefresh()
    config.WithLocaleBasedEncoding()    config.With(service)
    config.Without<TService>()          config.Has<TService>()

--- HtmlParserExtensions (namespace: CodeBrix.MarkupParse.Html.Parser) ---

    await parser.ParseDocumentAsync(source);    //No cancellation token
    await parser.ParseHeadAsync(source);        //No cancellation token


COMMON USING STATEMENT COMBINATIONS
===================================

For most HTML parsing tasks, copy this block:

    using CodeBrix.MarkupParse;
    using CodeBrix.MarkupParse.Html.Parser;
    using CodeBrix.MarkupParse.Dom;

For typed element access (IHtmlAnchorElement, IHtmlFormElement, ...) and for
the forms API:

    using CodeBrix.MarkupParse.Html.Dom;

For custom formatting output, add one or more of:

    using CodeBrix.MarkupParse.Html;   //HtmlMarkupFormatter,
                                       //PrettyMarkupFormatter,
                                       //MinifyMarkupFormatter
    using CodeBrix.MarkupParse.Xhtml;  //XhtmlMarkupFormatter

For loading documents from URLs:

    using CodeBrix.MarkupParse;        //BrowsingContext, Configuration,
                                       //ConfigurationExtensions
    using CodeBrix.MarkupParse.Io;     //LoaderOptions

For source position tracking:

    using CodeBrix.MarkupParse.Text;                 //TextPosition, TextRange
    using CodeBrix.MarkupParse.Html.Parser;
    using CodeBrix.MarkupParse.Html.Parser.Tokens;   //HtmlToken, for OnToken


COMPLETE EXAMPLES
=================

Example 1 -- parse HTML and extract data
-----------------------------------------

    using CodeBrix.MarkupParse.Html.Parser;
    using System.Linq;

    var parser = new HtmlParser();
    var document = parser.ParseDocument(@"
        <html>
        <body>
            <h1>Products</h1>
            <ul>
                <li class='product' data-price='10.99'>Widget</li>
                <li class='product' data-price='24.99'>Gadget</li>
                <li class='product sale' data-price='7.50'>Doohickey</li>
            </ul>
        </body>
        </html>");

    //Get all product names
    var products = document.QuerySelectorAll("li.product")
        .Select(el => new
        {
            Name = el.TextContent,
            Price = el.GetAttribute("data-price"),
            OnSale = el.ClassList.Contains("sale")
        });

Example 2 -- manipulate the DOM
--------------------------------

    using CodeBrix.MarkupParse.Html.Parser;

    var parser = new HtmlParser();
    var document = parser.ParseDocument("<h1>Hello</h1><p>World</p>");

    //Add a new paragraph
    var p = document.CreateElement("p");
    p.TextContent = "Added dynamically";
    p.SetAttribute("class", "dynamic");
    document.Body.AppendChild(p);

    //Modify existing elements
    var h1 = document.QuerySelector("h1");
    h1.TextContent = "Modified Title";
    h1.SetAttribute("id", "main-title");

    //Remove an element
    var oldP = document.QuerySelector("p");
    oldP.Remove();

    Console.WriteLine(document.Body.InnerHtml);

Example 3 -- query with CSS selectors
--------------------------------------

    using CodeBrix.MarkupParse.Html.Parser;
    using CodeBrix.MarkupParse.Html.Dom;
    using System.Linq;

    var parser = new HtmlParser();
    var document = parser.ParseDocument(
        "<ul><li>First<li>Second<li class='blue'>Third"
        + "<li class='blue red'>Fourth</ul>");

    //CSS selector query
    var blueItems = document.QuerySelectorAll("li.blue");
    var texts = blueItems.Select(m => m.TextContent).ToList();
    //texts == ["Third", "Fourth"]

    //Single element query
    var first = document.QuerySelector("li:first-child");
    //first.TextContent == "First"

    //Typed query
    var form = document.QuerySelector<IHtmlFormElement>("form");  //null here

Example 4 -- pretty-print HTML
-------------------------------

    using CodeBrix.MarkupParse;
    using CodeBrix.MarkupParse.Html.Parser;
    using CodeBrix.MarkupParse.Html;

    var parser = new HtmlParser();
    var document = parser.ParseDocument("<div><p>Hello</p><p>World</p></div>");

    var pretty = document.ToHtml(new PrettyMarkupFormatter
    {
        Indentation = "  ",
        NewLine = "\n",
    });
    Console.WriteLine(pretty);

Example 5 -- minify HTML
-------------------------

    using CodeBrix.MarkupParse;
    using CodeBrix.MarkupParse.Html.Parser;
    using CodeBrix.MarkupParse.Html;

    var parser = new HtmlParser();
    var document = parser.ParseDocument(@"
        <html>
            <head><title>Test</title></head>
            <body>
                <p class="""">  Hello   World  </p>
                <!-- a comment -->
            </body>
        </html>");

    var minified = document.ToHtml(new MinifyMarkupFormatter
    {
        ShouldKeepStandardElements = false,
        ShouldKeepComments = false,
        ShouldKeepAttributeQuotes = false,
        ShouldKeepEmptyAttributes = false,
        ShouldKeepImpliedEndTag = false,
    });

    //Or, with every option left at its default:
    var quick = document.Minify();

Example 6 -- convert HTML to XHTML
-----------------------------------

    using CodeBrix.MarkupParse;
    using CodeBrix.MarkupParse.Html.Parser;
    using CodeBrix.MarkupParse.Xhtml;

    var parser = new HtmlParser();
    var document = parser.ParseDocument(
        "<br><img src='photo.jpg'><input type='text'>");

    var xhtml = document.ToHtml(XhtmlMarkupFormatter.Instance);
    //Void tags are properly closed: <br />, <img ... />, <input ... />

Example 7 -- load a web page and scrape data
---------------------------------------------

    using CodeBrix.MarkupParse;
    using CodeBrix.MarkupParse.Dom;
    using System.Linq;

    var config = Configuration.Default.WithDefaultLoader();
    var context = BrowsingContext.New(config);
    using var document = await context.OpenAsync(
        "https://en.wikipedia.org/wiki/Main_Page");

    var title = document.Title;
    var links = document.QuerySelectorAll("a[href]")
        .Select(a => a.GetAttribute("href"))
        .Where(href => href.StartsWith("http"))
        .Distinct()
        .ToList();

Example 8 -- track source positions
------------------------------------

    using CodeBrix.MarkupParse.Html.Parser;
    using CodeBrix.MarkupParse.Dom;
    using CodeBrix.MarkupParse.Text;

    var source = "<!doctype html>\n<body>\n  <p>Hello</p>\n</body>";

    var parser = new HtmlParser(new HtmlParserOptions
    {
        IsKeepingSourceReferences = true,
    });
    var document = parser.ParseDocument(source);

    var p = document.QuerySelector("p");
    var pos = p.SourceReference.Position;
    Console.WriteLine($"<p> at Line {pos.Line}, Column {pos.Column}, "
        + $"Offset {pos.Position}");

    //Index is the 0-based offset, so it can slice the original string
    var tail = source.Substring(pos.Index);

Example 9 -- extract all links with typed elements
---------------------------------------------------

    using CodeBrix.MarkupParse.Html.Parser;
    using CodeBrix.MarkupParse.Html.Dom;
    using System.Linq;

    var parser = new HtmlParser();
    var document = parser.ParseDocument(htmlString);

    var links = document.QuerySelectorAll<IHtmlAnchorElement>("a")
        .Select(a => new { Text = a.TextContent, Href = a.Href })
        .ToList();

    var images = document.QuerySelectorAll<IHtmlImageElement>("img")
        .Select(i => new { i.Source, i.AlternativeText })
        .ToList();

    var description = document
        .QuerySelector<IHtmlMetaElement>("meta[name=description]")
        ?.Content;

Example 10 -- create HTML from scratch
---------------------------------------

    using CodeBrix.MarkupParse;
    using CodeBrix.MarkupParse.Html;

    var context = BrowsingContext.New();
    using var document = await context.OpenNewAsync();

    document.Title = "My Page";

    var h1 = document.CreateElement("h1");
    h1.TextContent = "Welcome";
    document.Body.AppendChild(h1);

    var p = document.CreateElement("p");
    p.InnerHtml = "This is <strong>important</strong> content.";
    document.Body.AppendChild(p);

    Console.WriteLine(document.ToHtml(new PrettyMarkupFormatter()));

Example 11 -- read a table into rows and cells
-----------------------------------------------

    using CodeBrix.MarkupParse.Html.Parser;
    using CodeBrix.MarkupParse.Html.Dom;
    using System.Linq;

    var parser = new HtmlParser();
    var document = parser.ParseDocument(html);

    var table = document.QuerySelector<IHtmlTableElement>("table");

    foreach (var row in table.Rows)
    {
        var cells = row.Cells.Select(c => c.TextContent.Trim()).ToList();
        Console.WriteLine(string.Join(" | ", cells));
    }

Example 12 -- fill in and submit a form
----------------------------------------

    using System.Collections.Generic;
    using CodeBrix.MarkupParse;
    using CodeBrix.MarkupParse.Dom;
    using CodeBrix.MarkupParse.Html.Dom;

    var config = Configuration.Default.WithDefaultLoader().WithDefaultCookies();
    var context = BrowsingContext.New(config);
    using var document = await context.OpenAsync("https://example.com/login");

    var form = document.QuerySelector<IHtmlFormElement>("form#login");

    //Inspect what WOULD be sent, without sending it
    form.SetValues(new Dictionary<string, string>
    {
        ["username"] = "someone",
        ["password"] = "s3cret",
    });
    var request = form.GetSubmission();
    //DocumentRequest exposes Method (HttpMethod), Target (Url), Body (Stream),
    //MimeType, Headers, Referer and Source
    Console.WriteLine($"{request.Method} {request.Target}");

    //Or set the fields and submit in one call
    using var result = await form.SubmitAsync(
        new { username = "someone", password = "s3cret" });

    Console.WriteLine(result.QuerySelector("h1")?.TextContent);


MINIMUM VIABLE PROJECT
======================

Scaffold a new .NET 10 console project:

    dotnet new console -n MyHtmlParser --framework net10.0
    cd MyHtmlParser
    dotnet add package CodeBrix.MarkupParse.MitLicenseForever

MyHtmlParser.csproj ends up like this:

    <Project Sdk="Microsoft.NET.Sdk">

      <PropertyGroup>
        <OutputType>Exe</OutputType>
        <TargetFramework>net10.0</TargetFramework>
      </PropertyGroup>

      <ItemGroup>
        <PackageReference Include="CodeBrix.MarkupParse.MitLicenseForever" />
      </ItemGroup>

    </Project>

Program.cs:

    using System;
    using System.Linq;
    using CodeBrix.MarkupParse.Dom;
    using CodeBrix.MarkupParse.Html.Parser;

    var parser = new HtmlParser();
    var html = "<ul><li>Item 1</li><li>Item 2</li><li>Item 3</li></ul>";
    var document = parser.ParseDocument(html);

    var items = document.QuerySelectorAll("li")
        .Select(li => li.TextContent)
        .ToList();

    foreach (var item in items)
    {
        Console.WriteLine(item);
    }

Build and run:

    dotnet build
    dotnet run

Nothing else is required - no initialization call, no configuration file, no
native dependency. Add `.WithDefaultLoader()` and a BrowsingContext only when
you need to fetch documents over HTTP.


PERFORMANCE TIPS
================

  1. REUSE THE PARSER. `HtmlParser` instances are lightweight and can be reused
     across many `ParseDocument()` calls. Do not create a new parser per
     document unless you need different options.

  2. USE ParseHead() WHEN POSSIBLE. If you only need metadata from <head>
     (title, meta tags, link tags), `ParseHead()` stops once the head is
     complete instead of building the whole tree.

  3. USE SPECIFIC CSS SELECTORS. `QuerySelector("div.content > p.intro")` beats
     `QuerySelectorAll("*")` followed by LINQ filtering - let the selector
     engine do the work.

  4. PREFER QuerySelector OVER QuerySelectorAll. `QuerySelector()` stops at the
     first match; `QuerySelectorAll()` walks the whole subtree.

  5. AVOID UNNECESSARY ToHtml() CALLS. Serializing the DOM to a string is
     relatively expensive. To read data, use `TextContent` / `InnerHtml`
     directly rather than serializing the document.

  6. USE THE PARSER SKIP SWITCHES. `SkipComments`, `SkipScriptText`,
     `SkipRawText` and friends on `HtmlParserOptions` drop content during
     tokenization, which is cheaper than parsing it and then removing it.

  7. PRE-PARSE SELECTORS YOU REUSE. `CssSelectorParser` produces an `ISelector`
     that the `QuerySelector`/`QuerySelectorAll` overloads accept directly,
     which avoids re-parsing the same selector text in a loop.

  8. PARSE FROM A STREAM FOR LARGE INPUT. The `Stream` and
     `ReadOnlyMemory<char>` overloads avoid materializing a second full copy of
     the source as a `string`.

  9. DISPOSE DOCUMENTS FROM A BrowsingContext. When loading documents via
     `OpenAsync()`, dispose the document when done so its resources are
     released.

 10. NO EXTERNAL DEPENDENCIES. The library is self-contained: no native
     libraries, no platform-specific packages, no runtime dependencies. Add the
     NuGet package and it works, identically on Windows, Linux and macOS.


COMMON PITFALLS TO AVOID
========================

  1. DO NOT confuse the NuGet package id with the namespace.
     Package:   CodeBrix.MarkupParse.MitLicenseForever
     Namespace: CodeBrix.MarkupParse

  2. DO NOT use AngleSharp namespaces. Even though this is a fork, every
     namespace here is `CodeBrix.MarkupParse.*`; there are no `AngleSharp.*`
     namespaces in this library, and referencing both libraries in one project
     produces two unrelated sets of identically named types.

  3. DO NOT forget `using CodeBrix.MarkupParse.Dom;` when using
     `QuerySelector` on an `INodeList`, the typed generic overloads, `Text()`,
     or any other extension method that lives in that namespace.

  4. DO NOT forget `using CodeBrix.MarkupParse.Html.Parser;` when using
     `HtmlParser` directly or when calling the async parse extension methods.

  5. DO NOT target .NET versions below 10.0. This library requires .NET 10 or
     later.

  6. DO NOT forget to call `.WithDefaultLoader()` before using
     `BrowsingContext.OpenAsync()` with a URL. Without it, URL loading does not
     work.

  7. DO NOT confuse TextContent, InnerHtml and OuterHtml.
     TextContent is plain text (no tags), gathered recursively from all
     descendant text nodes. InnerHtml is the markup of the element's children.
     OuterHtml is the element itself plus its InnerHtml.

  8. DO NOT confuse TagName and LocalName.
     TagName is UPPERCASE ("DIV", "BODY"); LocalName is lowercase ("div",
     "body"). Compare with LocalName, or compare case-insensitively.

  9. DO NOT assume QuerySelector returns non-null. It returns null when
     nothing matches. Always null-check, or use `?.`.

 10. DO NOT expect :hover, :active or :focus to match anything. These are
     interaction-state pseudo-classes that need a rendering engine. This is a
     parser, not a browser, so they never match.

 11. DO NOT try to use this library for CSS stylesheet parsing. It parses CSS
     SELECTORS for querying, but not CSS property declarations, rules or
     stylesheets.

 12. DO NOT confuse the ToHtml() extension method with the OuterHtml property.
     They produce the same output on an element with the default formatter, but
     `ToHtml()` accepts an `IMarkupFormatter` for pretty, minified or XHTML
     output.

 13. DO NOT mutate a `Configuration` and expect it to change. Every
     `With...`/`Without...` call returns a NEW instance; you must assign the
     result and pass THAT to `BrowsingContext.New()`.

 14. DO NOT call `element.Clone()` expecting a shallow copy. The parameter
     defaults to `deep: true`.

 15. DO NOT look for template children with an ordinary selector.
     `IHtmlTemplateElement.Content` is a separate `IDocumentFragment`; the
     template's markup is not part of the surrounding tree.

 16. DO NOT slice the source string with `TextPosition.Position`. That property
     is 1-based; `TextPosition.Index` is the 0-based offset you want.

 17. DO NOT expect a shared parser instance to be thread-safe. Give each thread
     its own `HtmlParser`, and do not mutate one document from several threads.

 18. DO NOT parse a fragment without a context element. `ParseFragment`
     requires one, because HTML parsing rules depend on the surrounding
     element - the same markup parses differently inside <table> than inside
     <div>.


WHAT THIS PACKAGE DOES NOT DO
=============================

Do NOT attempt to use CodeBrix.MarkupParse for the following - it will not
work:

  * CSS stylesheet parsing or evaluation. It parses CSS selectors for
    querying, but does NOT parse or evaluate CSS stylesheets, rules or
    property declarations, and it computes no styles.
  * JavaScript or any other script execution. `<script>` content is text.
  * Rendering. There is no layout, no box model, no measurement, no image or
    PDF output, and therefore no geometry properties.
  * General-purpose HTTP. It can load documents from URLs, but it is not an
    HTTP client - use `HttpClient` for API calls.
  * XML parsing. Use `System.Xml`; this library implements the HTML parsing
    algorithm, which is deliberately lenient in ways XML is not.
  * Markdown or JSON parsing.
  * Sanitizing untrusted HTML. There is no allow-list scrubber; parsing
    untrusted markup and re-serializing it is not a security boundary.
  * Browser behaviour: no navigation history, no rendering-dependent
    pseudo-classes, no `getComputedStyle`, no viewport.

This library IS for: parsing HTML into a DOM, querying that DOM with CSS
selectors, traversing and manipulating nodes, and serializing the DOM back to
HTML.


WORKING EXAMPLES ON GITHUB
==========================

The test project is the executable specification for everything above, and
contains working code for virtually every feature. Browse it at:

  https://github.com/ellisnet/CodeBrix.MarkupParse/tree/main/tests/CodeBrix.MarkupParse.Tests

Feature-to-file map (each path below is relative to that folder):

  Complete usage examples (parsing, querying, DOM manipulation)
      Examples/WikiTests.cs
  README example (loading from a URL with BrowsingContext)
      Examples/ReadmeTests.cs
  Source position tracking (OnCreated, OnToken, SourceReference)
      Examples/Questions.cs
  Form submission
      Examples/FormsTests.cs
  CSS selector querying (comprehensive W3C selector tests)
      Css/CssW3CSelectorTests.cs
      Css/CssSelectorTests.cs
  CSS selector extensions (QuerySelector, QuerySelectorAll)
      Css/QueryExtensionsTests.cs
  DOM manipulation (element creation, insertion, removal)
      Html/DomManipulationTests.cs
      Html/DOMTests.cs
  HTML tokenization and parsing
      Html/HtmlTokenizationTests.cs
      Html/HtmlTreeTests.cs
  HTML formatting (pretty-print, minify, XHTML)
      Library/PrettyMarkupPrinterTests.cs
      Library/MinifyFormatterTests.cs
      Library/XhtmlFormatterTests.cs
      Library/MarkupFormatter.cs
  Async parsing
      Library/AsyncParsingTests.cs
  Configuration and BrowsingContext
      Library/BasicConfigurationTests.cs
      Library/BrowsingContextTests.cs
      Auxiliary/ConfigurationsExtensionsTests.cs
  Document creation and loading
      Library/DocumentCreationTests.cs
      Library/ContextLoadingTests.cs
  Parser options
      Library/ParsingOptionsTests.cs
  DOM extensions and common operations
      Library/DOMExtensionsTests.cs
      Library/DOMActionsTests.cs
      Library/CommonExtensionsTests.cs
  Format extensions (ToHtml, Text)
      Library/FormatExtensions.cs
  Node iteration and tree walking
      Library/NodeIteratorTests.cs
      Library/TreeWalkerTests.cs
  HTML tables
      Html/HtmlTableTests.cs
      Library/DOMTableTests.cs
  HTML forms (field values, submission, reset)
      Library/FormSetFieldValuesTests.cs
      Library/FormSubmission.cs
      Library/FormSubmitTests.cs
      Library/FormResetTests.cs
  SVG and MathML within HTML
      Html/HtmlWithSVGTests.cs
      Html/HtmlWithMathMLTests.cs
  URL parsing and validation
      Urls/UrlTests.cs
      Urls/UrlValidationTests.cs
      Urls/UrlApiTests.cs

To read one directly, fetch its raw content:

  https://raw.githubusercontent.com/ellisnet/CodeBrix.MarkupParse/main/tests/CodeBrix.MarkupParse.Tests/<path>

For example:

  https://raw.githubusercontent.com/ellisnet/CodeBrix.MarkupParse/main/tests/CodeBrix.MarkupParse.Tests/Examples/WikiTests.cs

A handful of tests reach the public internet and are marked with a Skip
reason; treat those as documentation of the URL-loading API rather than as
runnable examples.


QUICK REFERENCE CARD
====================

    Package    CodeBrix.MarkupParse.MitLicenseForever
    Assembly   CodeBrix.MarkupParse.dll   Target  .NET 10 or later
    License    MIT                        Deps    none
    Namespaces CodeBrix.MarkupParse, .Html.Parser, .Html.Dom, .Dom,
               .Html, .Xhtml, .Css.Dom, .Css.Parser, .Text, .Io

    Install         dotnet add package CodeBrix.MarkupParse.MitLicenseForever
    Parse string    var doc = new HtmlParser().ParseDocument(html);
    Parse stream    var doc = new HtmlParser().ParseDocument(stream);
    Parse async     var doc = await new HtmlParser().ParseDocumentAsync(html);
    Parse head      var head = new HtmlParser().ParseHead(html);
    Parse fragment  var nodes = new HtmlParser().ParseFragment(html, contextEl);
    Load URL        var doc = await BrowsingContext
                        .New(Configuration.Default.WithDefaultLoader())
                        .OpenAsync(url);

    Query first     var el = doc.QuerySelector("css-selector");
    Query all       var els = doc.QuerySelectorAll("css-selector");
    Typed query     var a = doc.QuerySelector<IHtmlAnchorElement>("a");
    By ID           var el = doc.GetElementById("id");
    By class        var els = doc.GetElementsByClassName("class");
    By tag          var els = doc.GetElementsByTagName("tag");

    Get text        string text = element.TextContent;
    Get inner       string inner = element.InnerHtml;
    Get outer       string outer = element.OuterHtml;
    Set text        element.TextContent = "new text";
    Set inner       element.InnerHtml = "<b>new</b>";

    Get attr        string val = element.GetAttribute("name");
    Set attr        element.SetAttribute("name", "value");
    Has attr        bool has = element.HasAttribute("name");
    Remove attr     element.RemoveAttribute("name");

    Class contains  bool has = element.ClassList.Contains("cls");
    Class add       element.ClassList.Add("cls");
    Class remove    element.ClassList.Remove("cls");
    Class toggle    element.ClassList.Toggle("cls");

    Create          var el = doc.CreateElement("tag");
    Append          parent.AppendChild(child);
    Insert HTML     el.Insert(AdjacentPosition.BeforeEnd, "<p>x</p>");
    Remove          parent.RemoveChild(child);   //or child.Remove()
    Replace         parent.ReplaceChild(newChild, oldChild);
    Clone           var copy = element.Clone(deep: true);   //deep is default

    Forms           form.SetValues(dict, createMissing: false);
                    await form.SubmitAsync(new { field = "value" });
                    var req = form.GetSubmission();   //inspect, do not send
                    form.Reset();  form.CheckValidity();

    To HTML         string html = node.ToHtml();
    Pretty          string html = node.ToHtml(new PrettyMarkupFormatter());
                    string html = node.Prettify();
    Minified        string html = node.ToHtml(new MinifyMarkupFormatter());
                    string html = node.Minify();
    XHTML           string html = node.ToHtml(XhtmlMarkupFormatter.Instance);

    Positions       new HtmlParserOptions { IsKeepingSourceReferences = true }
                    element.SourceReference.Position -> TextPosition
                    .Line  .Column  .Position (1-based)  .Index (0-based)

    THE FIVE RULES
      1. Namespaces are CodeBrix.MarkupParse.*, never AngleSharp.*.
      2. QuerySelector can return null - always check.
      3. WithDefaultLoader() is required before OpenAsync(url).
      4. Configuration is immutable - assign the result of every With() call.
      5. Dispose documents that came from a BrowsingContext.


================================================================================
END OF AGENT-README
================================================================================
