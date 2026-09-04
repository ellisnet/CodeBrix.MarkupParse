================================================================================
MAINTAINER-README: CodeBrix.MarkupParse
Notes for people and agents MAINTAINING this repository — not for package consumers
================================================================================

If you are consuming the NuGet package, stop reading and open AGENT-README.txt
instead. This file is about the repository itself.


PURPOSE AND SCOPE
=================

This repository produces exactly one NuGet package:

  Package id:   CodeBrix.MarkupParse.MitLicenseForever
  Assembly:     CodeBrix.MarkupParse.dll
  Project:      src/CodeBrix.MarkupParse/CodeBrix.MarkupParse.csproj
  Consumer doc: AGENT-README.txt (repo root)

One package, one AGENT-README, no sub-packages and no per-project
AGENT-README files.


REPOSITORY LAYOUT
=================

  CodeBrix.MarkupParse.slnx          solution; its Solution Items folder carries
                                     .gitignore, AGENT-README.txt,
                                     EXTRAS-README.txt, global.json,
                                     icon-codebrix-128.png, LICENSE,
                                     MAINTAINER-README.txt, README-INDEX.txt,
                                     README.md and THIRD-PARTY-NOTICES.txt, and
                                     its Tests folder carries the test project
  global.json                        selects the Microsoft.Testing.Platform
                                     test runner; pins no SDK version
  AGENT-README.txt                   consumer documentation; SHIPS in the nupkg
  MAINTAINER-README.txt              this file
  EXTRAS-README.txt                  non-package content in this repository
  README-INDEX.txt                   map of the README files
  README.md                          human-facing overview; SHIPS in the nupkg
  LICENSE                            MIT
  THIRD-PARTY-NOTICES.txt            upstream notices; SHIPS in the nupkg
  icon-codebrix-128.png              package icon; SHIPS in the nupkg
  src/CodeBrix.MarkupParse/          the one packable project
  tests/CodeBrix.MarkupParse.Tests/  the one test project

Inside src/CodeBrix.MarkupParse/ the folder names mirror the trailing namespace
segments, with the entry types at the project root:

  BrowsingContext.cs, Configuration.cs, FormatExtensions.cs and their
  interfaces, plus ModuleInit.cs      namespace CodeBrix.MarkupParse
  Attributes/                         DOM attribute metadata
  Browser/                            browsing-context plumbing
  Common/                             shared helpers and extension utilities
  Css/                                Css.Dom (ISelector and friends) and
                                      Css.Parser (CssSelectorParser)
  Dom/                                the DOM interfaces, the extension classes
                                      and Dom/Internal with the concrete
                                      implementations
  Html/                               parser (Html/Parser), typed elements
                                      (Html/Dom), construction, forms,
                                      input types, link rels, formatters
  Io/                                 requesters, responses, cookies,
                                      LoaderOptions
  Mathml/, Svg/, Media/               the non-HTML DOM element families
  Scripting/                          script-engine seams (no engine ships)
  Text/                               TextPosition, TextRange, TextSource
  Xhtml/                              XhtmlMarkupFormatter
  Properties/AssemblyInfo.cs          ComVisible(false) and the
                                      InternalsVisibleTo grant to the test
                                      assembly

Note that this repository does NOT use the family's separate
InternalsVisibleTo.cs file convention - the grant lives in
Properties/AssemblyInfo.cs, inherited from the upstream layout.


BUILDING
========

  dotnet build CodeBrix.MarkupParse.slnx

Requires the .NET 10 SDK. The library targets net10.0 only - no
multi-targeting, no netstandard target. There are no native dependencies, no
NuGet package references in the library project at all, and no pre-build steps.

GenerateDocumentationFile is on, so CS1591 (missing XML comment on a public
member) is a build warning. Fix it at the source by writing the doc comment;
never suppress it.

GeneratePackageOnBuild is true, so EVERY build - Debug or Release - also writes
a .nupkg into the project's bin/<Configuration>/ folder.


