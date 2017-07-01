Since SBL allows for include files, it also supports a list of directories to
search for the given include file. The include path is formatted like any other
\*NIX path, with each directory split by colon (`:`) characters. SBL will look
in the `SBL_PATH` environment variable for this path.

This is the order in which directories are searched for files:

* Directory of the current file's path
    * E.g., `sbl src/foo.sbl` will search in the `src/` directory first for any
      matching filepaths.
* The rest of the include path
