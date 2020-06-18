* OMZ's "Jonathan" theme has a feature I really like -- a horizontal separator between each command.

* Trying to figure out why my word-separator char stopped working at some point.  This is what allows you to doubleclick on the "foo" in "foo:bar" without having it select the whole thing.  Seems like a bug/problem in the GTK "VTE" widget used by various terminals.  

* Added new Terminator plugin "openAnyFile".  This linkifies all paths in the window so that you can ctrl-click them.  Made a small change to prepend "file://" so that it works properly.