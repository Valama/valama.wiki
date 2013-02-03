Guanako's central class is Guanako.project, which provides completion proposals based on included files and packages.

## Basic procedure:

Initiate Guanako:

1. Create your instance of Guanako.project

2. Add all source files to the project (using add_source_file)

3. Add all required vala packages (using add_packages)

4. Call update to initially build completion information

Then, you can retrieve your completion proposals (using propose_symbols).
Every time the user changes the file, call update_file and pass the new content so Guanako stays up to date.


## Managing source files and packages

### void add_source_file (SourceFile source_file)
Adds source_file to the project. You have to call update() yourself afterwards.

### void remove_file (SourceFile file)
Removes an included SourceFile from the project, then updates Guanako

### SourceFile[] get_source_files()
Returns all currently included source files

### void add_packages (string[] package_names)
Adds all vala packages in package_names as references to the project

### void remove_package (string package_name)
Removes the vala package package_name from the project's references

### void update()
Updates completion info of the entire project; where possible, use the faster update_file method.

## Retrieving completion proposals

### Gee.HashSet<Symbol>? propose_symbols (SourceFile file, int line, int col, string written)
Returns completion proposals for a given position inside the code as a HashSet of Vala.Symbol's.
The position is specified by _file_ (the current source file), _line_ and _col_ (cursor position inside the file by line and column).

### Symbol[] get_accessible_symbols (SourceFile file, int line, int col)
Returns symbols accessible from a given position in the code.

### Symbol? get_symbol_at_pos (SourceFile source_file, int line, int col)
Returns the symbol found at a given position in the code.

### string[] get_package_dependencies (string[] package_names)
Helper function that returns all packages the given packages depend on

### void update_file (Vala.SourceFile file, string? new_content = null)
If a file has been changed, call this function to update completion info of a given source file. Pass the file's altered content as new_content.

## Separate Installation
To install Guanako without Valama you only need `guanako` subdirectory and place `cmake` directory right into it (and you can use fancy git sparsecheckout (requires git >= 1.7.0)):

    git clone git://github.com/Valama/valama.git
    cd valama
    git config core.sparsecheckout true           # only required for sparsecheckout
    echo cmake >> .git/info/sparse-checkout       # only required for sparsecheckout
    echo guanako >> .git/info/sparse-checkout     # only required for sparsecheckout
    cd guanako
    ln -s ../cmake cmake
    echo guanako/cmake >> ../.git/info/exclude
    mkdir build
    cd build
    cmake ..
    make -j2

Then install it with root permissions:

    make install

### Requirements
 * cmake (>= 2.8.5)
 * valac (>= 0.16) (0.18 is recommended)
 * pkg-config
 * gobject-2.0
 * glib-2.0
 * gee-1.0 or gee-0.8
 * libvala-0.18 (>= 0.17) or newer libvala or libvala-0.16 (deprecated)
 * gtk+-3.0

If you use a newer `libvala` version you eventually have to update `cmake/guanako.cmake` manually.