`--type FILE`

The FILE type is used when your program wants a reference to a file specified by the user.

##### Parser argument set up.

`cmdline.compile("--type FILE --key log")`

##### Command line usage

`c:\> yourProgram --log c:\tmp\output.log`

##### Access to parameter

`File logFile = (File)cmdline.arg("--log").getValue());`

##### Comments

The file does not need to exist, no exception will be thrown by "argument".

##### Examples

[[File reference]]

[[Multiple file references]]

[[Positional file reference]]

[[Input and output file references]]