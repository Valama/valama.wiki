Templates are located in _data/templates_.

A template's internal name (in the following referred to as [name]) must consist of a-z and underscore.

Each template consists of
* the XML file _data/templates/[name].info_, which contains details about the template. This includes the author and the template's name as it is shown to the user. Both name and description can be given in different languages.
* a folder _data/templates/[name]_, which contains the actual source code. The valama project file must be called _data/templates/[name]/template.vlp_. The name inside the .vlp file will be overwritten with the name the user chooses when using the template.
* Optionally: A PNG image _data/templates/[name].png_, which will be shown in the template selection dialog.

# Creating a new template

The easiest way is to copy the _plain_vala_ template.

Then adjust _data/templates/[name].info_ to describe your template (At least in English) and put the template's source in _data/templates/[name]/src_.

Add all vala packages required to build and run the template in the template's .vlp file.

Once your template is ready, reinstall valama. Your template should then be available in valama.