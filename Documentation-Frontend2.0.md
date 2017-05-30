# General

<p>This documentation is about the Frontend of ‘Ontohub 2.0’, and describes the basic concept and structure. 
We want to provide a short overview of the new user interface and the available functions. The website ‘Ontohub.org’ should be improved by a simple and clear design, which gives the user a fast possibility to reach all important functions. This increases the user friendliness.</p>

# Landingpage

<p>When the user opens the website, he is supposed to get a clear landing page, where the featured repositories and popular ontologies are displayed. After login with your personal account you see your own repositories or featured ones, when you don’t have any repositories.
</p>
<p>A menu line should be displayed at the top of the website, which contains a search bar, that varies according to your location (global (all repositories), this organisation/user, this repository, this file, this OMS), and a possibility to login with your account.</p>
Among other things there is also a detailed search function, which is displayed, by a pop up with a filter function and a foldable input line, next to the simple search.

# Views

<p>There should be a standard view for all accesses, which consists of three modular tabs/panels (general panel structure (default): file browser - content - (optional) context).</p>
<p>In the mobile version is only one panel shown, and there are tabs for switching between panels.</p>
<p>The standard file browser has a normal tree structure (with the complexity: repo -> folder -> file -> OMS/mapping), but you can change it to the graph view.
The content panel is the standard middle panel, which shows the README.md and OMS details as default. Other content-panels are editor, history, diff, translation and translation-compare.
There are different options or popup selections, like “errors” or “download”, in the content menu line.
And on the right there is the context panel: error list, or commands: prove, translate, git (with staged files (each staged file with show diff action), commit message+button, revert, add to staged, multi-commit). This context panel are directly dependent on the content panel.</p>
<p>To this view you can add the functions listed below, to create your own view and to simplify both use and navigation. For example, the user can create n-panels for which he can decides what of the different variants he would like to see (Filebrowser or Content or Context).
Therefor he select in the different panel the desired function. The different panels have different menu lines depending on the category (see above for content and context).</p>
<p>The contents are displayed as the rights of the owner determine it. When you don’t use an account, you get only the basic overview and access to the datan and therefore you have only read rights.</p>

# Errors

In the editor, errors are dealt as follows: Errors be displayed at the corresponding lines. After clicking on this line, it will open a popup error message. There is also a popup function “errors” in the menu line of the panel, which allows you to jump back and forth between the errors (via "next error", "previous error").

# History

Another content panel is the history. This shows a list of commits, each with a message, dropdown button (showing list of changed files, each with a button to diff view), diff button (with button to diff view), browse button (jump to repo start page, but for this commit).

# Discussion with Ontohub programmers
We need to be linked-data compliant and define URLs (loc/ids) for all pages, see also https://github.com/ontohub/ontohub-backend/issues/9#issuecomment-281080416  The loc/id for an OMS is `/:user/:repository[/ref/:reference]/oms/:path_to_the_library//:oms`. Here the keyword oms (which is the default and leads to display of the oms details) should be replaced with edit, history, diff etc. Also combinations like oms+edit are possible (although in a first step, we might forbid them). Some combinations, like history+edit, are not useful. Errors need not be mentioned in the loc/id, because they are always displayed when they occur (both in the editor and in a separate list, which can be excluded with a noerrors anchor or query string).

Content panels should have a list of buttons for the possible alternative content panel forms, with the current form highlighted. (An additional "+" button will open a new panel instead of replacing the current one. But recall that this might be forbidden in a first step.)

The loc/id can also contain actions as suffix, after a ///. Actions can be prove, translate, git commit, ... An action will open a context panel. The available context actions (shown on the right) depend on the content panel. For example, oms -> prove, translate, edit -> git commit, history -> git revert, git reset, diff -> . If several content panels are shown, the union of actions is enabled. 

File browser should be hidden by default when diff or edit is selected.
