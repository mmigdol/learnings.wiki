sponge - waits for input to end before piping to file.  Useful for on-the-fly conversion of files

JQ Recipes
Output a CSV with selected fields, complete with header:
https://github.com/stedolan/jq/issues/48#issuecomment-12398967
or just use:
https://www.npmjs.com/package/json2csv

From JQ manpage:
```
       jq has a library/module system. Modules are files whose names end in .jq.
       Modules imported by a program are searched for in a default search path (see below). The import and include directives allow the importer to alter this path.
       Paths in the a search path are subject to various substitutions.
       For paths starting with "~/", the user´s home directory is substituted for "~".
       For paths starting with "$ORIGIN/", the path of the jq executable is substituted for "$ORIGIN".
       For paths starting with "./" or paths that are ".", the path of the including file is substituted for ".". For top-level programs given on the command-line, the current directory is used.
       Import directives can optionally specify a search path to which the default is appended.
       The default search path is the search path given to the -L command-line option, else ["~/.jq", "$ORIGIN/../lib/jq", "$ORIGIN/../lib"].
       Null and empty string path elements terminate search path processing.
```

# Bash:  read a CSV file 
[Article](https://www.cyberciti.biz/faq/unix-linux-bash-read-comma-separated-cvsfile/)
Note this doesn't handle "true" CSV (e.g. with quoted fields or commas within felds)