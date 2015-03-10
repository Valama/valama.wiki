Builders are located at _src/Units/Builder_.

When creating a new builder, it should be helpful to look at existing ones.

## Input
A builder receives a _ProjectMemberTarget_ which specifies the source files and dependencies to be included.

Some functions also receive the current _MainWidget_.

## Settings
A builder can hold additional information, which can be saved to XML by implementing _load_ and _save_ accordingly.

Those can also be exposed to the user by implementing _init_ui_. Return _null_ if you do not provide a UI, return the corresponding widget if you do.

Make use of this only if absolutely necessary! Usually, the _ProjectMemberTarget_ should contain all information you need.

## Building
The building process happens in _build_. Your build directory is

`build/$(target.binary_name)/BUILDSYSTEM/`

where BUILDSYSTEM is the name of your backend. You have to make sure this directory exists.

The build process must include
* building all selected sources
* setting defines and dependencies according to the system's status
* copying all referenced data files to subdirectories of the build directory according to the data members, set build directory macros accordingly (`-X -DDATADIRNAME DATADIR` for valac)
* compiling and including all referenced gresources

In contrast to exporting, avoid duplicating files for building (e.g. use the original source files).

### Helper

You can use the _Helper_ class to take over some common work:
* _write_gresource_xml_ writes a gresource file based on a _ProjectMemberGResource_
* _write_config_vapi_ writes a vapi file containing definitions for data directories
* _copy_recursive_ recursively copies files and directories

## Exporting
Exporting (_export_) should result in a buildable and installable, self-contained copy of the project at

`export/$(target.binary_name)/BUILDSYSTEM/.`

You probably can share a lot of code with _build_.

Dependencies and defines must be represented completely (i.e. include all conditions!) in order to allow building on any machine.

You have to specify whether you provide export functionality as the return value of _can_export_.

## Running
The binary resulting from the build should be executed in _run_ and killed in _abort_run_.

## States
Whenever you start or finish the building process or run a binary etc. you should change the variable _state_ accordingly. A signal will be emitted automatically to notify other components of this change.
