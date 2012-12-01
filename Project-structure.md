There are two basic parts of the project. Valama is the actual IDE, Guanako is a reusable vala auto-completion engine.

# Valama

The IDE code is located in _src_.

## General

<table width="95%">
    <tr>
        <th align="left" width="200">File</th>
        <th align="left">Purpose</th>
    </tr>
    <tr>
        <td>main.vala</td>
        <td>Contains the entry point; Builds the main window using UI components like SymbolBrowser</td>
    </tr>
    <tr>
        <td>project.vala</td>
        <td>Provides the project class which holds all information of a Valama project; loads and writes .vlp project files</td>
    </tr>
    <tr>
        <td>project_templates.vala</td>
        <td>Loads all available project templates and provides them as ProjectTemplate instances</td>
    </tr>
    <tr>
        <td>common.vala</td>
        <td>Provides helper functions for file operations</td>
    </tr>
</table>

## UI components
<table width="95%">
    <tr>
        <th align="left" width="200">File</th>
        <th align="left">Purpose</th>
    </tr>
    <tr>
        <td>ui_create_file_dialog.vala</td>
        <td>Dialog for adding new files to a project</td>
    </tr>
    <tr>
        <td>ui_create_project_dialog.vala</td>
        <td>Template selection widget; Dialog for creating new projects based on templates</td>
    </tr>
    <tr>
        <td>ui_elements.vala</td>
        <td>Abstract UiElement class which all major UI components are based on (allows multithreaded GUI building)</td>
    </tr>
        <td>ui_helpers.vala</td>
        <td>Provides a text entry widget that only allows specified characters</td>
    </tr>
    <tr>
        <td>ui_project_browser.vala</td>
        <td>GUI component for displaying and modifying a project's structure (files and packages)</td>
    </tr>
    <tr>
        <td>ui_project_dialog.vala</td>
        <td>Dialog showing a project's settings (name, version, ...)</td>
    </tr>
    <tr>
        <td>ui_symbol_browser.vala</td>
        <td>GUI component showing all available symbols (Namespaces, classes etc)</td>
    </tr>
</table>

# Guanako

Sources located in _guanako_.

_guanako/data/syntax_ contains the syntax rules guanako uses to generate completion proposals.

<table width="95%">
    <tr>
        <th align="left" width="200">File</th>
        <th align="left">Purpose</th>
    </tr>
    <tr>
        <td>guanako.vala</td>
        <td>Contains the actual completion logic and provides the Guanako project class</td>
    </tr>
    <tr>
        <td>guanako_iterators.vala</td>
        <td>Provides functions for recursively iterating through a symbol's child symbols or a subroutine's statements</td>
    </tr>
    <tr>
        <td>guanako_helpers.vala</td>
        <td>Various smaller helper functions</td>
    </tr>
</table>