TESTING
=======

  dotnet test CodeBrix.MarkupParse.slnx

The suite is xUnit v3, roughly 3,600 test methods ported from the upstream
project. It uses plain xUnit `Assert.*` rather than the SilverAssertions style
the rest of the CodeBrix family prefers - that is deliberate, because the tests
came across from upstream and rewriting 3,600 assertions would destroy their
value as a differential check against upstream behaviour. New tests written
from scratch for this repository may use either style; do not mass-convert the
ported ones.

global.json at the repository root is load-bearing for testing. It has no
"sdk" section and pins no SDK version - runner selection is the only thing it
is there for:

    { "test": { "runner": "Microsoft.Testing.Platform" } }

The test project runs on Microsoft.Testing.Platform (xunit.v3), which no longer
supports the legacy VSTest bridge on the .NET 10 SDK. Do NOT delete global.json
- without it "dotnet test" fails outright with "Testing with VSTest target is
no longer supported by Microsoft.Testing.Platform on .NET 10 SDK and later".
Because the setting lives in global.json rather than in a csproj, it applies to
every "dotnet test" run anywhere in the repository, including CI. Keep the file
committed and keep it in the .slnx Solution Items folder.

There is no code-coverage collector in the test project; coverlet.collector is
not referenced.

Test data is embedded and copied by the test csproj:

  <EmbeddedResource Include="Pages\*.*" />
  <EmbeddedResource Include="Resources\*.bin" />
  <EmbeddedResource Include="Html\*.txt" />
  <Content Include="Resources\*" CopyToOutputDirectory="PreserveNewest" />

No environment variables, no opt-in switches and no special prep are needed.

A small number of tests reach the public internet (page-requester and
encoding-detection cases). Those that are known to be flaky against live sites
carry an explicit `[Fact(Skip = "...")]` reason - for example the Google form
submission in Examples/FormsTests.cs and one encoding case in
Library/DocumentEncodingTests.cs. If a test starts failing only when the
network is unavailable or a remote site changes, skip it with a reason rather
than deleting it.


PACKAGING AND PUBLISHING
========================

Pack is driven by the csproj alone; there is no pack script, no .nuspec and no
Directory.Build.props in this repository.

  dotnet pack src/CodeBrix.MarkupParse/CodeBrix.MarkupParse.csproj -c Release

(and, because GeneratePackageOnBuild is true, a plain build produces one too).

What ships inside the nupkg, from the csproj ItemGroup:

  icon-codebrix-128.png     PackageIcon
  README.md                 PackageReadmeFile
  AGENT-README.txt          consumer documentation for AI coding agents
  THIRD-PARTY-NOTICES.txt   upstream notices

MAINTAINER-README.txt, EXTRAS-README.txt and README-INDEX.txt are repository
content and are NOT packed - only AGENT-README.txt is.

PackageLicenseExpression is MIT and PackageRequireLicenseAcceptance is true.

Versioning is the CodeBrix date-stamped scheme, computed in the csproj from
System.DateTime.UtcNow:

  1.<years since _VersionBaseYear>.<day of year>.<minute of day>

  * major is pinned to 1;
  * minor is whole years since _VersionBaseYear (currently 2026);
  * build is the 1-based UTC day of year;
  * revision is the UTC minute of day, 0..1439, floored.

The value is strictly increasing over time, agrees between a local build and a
CI build in the same UTC minute, and is NOT SemVer - major/minor do not signal
API compatibility. Two builds inside one UTC minute produce the same version,
so never publish two packages from within a single minute. To re-baseline the
minor number, change _VersionBaseYear.

Publishing is done by hand from the produced .nupkg. Tag the repository with
the published version so that the latest git tag and the latest nuget.org
version agree - the family compliance check looks for that.


PROVENANCE AND VENDORED SOURCES
===============================

