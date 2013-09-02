There are two basic parts of the project. Valama is the actual IDE, Guanako is a reusable Vala auto-completion engine.

## Valama ##

The IDE code is located in `src/`.

### General ###

<table width="95%">
    <tr>
        <th align="left" width="200">Directory</th>
        <th align="left">Purpose</th>
    </tr>
    <tr>
        <td></td>
        <td>Main files. Program entry point, build up user interface.</td>
    </tr>
    <tr>
        <td>buildsystem/</td>
        <td>Build system plugins.</td>
    </tr>
    <tr>
        <td>common/</td>
        <td>Reusable components/functions for several program parts.</td>
    </tr>
    <tr>
        <td>dialogs/</td>
        <td>Application dialogs.</td>
    </tr>
    <tr>
        <td>project/</td>
        <td>Valama project related code.</td>
    </tr>
    <tr>
        <td>ui/</td>
        <td>User interface plugins.</td>
    </tr>
</table>

### UI components ###

Sources located in `src/ui/`.

<table width="95%">
    <tr>
        <th align="left" width="200">File</th>
        <th align="left">Purpose</th>
    </tr>
    <tr>
        <td>app_output.vala</td>
        <td>Handle output of started applications.</td>
    </tr>
    <tr>
        <td>breakpoints.vala</td>
        <td>Manage breakpoints/stepping.</td>
    </tr>
    <tr>
        <td>build_output.vala</td>
        <td>Handle output of build system.</td>
    </tr>
    <tr>
        <td>project_browser.vala</td>
        <td>GUI component for displaying and modifying a project's structure (files and packages).</td>
    </tr>
    <tr>
        <td>reports.vala</td>
        <td>List syntax errors in source code.</td>
    </tr>
    <tr>
        <td>search.vala</td>
        <td>Search text in source files.</td>
    </tr>
    <tr>
        <td>source_viewer.vala</td>
        <td>Display of source file.</td>
    </tr>
    <tr>
        <td>super_source_view.vala</td>
        <td>Source viewer abstraction.</td>
    </tr>
    <tr>
        <td>symbol_browser.vala</td>
        <td>Show all available symbols (namespaces, classes, etc.).</td>
    </tr>
    <tr>
        <td>ui_elements.vala</td>
        <td>Abstract UiElement class which all major UI components are based on (allows multithreaded GUI building)</td>
    <tr>
        <td>welcome_screen.vala</td>
        <td>Initial screen.</td>
    </tr>
</table>


## Guanako ##

Sources located in `guanako/`.

`guanako/data/syntax` contains the syntax rules Guanako uses to generate completion proposals.

<table width="95%">
    <tr>
        <th align="left" width="200">File / directory</th>
        <th align="left">Purpose</th>
    </tr>
    <tr>
        <td>guanako_frankenstein.vala</td>
        <td>Provides stepping through code.</td>
    </tr>
    <tr>
        <td>guanako_helpers.vala</td>
        <td>Various smaller helper functions.</td>
    </tr>
    <tr>
        <td>guanako_iterators.vala</td>
        <td>Provides functions for recursively iterating through a symbol's child symbols or a subroutine's statements.</td>
    </tr>
    <tr>
        <td>guanako.vala</td>
        <td>Contains the actual completion logic and provides the Guanako project class.</td>
    </tr>
    <tr>
        <td>reporter.vala</td>
        <td>Vala error interface.</td>
    </tr>
    <tr>
        <td>scanner/</td>
        <td>Upstream import from libvala to extend functionality (tracking of defines).</td>
    </tr>
</table>
