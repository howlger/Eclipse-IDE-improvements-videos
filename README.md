<sup>Past releases:
[2026-09](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2026-09)
[2026-06](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2026-06)
[2026-03](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2026-03)
[2025-12](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2025-12)
[2025-09](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2025-09)
[2025-06](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2025-06)
[2025-03](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2025-03)
[2024-12](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2024-12)
[2024-09](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2024-09)
[2024-06](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2024-06)
[2024-03](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2024-03)
[2023-12](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2023-12)
[2023-09](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2023-09)
[2023-06](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2023-06)
[2023-03](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2023-03)
[2022-12](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2022-12)
[2022-09](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2022-09)
[2022-06](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2022-06)
[2022-03](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2022-03)
[2021-12](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2021-12)
[2021-09](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2021-09)
[2021-06](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2021-06)
[2021-03](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2021-03)
[2020-12](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2020-12)
[2020-09](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2020-09)
[2020-06](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2020-06)
[2020-03](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2020-03)
[2019-12](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2019-12)
[2019-09](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2019-09)
[2019-06](https://github.com/howlger/Eclipse-IDE-improvements-videos/tree/2019-06)
</sup>

# +++ Work in progress (for December 9, 2026) +++<br>Eclipse IDE 2026-12 Improvements Video <!--# [Eclipse IDE 2026-12 Improvements Video](https://youtu.be/slu7xCKaSro)-->

* [December 9, 2026](https://calendar.google.com/calendar/event?eid=M3V0MDJ2NjRhaTE2ZDU0cW1rMzZlNmkycWYgZ2NoczdubTRudnBtODM3NDY5ZGRqOXRqbGtAZw&ctz=Europe/Berlin) ([calendar](https://calendar.google.com/calendar/embed?src=gchs7nm4nvpm837469ddj9tjlk@group.calendar.google.com&ctz=Europe/Berlin)) - [wiki](https://github.com/eclipse-simrel/.github/blob/main/wiki/Simultaneous_Release.md) - [website](https://eclipseide.org/) ([New & Noteworthy](https://eclipseide.org/release/noteworthy/2026-12/)) - [splash screen](https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/6906)
* Builds: [latest unreleased](https://download.eclipse.org/technology/epp/staging/) → [released](https://download.eclipse.org/technology/epp/downloads/release/2026-12/) ([*.aggrcon](https://github.com/eclipse-simrel/simrel.build/commits/main), update sites: [staging](https://download.eclipse.org/staging/2026-12), [release](http://download.eclipse.org/releases/2026-12))
* Social media: [Mastodon](https://mastodon.social/@EclipseIDE), [X](https://x.com/EclipseJavaIDE), [YouTube](https://www.youtube.com/user/EclipseFdn)


### Sources

 * Java, Maven, Gradle
    * Java Development Tools (JDT) 4.41→**4.42**: [Eclipse 4.42 - New and Noteworthy - Java Development Tools](https://www.eclipse.org/eclipse/news/4.42/jdt.html) ([log](https://github.com/eclipse-platform/www.eclipse.org-eclipse/commits/master/news/4.42/jdt.md)), commits [core](https://github.com/eclipse-jdt/eclipse.jdt.core/commits/master) [UI](https://github.com/eclipse-jdt/eclipse.jdt.ui/commits/master)
        * [Java 27](https://jdk.java.net/27/): issues [core](https://github.com/eclipse-jdt/eclipse.jdt.core/issues/4951)/[UI](https://github.com/eclipse-jdt/eclipse.jdt.ui/issues/2885)
    * EclEmma (Java code coverage) 3.1.12→**3.1.13**: [changes](https://www.eclemma.org/changes.html) ([JaCoCo](https://www.jacoco.org/jacoco/trunk/doc/changes.html)), [commits](https://github.com/eclipse/eclemma/commits/master)
    * (M2Eclipse (Maven) 2.12.0→**2.12.1**: [release notes](https://github.com/eclipse-m2e/m2e-core/blob/main/RELEASE_NOTES.md#2121), [commits](https://github.com/eclipse-m2e/m2e-core/compare/2.12.0...2.12.1), [issues](https://github.com/eclipse-m2e/m2e-core/issues?q=is%3Aissue+sort%3Aupdated-desc+is%3Aclosed))
        * (LemMinx-Maven 0.12.0→**0.13.0** ([included via m2e](https://github.com/eclipse-m2e/m2e-core/blob/master/org.eclipse.m2e.editor.lemminx/pom.xml#L47)): [release notes](https://github.com/eclipse/lemminx-maven/releases/tag/0.13.0), [commits](https://github.com/eclipse/lemminx-maven/compare/0.12.0...0.13.0), [issues](https://github.com/eclipse/lemminx-maven/issues?q=is%3Aissue+sort%3Aupdated-desc+is%3Aclosed))
    * (Buildship (Gradle) 3.1.11→**3.1.12**: [review](https://projects.eclipse.org/projects/tools.buildship/releases/3.1.12), [commits](https://github.com/eclipse/buildship/commits/master), [announcements](https://discuss.gradle.org/tag/buildship-release))
 * General
    * **Platform** 4.41→**4.42**: [Eclipse 4.42 - New and Noteworthy - Platform and Equinox](https://www.eclipse.org/eclipse/news/4.42/platform.html) ([log](https://github.com/eclipse-platform/www.eclipse.org-eclipse/commits/master/news/4.42/platform.md)), commits [UI](https://github.com/eclipse-platform/eclipse.platform.ui/commits/master) [platform](https://github.com/eclipse-platform/eclipse.platform/commits/master)
    * ([Marketplace Client (MPC)](https://projects.eclipse.org/projects/technology.packaging.mpc) 1.13.1→**1.14.0**: [commits](https://github.com/eclipse-mpc/epp.mpc/commits/master), [issues](https://github.com/eclipse-mpc/epp.mpc/issues))
    * ([Mylyn](https://projects.eclipse.org/projects/tools.mylyn) (task-focused UI) 4.12.0→[**4.13.0**](https://github.com/eclipse-mylyn/org.eclipse.mylyn/milestone/16?closed=1): [commits](https://github.com/eclipse-mylyn/org.eclipse.mylyn/commits/main))
    * ([Oomph](https://projects.eclipse.org/projects/tools.oomph) 1.42→**1.43**: [commits](https://github.com/eclipse-oomph/oomph/commits/master), [issues](https://github.com/eclipse-oomph/oomph/issues?q=is%3Aissue+is%3Aclosed+sort%3Aupdated-desc))
    * EPP: [changelog](https://github.com/eclipse-packaging/packages/blob/master/CHANGELOG.md#2026-12), [commits](https://github.com/eclipse-packaging/packages/commits/master), [issues](https://github.com/eclipse-packaging/packages/issues)
 * J**Git**/EGit 7.8→**8.0**: wiki [JGit](https://github.com/eclipse-jgit/jgit/wiki/New-and-Noteworthy)/[EGit](https://github.com/eclipse-egit/egit/wiki/New-and-Noteworthy), review [JGit](https://projects.eclipse.org/projects/technology.jgit/releases/8.0.0)/[EGit](https://projects.eclipse.org/projects/technology.egit/releases/8.0.0), commits [JGit](https://github.com/eclipse-jgit/jgit/commits/master)/[EGit](https://github.com/eclipse-egit/egit/commits/master)
 * Web, XML
     * [Wild Web Developer](https://projects.eclipse.org/projects/tools.wildwebdeveloper) 1.4.1→**1.4.3**: [GitHub](https://github.com/eclipse-wildwebdeveloper/wildwebdeveloper), [commits](https://github.com/eclipse-wildwebdeveloper/wildwebdeveloper/commits/master/)
        * (JavaScript/TypeScript language server ([`"typescript": "..."`](https://github.com/eclipse-wildwebdeveloper/wildwebdeveloper/blob/master/org.eclipse.wildwebdeveloper/package.json#L6); `plugins/org.eclipse.wildwebdeveloper_<version>/node_modules/typescript/package.json`): 6.0.3 [releases](https://github.com/microsoft/TypeScript/releases), [6.0](https://devblogs.microsoft.com/typescript/announcing-typescript-6-0))
        * [LemMinX](https://projects.eclipse.org/projects/technology.lemminx) 0.31.2→**0.40.0** ([`org.eclipse.lemminx ... <version>...</version>`](https://github.com/eclipse-wildwebdeveloper/wildwebdeveloper/blob/master/target-platform/target-platform.target#L55-L59)): [GitHub](https://github.com/eclipse/lemminx), [changelog](https://github.com/eclipse-lemminx/lemminx/blob/main/CHANGELOG.md#0400-november-27-2026)
     * ([TM4E](https://projects.eclipse.org/projects/technology.tm4e) (TextMate) 0.18.0: [GitHub](https://github.com/eclipse/tm4e), [review](https://projects.eclipse.org/projects/technology.tm4e/releases/0.18.0), [releases](https://github.com/eclipse/tm4e/releases), [commits](https://github.com/eclipse/tm4e/compare/0.17.2...0.18.0))
     * [LSP4E](https://projects.eclipse.org/projects/technology.lsp4e) (LSP Eclipse IDE integration) 0.30.8→**0.31.1**: [GitHub](https://github.com/eclipse/lsp4e), [releases](https://github.com/eclipse/lsp4e/releases), [commits](https://github.com/eclipse/lsp4e/compare/0.30.8...0.31.1), [review](https://projects.eclipse.org/projects/technology.lsp4e/releases/0.31.1)
     * ([LSP4J](https://projects.eclipse.org/projects/technology.lsp4j) (LSP Java binding) 1.0.0: [GitHub](https://github.com/eclipse/lsp4j), [releases](https://github.com/eclipse/lsp4j/releases), [commits](https://github.com/eclipse/lsp4j/compare/v0.24.0...v1.0.0), [review](https://projects.eclipse.org/projects/technology.lsp4j))
     * ([Web Tools Platform](https://projects.eclipse.org/projects/webtools) 3.43→**3.44**: commits [JSF](https://github.com/eclipse-jsf/webtools.jsf/commits/master/)/[JEE](https://github.com/eclipse-jeetools/webtools.javaee/commits/master/)/[Dali](https://github.com/eclipse-dali/webtools.dali/commits/master/)/[Server Tools](https://github.com/eclipse-servertools/servertools/commits/master/)/[Source Editing](https://github.com/eclipse-sourceediting/sourceediting/commits/master/))
 * (Eclipse Plug-in Development)
    * (**PDE** 4.41→**4.42**: [Eclipse 4.42 - New and Noteworthy - Plug-in Development Environment](https://www.eclipse.org/eclipse/news/4.42/pde.html) ([log](https://github.com/eclipse-platform/www.eclipse.org-eclipse/commits/master/news/4.42/pde.md)), [commits](https://github.com/eclipse-pde/eclipse.pde/commits/master/))
 * (C/C++, PHP)
     * ([CDT](https://projects.eclipse.org/projects/tools.cdt) (C/C++) 12.6.0→**12.7.0**: [_New & Noteworthy_](https://github.com/eclipse-cdt/cdt/blob/main/NewAndNoteworthy/CDT-12.7.md), [releases](https://github.com/eclipse-cdt/cdt/releases), [commits](https://github.com/eclipse-cdt/cdt/compare/cdt_12_6...cdt_12_7), [issues](https://github.com/eclipse-cdt/cdt/issues?q=is%3Aissue+sort%3Aupdated-desc))
        * ([CDT-LSP](https://github.com/eclipse-cdt/cdt-lsp) 3.7.0→**3.8.0**: [commits](https://github.com/eclipse-cdt/cdt-lsp/commits/main/), [releases](https://github.com/eclipse-cdt/cdt-lsp/releases))
        * ([Embedded CDT](https://projects.eclipse.org/projects/iot.embed-cdt) (C/C++ for Arm/RISC-V) 6.8.0: [GitHub](https://github.com/eclipse-embed-cdt/eclipse-plugins), [commits](https://github.com/eclipse-embed-cdt/eclipse-plugins/compare/v6.7.0...v6.8.0), [review](https://projects.eclipse.org/projects/iot.embed-cdt/releases/6.8.0), [news](https://eclipse-embed-cdt.github.io/news/))
    * ([PDT](https://projects.eclipse.org/projects/tools.pdt) (PHP) 8.4.0: [issues](https://github.com/eclipse/pdt/issues?q=is%3Aissue+sort%3Aupdated-asc), [commits](https://github.com/eclipse/pdt/commits/master), [release](https://github.com/eclipse-pdt/pdt/releases/tag/R8_4_0))


### Features to show

 * **Java<!-- [📽️](https://youtu.be/slu7xCKaSro?t=17)-->**
     * Built-in Java 27 support (no new language features), including profiling
     * Java editor
        * [New quick assist to toggle between `System.out` and `IO`](https://eclipse.dev/eclipse/markdown/?f=news/4.42/jdt.md#toggle-between-systemout-and-io-with-quick-assist)
        * [New quick fix for converting `Map.of` calls to `Map.ofEntries`](https://eclipse.dev/eclipse/markdown/?f=news/4.42/jdt.md#new-quick-fix-for-converting-mapof-calls-to-mapofentries)
        * [New refactoring: _Change Record Signature..._](https://eclipse.dev/eclipse/markdown/?f=news/4.42/jdt.md#add-refactor-to-change-signature-for-record)
        * [New syntax coloring for fenced Java Markdown comments](https://eclipse.dev/eclipse/markdown/?f=news/4.42/jdt.md#new-syntax-coloring-for-fenced-java-markdown-comments)
     * [_Clean Up_ dialog: _Select All_, _Deselect All_, and _Deselect All Tabs_](https://eclipse.dev/eclipse/markdown/?f=news/4.42/jdt.md#deselect-all-tabs-in-the-clean-up-dialogs)
     * ([_New > Compact Source File_: the package can now be specified](https://github.com/eclipse-jdt/eclipse.jdt.ui/commit/46e4b95f19274ef010b485635fcf636b855898d3))
     * ([Quick fix on undefined methods proposes deprecated methods last: _Change to deprecated method '...'_](https://github.com/eclipse-jdt/eclipse.jdt.ui/commit/059483fc70a56129b501ee1fd87e5cafe0c885c1))
     * JUnit
        * [More accurate JUnit execution times](https://eclipse.dev/eclipse/markdown/?f=news/4.42/jdt.md#more-accurate-junit-execution-times)
        * [Reload imported JUnit test results](https://eclipse.dev/eclipse/markdown/?f=news/4.42/jdt.md#reload-imported-junit-test-results)
        * [JUnit test run history survives restarts](https://eclipse.dev/eclipse/markdown/?f=news/4.42/jdt.md#junit-test-run-history-survives-restarts)
        * [Disabled parameterized tests in the JUnit view](https://eclipse.dev/eclipse/markdown/?f=news/4.42/jdt.md#disabled-parameterized-tests-in-the-junit-view)
        * [Exclude and re-include enum test values](https://eclipse.dev/eclipse/markdown/?f=news/4.42/jdt.md#exclude-and-re-include-enum-test-values)
     * Debug
        * [_Variables_ and _Expressions_ views: Pin fields to the top](https://eclipse.dev/eclipse/markdown/?f=news/4.42/jdt.md#pin-fields-to-the-top-of-the-variables-view)
     * [Performance](https://github.com/search?utf8=%E2%9C%93&q=performance+OR+speed+OR+faster+org%3Aeclipse-jdt+committer-date%3A2026-09-05..2026-12-10&s=committer-date&o=desc&type=Commits)
        * [Read the types of a project out of the UI thread in the JUnit launch tab](https://github.com/eclipse-jdt/eclipse.jdt.ui/commit/a4ab1b5075909101501ad2feb162a6a740510704)
        * [Compute compiler options lazily in determineIfOnClasspath](https://github.com/eclipse-jdt/eclipse.jdt.core/commit/bb43114e42b4b4d8222d86fbcac45ca6b19a0972)
        * [Fix cubic behaviour of JLS 18.4 dependency closure](https://github.com/eclipse-jdt/eclipse.jdt.core/commit/32fea84f7f875e8744361f4b357023a4816103be)
        * [ECJ takes minutes to compile nested flatMap lambdas when flatMap is redeclared in super interfaces](https://github.com/eclipse-jdt/eclipse.jdt.core/commit/de4b01ce0fdbdf80cefc2739e625250fcc28c955)
     * (**Maven<!-- [📽️](https://youtu.be/slu7xCKaSro?t=000)-->**)
     * (**Gradle<!-- [📽️](https://youtu.be/slu7xCKaSro?t=000)-->**)
 * **General/Platform<!-- [📽️](https://youtu.be/slu7xCKaSro?t=180)-->**
     * _Console_ view:
        * [_Compare with Clipboard_](https://eclipse.dev/eclipse/markdown/?f=news/4.42/platform.md#compare-console-output-with-clipboard)
        * [_Find/Replace_ overlay](https://eclipse.dev/eclipse/markdown/?f=news/4.42/platform.md#findreplace-overlay-in-the-console-view) (can be disabled in the preferences _General > Editors > Text Editors_ by enabling _Restrict find/replace overlay to text editors_)
     * _Terminal_ view:
        * [Terminal tab now has a right-click menu](https://github.com/eclipse-platform/eclipse.platform/commit/de35909ff38a71cb9df3ff390999c7a618b4c4cc): _Close_, _Close Others_, _Close Terminals to the Left_, _Close Terminals to the Right_, _Close All_
        * [Add "Preferences" entry to Terminal view menu](https://github.com/eclipse-platform/eclipse.platform/commit/d5a6f21f9d741e94924816830258e26f703aa61e)
        * [Allow specifying default local terminal shell on Windows systems](https://github.com/eclipse-platform/eclipse.platform/commit/b13263fea8fc5d7468d7e53eacada526f1cefdad): in the preferences _Terminal > Local Terminal_
     * [New _Unified Diff_ setting: _Fold unchanged regions, keeping a few lines of context around each change_](https://github.com/eclipse-platform/eclipse.platform/commit/aa2fb6d6cc101d81f7c3e952b2c2580b1596abc8): requires the experimental _Unified Diff_ to be enabled in the preferences _General > Compare/Patch_
     * [UI](https://github.com/search?utf8=%E2%9C%93&q=dark+OR+light+OR+theme+OR+layout+org%3Aeclipse-platform+org%3Aeclipse-jdt+committer-date%3A2026-09-05..2026-12-10&s=committer-date&type=Commits)
        * [Switch theme via menu: _Window > Appearance > Themes_](https://eclipse.dev/eclipse/markdown/?f=news/4.42/platform.md#switch-themes-from-the-window-menu)
        * ([_Filtered trees keep selection_](https://eclipse.dev/eclipse/markdown/?f=news/4.42/platform.md#filtered-trees-keep-your-selection)), e.g. in the _Preferences_ dialog, use the filter, select an item and then clear the filter
        * ([`DateTime` follows the dark theme and honors custom colors (Windows)](https://eclipse.dev/eclipse/markdown/?f=news/4.42/platform.md#datetime-follows-the-dark-theme-and-honors-custom-colors-windows))
        * ([Visible selection in unfocused trees and tables (Windows)](https://eclipse.dev/eclipse/markdown/?f=news/4.42/platform.md#visible-selection-in-unfocused-trees-and-tables-windows))
     * ([Minimum glibc version raised to 2.34 on Linux](https://eclipse.dev/eclipse/markdown/?f=news/4.42/platform.md#minimum-glibc-version-raised-to-234-on-linux))
 * **Git<!-- [📽️](https://youtu.be/slu7xCKaSro?t=442)-->**
     * _Git Repositories_ view:
        * [Create new files and folders in the working tree](https://github.com/eclipse-egit/egit/commit/0d77f04f5be2547edefe8026930c26620b452c1a)
        * [Group repository maintenance and removal commands into submenus](https://github.com/eclipse-egit/egit/commit/61d1f104d078a278427b31899f57592eeb822222):
           * _Maintenance_: _Clean..._ and _Collect Garbage_
           * _Remove Repository_: _Remove Repository from View_ and _Delete Repository..._
     * [Show fetch and push results as notifications by default](https://github.com/eclipse-egit/egit/commit/a4aa387ddcca8a47e95b28be08c508701329f546)
     * ([Staging view: don't let the warning hide the commit message](https://github.com/eclipse-egit/egit/commit/5079f9272a4daba2accf2598e82b40e1708ca853))
     * Better submodule support:
        * [Submodule Update: serialize against discard and stash jobs](https://github.com/eclipse-egit/egit/commit/6f27d53cc30a53ac79c5c7ad8205d405b2a65737)
        * [Offer to update submodules when checking out a branch](https://github.com/eclipse-egit/egit/commit/3a5ee167a39c3bc8674b2fdd638995ba546b4f5c)
        * [Staging View: offer Update Submodule instead of Replace With](https://github.com/eclipse-egit/egit/commit/67c0d6619f49a55286e98d58bc8f3f21f5de9d2e)
     * Performance:
        * [Remove global lock from GitProjectData cache lookups](https://github.com/eclipse-egit/egit/commit/83c9c7a673cf20a523a677603f66d119e02373db)
        * [Do not restart a running Git status computation](https://github.com/eclipse-egit/egit/commit/8b73b644705f7b1a9f50eae79b77c310604ee782)
        * [RenameTracker: Avoid unnecessary commit body reading](https://github.com/eclipse-egit/egit/commit/13bd77fcfb2ad36502924dd888fcc5476dbd1553)
        * [IndexDiffCacheEntry: use a JobGroup instead of a Semaphore to throttle reloads](https://github.com/eclipse-egit/egit/commit/1ac1f8a0e978cda820917ba32136fbaf6161fa9b)
        * [IndexDiffCacheEntry: don't rerun a reload into a canceling job group](https://github.com/eclipse-egit/egit/commit/994b08be842da56d12f5e8f638b4ea8968e216bc)
        * [ResourceRefreshHandler: Speed up refreshing resources after a checkout](https://github.com/eclipse-egit/egit/commit/31e40f16d7743b255eee3615c2c0a18944da467f)
        * [ResourceRefreshHandler: Look up project locations by key](https://github.com/eclipse-egit/egit/commit/67135fecd4b9910e77d826d306c377942a8505df)
        * [ProjectUtil: avoid repeatedly calculating absolute project paths](https://github.com/eclipse-egit/egit/commit/8088f4e9cc41f4a4361552eb86106ef18389048f)
        * [Stop building a path for every node of a serialized tree](https://github.com/eclipse-platform/eclipse.platform/commit/8fa7d88c3a6c625d90cc8a43c25e5327ba9fcb71) (faster shutdown)
        * [Speed up FileSystemResourceManager.resourceForLocation()](https://github.com/eclipse-platform/eclipse.platform/commit/b21fadb7d9cdb12d07aa67332976dafaf7e97571)
 * **Web<!-- [📽️](https://youtu.be/slu7xCKaSro?t=483)-->**
     * XML (including Maven POM):
        * [Exclude regions from formatting via `<!-- @formatter:off -->` ... `<!-- @formatter:on -->`](https://github.com/eclipse-lemminx/lemminx/issues/1648)
        * [New general quick fixes](https://github.com/eclipse-lemminx/lemminx/pull/1903), e.g.:
           * Double dash in comment: _Replace '--' with '- -'_, e.g. in `<!-- -- -->`
           * `<` in an attribute value: _Replace '<' with '&lt;'_, e.g. in `<e a="1 < 2"/>`
           * Attribute not unique: _Remove '...' attribute_, e.g. on the second attribute in `<e a="" a=""/>`
           * (Illegal content: _Remove illegal content_, e.g. on `...` at the beginning of the document, before the root element)
        * [After an attribute, automatically insert quotes when typing `=`](https://github.com/eclipse-lemminx/lemminx/issues/342) (can be disabled in the preferences _XML (Wild Web Developer) > Enable Auto Quote of XML attributes_; see also [WWD commit](https://github.com/eclipse-wildwebdeveloper/wildwebdeveloper/commit/4847eac097eac294d5db11c603e3345f52955ec9))
        * [New schema-related quick fixes: _Insert required attributes_, _Remove '...' attribute_, _Insert all expected elements_, _Insert only required elements_](https://github.com/eclipse-lemminx/lemminx/pull/1888)
        * Performance: Reduced memory usage for the DOM and when editing (pull requests: [1](https://github.com/eclipse-lemminx/lemminx/pull/1802), [2](https://github.com/eclipse-lemminx/lemminx/pull/1803), [3](https://github.com/eclipse-lemminx/lemminx/pull/1804), [4](https://github.com/eclipse-lemminx/lemminx/pull/1805))
        * ([File path completion in `<?xml-model href="..." ?>`](https://github.com/eclipse-lemminx/lemminx/issues/1307))
 * (**Under development**)
    * ([Initiative 31](https://github.com/swt-initiative31/): Prototyping work for candidate technology evaluation on Eclipse SWT)
    * ([JDT to support javac instead of ecj](https://www.eclipse.org/lists/jdt-dev/msg02333.html), driven by jdtls: [incubator](https://github.com/eclipse-jdtls/eclipse-jdt-core-incubator/labels/javac), [commits](https://github.com/eclipse-jdt/eclipse.jdt.core/compare/master...eclipse-jdtls:eclipse-jdt-core-incubator:dom-with-javac))
    * ([Gradle: Kotlin DSL support](https://github.com/eclipse/buildship/pull/1259): `build.gradle.kts` (does not work on Windows yet))
    * ([Debug: show values inline](https://www.eclipse.org/eclipse/news/4.23/platform.php#inline-debug-values) (not yet supported in Java, JavaScript, etc.))


## Publish
* → [As YouTube video](https://www.youtube.com/playlist?list=PLnh_8hTD4yvnhXSttuewEKgKkmlIj_ND-) (title prefix until release: `+++Coming on December 9, 2026+++ `)
