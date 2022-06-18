# justprep ...

... is a ore-processor to the `just` command/task runner.  It provides the ability to include other `just` file content into your main `just` file using a set of keywords that you define.  It also adds a short-hand way of specifying modules that are accessible from your main `just` file.

## Configuration

`justprep` is configured using [[System Environment Variables]]

- [[JUSTPREP_KEYWORDS]] specifies the inclusionary keywords that you want to use.
- [[JUSTPREP_MODULE_KEYWORD]] also allows you to specify the keyword that defines a module
- [[JUSTPREP_FILENAME_IN]] defines the basename of files to look for that contain `justprep` keywords.
- [[JUSTPREP_FILENAME_OUT]] defines the basename of the file that `justprep` creates from its input files.  Typically this value is "justfile" which is the default of the `just` program.

## Useful Shell Alias

I use the `bash` shell where I have `jj` defined as a command executes `justprep` and then `just` like this:

<pre>
alias jj='/usr/local/bin/justprep && just --no-dotenv'
</pre>

I use the program `direnv` which defines environment variables via a `.envrc` file whenever I `cd` into a directory.  That is why I use the "--no-dotenv" option for the `just` program.

... and yes.  I use the Crystal implementation of `justprep` rather than the Ruby gem implementation even though they are both the same.  See [[Ruby And Crystal]] for details on why there are two implementations.