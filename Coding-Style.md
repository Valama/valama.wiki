_"Code is much more often read than written"_ (Guido Van Rossum)

A consistent programming style helps to read and understand code much more easily. Following sections define the style by source language. Please ask on [#valama](http://webchat.freenode.net/?channels=#valama) if unsure.

### General ###
#### Length of source lines ####
The soft-limit is 79 characters, the hard limit is 119 characters (without newline).

### Vala ###
#### Indentation ####
One indentation level is 4 spaces (no tabs). Opening braces appear on same line as proceeding code.

```vala
using GLib;

public static int main() {
    if (1 == 2) {
        if (2 == 3) {
            print ("Should never happen!\n");
            return 40;
        } else {
            print ("Should never happen too!\n");
            return 41;
        }
    } else {
        print ("Should always happen!\n");
        return 42;
    }
}
```

#### using directives and type interference ####
Make use of using directives and `var` keyword, also name default `GLib` directive.

```vala
using GLib;
using Gtk;

public void show_about_dialog() {
    var dlg = new AboutDialog();
    dlg.authors = {"Me"};
    dlg.run();
}
```

#### Braces and whitespaces ####
There is no whitespace before empty braces, but a single one before non-empty braces. There is a single whitespace before `:` of parent class or interfaces.

```vala
using GLib;
using Gtk;

public MyApp : Object {
    public static void main (string[] args) {
        Gtk.init (ref args);

        var window = new Window();
        window.destroy.connect (Gtk.main_quit);

        var btn = new Button.with_label (args[0]);
        window.add (btn);

        int i = 0;
        btn.forall_internal (true, () => {
            print ("child no. %d\n", ++i);
        });

        window.show_all();

        Gtk.main();
    }
}
```

#### Optional braces ####
Omit optional braces.

```vala
using GLib;

public static main() {
    if (1 == 2)
        print ("1 == 2 (!)\n");
    else
        foreach (var word in new string[] {"We", "had", "luck", "!\n"};
            print (word);
}
```

#### Naming conventions ####
Follow [Vala conventions](http://www.vala-project.org/doc/vala-draft/overview.html#conventions).

#### Empty body ####
Empty bodies may be written within a single line.

```vala
public void some_method() {}
```

#### Comments ####
Use block comments for long comments and important notes. Use line comments for short (and unimportant) and temporary comments. Comments should treat the line length soft limit of 79 characters as hard limit. Line comments are at least two whitespaces next to code. Aligning comments is allowed.

It's recommend to use [Valadoc comments](http://www.valadoc.org/#!wiki=markup) for code elements.

Use `FIXME` indicator for serious bugs, `TODO` for minor bugs or enhancements, `NOTE` to explain why this implementation was chosen and `TRANSLATORS` for translators notes (place translators notes directly above string to translate). It's recommend to name bug number of related bug (no need to differentiate between Valama Github issues and GNOME issues because there are << 10000 issues in Github bugtracker).

```vala
using GLib;

/**
 * Useless method for demonstration purposes.
 *
 * This is btw. a [[http://www.valadoc.org/#!wiki=markup|Valadoc comment]].
 */
public static void main() {
     Intl.textdomain ("mypackage");
     Intl.bindtextdomain ("mypackage", "/usr/share/locale");

     Menu menu = null;  //TODO: Do we need this?

     var i = 0;     // aligned comment
     var j_two = 1  // aligned comment

     //NOTE: Test this condition to make sure the world behaves like normal.
     if (j_two == i)
         //TRANSLATORS: No need to translate this.
         print (_("ASDFAsdF\n"));  // comment (two whitespaces to code)
     else
         //FIXME: Does not work!
         menu.append ("some text");
}
```

#### Wrapping long lines ####
Try to wrap lines longer than 79 characters. Align wrapped lines. Keep operators in proceeding line (and add additional indentation level to separate expression and following code).

```vala
using GLib;

extern bool some_other_chuck_test (string db);

public static void main() {
    var db = Path.build_path (Path.DIR_SEPARATOR_S,
                              Environment.get_user_cache_dir(),
                              "appname",
                              "foobar.db");

    if ((Environment.get_home_dir() == "/home/chucknorris") &&
            some_other_chuck_test (db))  // extra indentation level
        print ("Nice to meet you Chuck!\n");
    else
        print ("Db path: %s\n", db);
}
```

#### Aligning code ####
If some code looks very similar aligning and compacting the code is allowed.

```vala
using GLib;

public static int main() {
    if (1 == 0)     return 1;
    if (42 == 0)    return 1;
    if (222 == 123) return 1;
    return 0;
}
```

#### Access keywords ####
Always name access keywords (don't omit `private` keyword).

```vala
using GLib;

public class FooBar {
    private int internal_number = 0;
    public int public_number = 0;
}
```

### CMake ###
TBA

### XML (.xml, .info) ###
TBA