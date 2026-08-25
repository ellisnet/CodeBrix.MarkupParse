================================================================================
EXTRAS-README: CodeBrix.MarkupParse
Samples, tools and other content in this repository that is not part of a NuGet package
================================================================================

This repository ships no samples, no demo applications and no tools. It
contains exactly one packable project and one test project. The test project is
the only non-package content, and it carries a substantial set of test data.


THE TEST PROJECT
================

  Path:  tests/CodeBrix.MarkupParse.Tests/

The unit-test project is not packed and not published. It exists to lock down
parser, DOM, selector and serialization behaviour, and it doubles as the
worked-example set that AGENT-README.txt points consumers at under "WORKING
EXAMPLES ON GITHUB".

  dotnet test CodeBrix.MarkupParse.slnx

Roughly 3,600 test methods on xUnit v3, needing no environment variables, no
opt-in switches and no special prep. Folders:

  Examples/     The consumer-facing worked examples: WikiTests.cs (parsing,
                querying, manipulation), ReadmeTests.cs (loading a URL through
                a BrowsingContext), Questions.cs (source-position tracking),
                FormsTests.cs (form submission).
  Html/         The bulk of the suite - tokenization, tree construction, DOM
                behaviour, tables, SVG and MathML in HTML.
  Library/      Formatters, async parsing, configuration, browsing context,
                document creation and loading, parser options, DOM extensions,
                node iterators and tree walkers, and the four form suites.
  Css/          CSS selector coverage, including the W3C CSS3 Selectors test
                suite and a Slickspeed-derived performance-shaped suite.
  Urls/         Url parsing, validation, the Url API and MIME types.
  Io/           MIME type name tests.
  Auxiliary/    Configuration extension tests.
  Mocks/        Test doubles used across the suite.
  External/     PageRequester, SiteMapping and a MemoryStream helper - the
                plumbing the network-touching tests use.


OPTIONAL AND EMBEDDED TEST DATA
===============================

Three folders hold data rather than code. They are declared in the test csproj
as embedded resources, and Resources/ is additionally copied to the output
folder.

  Pages/        Captured HTML pages parsed as whole documents.
  Html/*.txt    Text fixtures used by the HTML suites.
  Resources/    Encoding fixtures - a set of .bin captures of real pages in
                Big5, GB2312, GB18030, Shift-JIS, ISO-8859-1, Windows-1251,
                Windows-1252 and UTF-8, plus a handful of .res captures and an
                XML file. These drive the character-encoding detection tests.

Some of this data carries third-party notices - notably the W3C CSS3 Selectors
test suite and the W3C DOM test suite, both under the W3C Software and Document
License. See THIRD-PARTY-NOTICES.txt before adding to, removing from or
redistributing any of it.


NETWORK-TOUCHING TESTS
======================

A small number of tests fetch live pages. Those known to be unreliable against
the public internet carry an explicit `[Fact(Skip = "...")]` reason - for
example the Google form submission in Examples/FormsTests.cs and one encoding
case in Library/DocumentEncodingTests.cs. Treat skipped network tests as
documentation of the URL-loading API rather than as runnable examples.


WHAT IS NOT IN THIS REPOSITORY
==============================

No samples/, libs/ or tools/ folder, no benchmark project and no scripts. bin/
and obj/ folders that appear after a build are ignored build output, not
repository content - note that because GeneratePackageOnBuild is true, those
folders also accumulate .nupkg files.

The sample snippets a reader will find in README.md (parse a string, query with
CSS selectors, manipulate the DOM, track source positions, load a document from
a URL) are documentation, not a project; fuller versions of all of them appear
in AGENT-README.txt under COMPLETE EXAMPLES.


================================================================================
END OF EXTRAS-README
================================================================================
