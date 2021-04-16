Known limitations
=================

- This page deals with the 1.x version of Advene. Work is underway (as of 2021) to update the Advene installer for MacOS X, but it is not yet available.

-   When using a language other than english, some menu items are not
    translated
    ([details](http://bugzilla.gnome.org/show_bug.cgi?id=496721)).

fontconfig error
================

If you get the following error message:

    Fontconfig error: Cannot load default config file
    No fonts found; this probably means that the fontconfig
    library is not correctly configured. You may need to
    edit the fonts.conf configuration file. More information
    about fontconfig can be found in the fontconfig(3) manual
    page and on http://fontconfig.org

then you need to generate a cache for the fonts installed on your
system, with the following command (it may take a while to execute,
depending on the number of fonts installed):

    sudo fc-cache -fv