Substantially all of this repository is a fork of the open source AngleSharp
library, version 7.1.0, obtained from https://github.com/AngleSharp/AngleSharp
and licensed under the MIT License. THIRD-PARTY-NOTICES.txt is the
authoritative record; it also carries forward the upstream notices for third
party TEST DATA that came with the suite (the W3C CSS3 Selectors test suite and
the W3C DOM test suite, both under the W3C Software and Document License, plus
the other upstream-carried notices listed there).

Only code available under AngleSharp's MIT license was taken. No code from any
AngleSharp version published under a newer license has been copied, modified,
adapted or repurposed, and none may be. If you pull anything further from
upstream, confirm the license of that specific version FIRST and record it in
THIRD-PARTY-NOTICES.txt.

Rules for maintaining the forked code:

  * The port is a namespace re-rooting: `AngleSharp` -> `CodeBrix.MarkupParse`,
    with every sub-namespace preserved. Type names, member names and behaviour
    are unchanged, which is why upstream documentation and upstream sample code
    still apply to consumers once the using directives are swapped. Keep it
    that way - a gratuitous rename breaks that property and invalidates the
    ported test suite.
  * Files carry a `//Was previously: namespace AngleSharp...` provenance
    comment on their namespace declaration. Keep it, and add one to any file
    you bring across.
  * The word "AngleSharp" is expected in provenance comments, in
    THIRD-PARTY-NOTICES.txt and in README.md. It must NOT appear in a type
    name, a namespace or a public member name.
  * The library has zero NuGet dependencies and must keep it that way. If a
    change would need a package reference, it does not belong here.


CODING CONVENTIONS
==================

These CodeBrix family conventions apply to files written for this repository.

  * Target framework is net10.0 only. No multi-targeting.
  * Nullable reference types are OFF for the family. Never write `?` on a
    reference type and never use the null-forgiving `!` operator in new code.
    There are no `#nullable` directives and no nullable reference annotations
    anywhere in src/, but the forked sources DO still use the null-forgiving
    `!` operator in about three dozen files. Leave those alone rather than
    churning the diff against upstream; just do not add more.
  * No `global using` directives.
  * No `<ImplicitUsings>`. Every using is written out explicitly.
  * File-scoped namespaces (`namespace X;`), never block-scoped.
  * All using directives sit above the namespace declaration, System.* first
    and alphabetical within each group, with aliases last.
  * GenerateDocumentationFile is on. Every public type and member carries an
    XML doc comment. CS1591 is fixed at source - never suppressed.
  * No project-level warning suppression: no <NoWarn>, no <WarningLevel>0</>.
  * When you change a line of forked code, comment out the original with a
    `//was previously:` note rather than deleting it, wherever that stays
    readable.


NOTES
=====

  * The eight AI-agent pointer stubs (AGENTS.md, CLAUDE.md, .clinerules,
    .cursorrules, .cursor/rules/agent-readme.mdc, .windsurfrules,
    .github/copilot-instructions.md, .junie/guidelines.md) all point at
    README-INDEX.txt. They are maintained centrally across the CodeBrix family
    - do not edit them here.
  * `FormExtensions` has `SetValues` but no `GetValues` counterpart, matching
    upstream. Reading form values back is done through the typed control
    interfaces. If a `GetValues` is ever added, it is a new API, not a
    restoration - document it in AGENT-README.txt.
  * `IHtmlCollection<T>` derives from `IReadOnlyList<T>`, so every DOM
    collection is LINQ-friendly without an adapter.
  * There is no CSS stylesheet parser here, only the selector parser
    (Css/Parser/CssSelectorParser.cs). Upstream splits the full CSS support
    into a separate package; that package was not forked and nothing in this
    repository should imply it exists.
  * The solution file must keep its "Solution Items" folder (carrying
    AGENT-README.txt, LICENSE, README.md, THIRD-PARTY-NOTICES.txt and the icon)
    and its "Tests" folder holding the test project - the family compliance
    check verifies both.


================================================================================
END OF MAINTAINER-README
================================================================================
