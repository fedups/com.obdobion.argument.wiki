
<h2>Feature List</h2>
* [Define your parser annotations](#annotations)
* [Argument Names](#argnames)
    * [Single character argument names](#charname)
    * [Full word argument names](#wordname)
    * [CamelCaps](#camelcaps)
    * [Metaphone](#metaphone)
    * [Unnamed](#positional)
* [Multiple value arguments](#multi)
* [Verification of User Input](#verification)
    * [Required](#required)
    * [Case-sensitive option](#case)
    * [Default values](#defaults)
* [Constraints](#constraints)
    * [Ranges](#ranges)
    * [In List](#inlist)
    * [Regular Expressions](#regex)
    * [In Enum List](#enum)
* [Self-documenting Help](#help)
* [Embedded Parsers](#embedded)
* [Argument input from other sources](#sources)
    * [Command Line](#commandline)
    * [XML](#xml)
    * [Properties File](#propertiesfile)
    * [Special handling](#handling)
        * [Comments](#comments)
        * [Include Files](#includes)
        * [Reset to default](#reset)

<h2 id="annotations">Define your parser with annotations</h2>

There are only two things you need to do in order to have Argument handle your command line.

1. Annotate the variables in your program
2. Tell Argument to load the command line into those variables

Annotations are common for adding functionality to Java programs.  Argument adds one more annotation to the mix: `@Arg`.  This is a annotation for variable definitions.  It provides the necessary instructions to allow the variable to be set by your user from the command line.  It is entirely possible that `@Arg` with no supporting parameters is all that you need to specify.  

    @Arg
    private String message;

But there is a rich set of parameters that can greatly enhance the command-line experience.  Here are a few as a sample:

    @Arg(
      shortName='p', 
      longName="linesPerPage",
      range={"45", "65"},
      required=true,
      allowCamelCaps=true,
      allowMetaphone=true)
    private int linesPerPageInt;

Argument needs both things I mentioned, the Arg annotations, and the instruction to load them.  Loading them is simple.

    CmdLine.load(args, this);

`args` is the String array provided to your `main` method and `this` is the class that owns the annotated variables.  The flexibility of this is huge.  The `args` can be any String array, not just the one from the command-line.  And `this` can be an instance of any class that has `@Arg` annotations in it.  I like to use a class I write called 'Context' for each of my apps.  I annotate variables within the Context and then pass Context around within the application.  It might look something like this...

    public class Context {
        @Arg
        private File inputFile;
    }

    ... main(String[] args) { ...

        Context context = new Context();
        CmdLine.load(args, context);
    ...

Of course this is just my preference.  There are many ways of using "Argument".    

<h2 id="argnames">Argument Names</h2>

Every argument needs a name - well almost.  There is the possibility that the argument is "unnamed" or positional.  But otherwise it needs a name.  You can take the default for the name or override it to be just about whatever  you want.  The default is the name of the variable.

It is this name (or lack thereof) that the user of your command-line will need to know in order to specify a value for the argument in the form of "`--<name> <value>`".

There can be many different names that an argument can have at the same time.  The user at the command-line can use any of these alternatives and the result will be the same.  Lets use this simple annotation for an example.

    @Arg(shortName='c', allowCamelCaps=true)
    private boolean confirmExecution;

1. A single character (`-c`). 
1. A full word (`--confirmExecution`) 
1. A partial, but unique, part of the full word (`--c`, `--co`, `--con`, `--conf`, `--confi`, `--confir`) 
1. Camel-caps of the full word (`--CE`) 

Notice that the single character name is prefixed with a single `-` while all other variations of the name are prefixed with a double dash (`--`).

<h3 id="charname">Single character argument names</h3>

A single character argument name is what most power users will be looking for.  Use the "shortName" annotation parameter to specify the character for an argument.  All single character names are specified on the command line with a single dash (`-`).  A single character name is optional.

Case is important for single character names: `-c` is different than `-C`.

<h3 id="wordname">Full word argument names</h3>

A full word argument name is a much more descriptive way to reference the argument.  The command line becomes very description of what the arguments are doing when the user uses the full name.  All full name arguments are prefixed with a double dash (`--`).  A full word name is optional.

Any portion of the beginning of the full name can be used on the command line as long as it uniquely identifies a specific argument.  If you have two arguments named `--confirmExecution` and `--confirmReport` then `--confirm` would produce an error response whereas `--confirmE` would work as expected.

Case is not important for full word names.  `--confirmexec` and `--CONFIRMEXEC` mean the same thing.

<h3 id="camelcaps">CamelCaps</h3>

CamelCaps is a standard within the Java community.  Most IDEs will let you use camelcaps to lookup classes and method names.  Argument also allows the option of letting the user specify the camelcap version of the full word name.  A camelcap specification is always prefixed like a full word, with two dashes (`--`).

A camelcap version of a word is to take the first letter and every following capital letter.  So `--CE` is the same as `--confirmExecution`.  Care must be taken when allowing camelcaps for an argument in that no two arguments can have the same camelcaps.

<h3 id="metaphone">Metaphone</h3>

Allowing minor mispellings in full name arguments is handled with the metaphone algorithm.  This is optional.  If you specify it there is a restriction that no two arguments can evaluate to the same metaphone encoding.

<h3 id="positional">Unnamed</h3>

A good example of needing a position (unnamed) argument is when your program does some processing on a file.  Most often you would like your user to just type the file name and not have to provide something like `yourProgram --inputFile <filename>`.  The preferred approach would be to use a positional argument instead `yourProgram <filename>`.

    @Arg(positional=true)
    private File inputFile;

You can have more than one positional argument in your program; they are processed in the order they are defined.  The parser of Argument essentially processes all named arguments and what is left is either positional or an error.  Each positional argument takes what it needs from what is left.

<h2 id="multi">Multiple value arguments</h2>

Nearly every program I write has a list or array in it.  And sometimes one of them needs to be a command line argument as well.  Argument deals with this seemlessly.  As you would expect, it requires the `@Arg` annotation.

    @Arg
    private File[] inputFiles;

Argument will then take all file names after the `--inputFiles` argument and populate the array.  As mentioned before it is likely that you would want to add the `positional=true` on this argument so that the user does not have to type `--inputFiles`

It is also likely that you may want to limit the number if files that your program will accept.

    @Arg(multiMin=1, multiMax=3)
    private List<File> inputFiles;

You will notice that 1, 2, or 3 files can be entered.  But also noticed that I changed it from an array to a List.  Argument will deal with either just fine.

Only booleans can not be treated as multiple, any other type is ok.

<h2 id="verification">Verification of User Input</h2>

Is the user's input required, or not?  Does it matter whether or not they enter upper-case or lower-case?  These are some of the more generic questions that need to be dealt with.  There are more detailed "constraints" that prohibit certain input or limit it covered in a later section.

<h3 id="required">Required</h3>

If you need to make sure that the user specifies a specific argument then use the required parameter to the `@Arg` annotation.

    @Arg(required=true)
    private boolean confirm;

Coding the annotation like this would require that the user enter `--confirm` on the command line.  This could be useful to ensure that something potentially destructive does not inadvertently happen.

<h3 id="case">Case-sensitive option</h3>

Case can sometimes matter, like in Linux file names, or in a message to be sent to people.  In a lot of cases it does not matter.

    @Arg(caseSensitive=true)
    private File inputFile;

If the variable is not case-sensitive then all input will be converted to lowercase.

<h3 id="defaults">Default values</h3>

So you have this variable in your program that normally has an expected value but you want to allow the user the option of changing that value.  The normal value would be the default.

    @Arg(defaultValues="80")
    private int columnWidth;

If the user does not enter `--columnWidth` on the command line then the `int` will have a value of 80.

The parameter `defaultValues` is plural because it can also be used to provide values for an array or a List.  Although this is less likely to be needed, here is an example.

    @Arg(defaultValues={"4", "16", "24", "50"})
    private int[] tabLocations;

If the user enters anything for `--tabLocations` then the entire defaultValues is ignored.  Their command line may look like this for instance.

    > ... --tabLocations 5 25

And this would give you a 2 entry array with 5 and 25 in it.
    

<h2 id="constraints">Constraints</h2>

It is sometimes advantageous to control what the user can load into your program's variables.  Constraints can be placed on the input using some parameters to the `@Arg` annotation.  There is a constraint regarding the use of constraints; only one constraint per argument is allowed.

<h3 id="ranges">Ranges</h3>

A range can be applied to most types of variables.  But usually this is a numeric constraint.  Maybe you need to limit the input to be a reasonable birth year.

    @Arg(range={"1920","2016"})
    private int birthYear;

This is inclusive so someone born in 1920 or 2016 or anywhere in between will be valid.

If positive values is all you want then use this.

    @Arg(range="1")
    private int lineNumber;

<h3 id="inlist">In List</h3>

An argument can be limited to the items in a list.

    @Arg(inList={"high","medium","low"})
    private String difficulty;

Case would not matter in this example but only these three words could be entered on the command line.  Actually, since partial words are acceptable, "h", "m", and "l" would be the minimally acceptable values.

    > ... --difficulty medium

and

    > ... --difficulty m

would have the same meaning.

<h3 id="regex">Regular Expressions</h3>

You can control the data using regular expressions.  As an example, you can force the user to conform to the pattern of a social security number.

    @Arg(matches="[0-9]{3}-[0-9]{2}-[0-9]{4}"
         allowCamelCaps=true)
    private String socialSecurityNumber;

I am also sneaking camelcaps into this example so that the commandline is easier.

    > ... --SSN "123-45-6789"

Any other format of a social security number would fail.

<h3 id="enum">In Enum List</h3>

"inEnum" is a special case that is not usually required.  Normally a command line would be limited to the values of the enum that was being loaded.

    @Arg
    private MemoryType type;

Since MemoryType is an Enum the possible values allowed on the command line would be those associated with the MemoryType Enum; `HEAP` and `NON_HEAP`.  Anything else would be an error.

But there is the possibility that you want to define a String and limit the possible entries to be what was defined in an Enum.  Then `inEnum` is an option for you.

    @Arg(inEnum="java.lang.management.MemoryType")
    private String type;

`inList={"HEAP","NON_HEAP"}` would also be an option but not as dynamic.  For that matter a pattern would work as well, but it gets a little obscure doing this: `matches="HEAP|NON_HEAP"`.

<h2 id="help">Self-documenting Help</h2>

If Argument is used to process the command line then `--help` is always available for the user.  So is `-?` to obtain a briefer version of help.  This help is crafted by Argument based on the annotations that you provide.

`--help` provides a man-page like representation of the command line arguments.  This is an example of the "calc" command in the "howto" sample program.  First, an excerpt from the Java code that annotates the variables.

    @Arg(positional = true,
            caseSensitive = true,
            help = "An algebraic equation that will be solved.  Quotes around the entire equation are usually necessary since special math characters are also special to command line arguments in general.")
    private Equ                          equation;

    @Arg(longName = "rpn",
            shortName = 'r',
            help = "Shows the \"reverse polish notation\" for the previously evaluated equation.")
    private boolean                      showRPN;

    @Arg(shortName = 'd',
            allowCamelCaps = true,
            defaultValues = "3",
            help = "The number of decimal places to show for floating point results.")
    private int                          decimalPlaces;

    @Arg(help = "All stored memory (variables) will be cleared.")
    private boolean                      clear;

    @Arg(allowCamelCaps = true,
            help = "Show Memory")
    private boolean                      showMemory;

This is the help message that the user gets by typing in the request: `calc --help`.

    calc. You can use this command to try out anything you can do with the
    Algebrain package.  This is a demonstration of the 'Calendar' package.  Use
    this link to read about it.
    https://github.com/fedups/com.obdobion.algebrain/wiki

    [<equ>]                      An algebraic equation that will be solved.  Quotes
                                 around the entire equation are usually necessary
                                 since special math characters are also special to
                                 command line arguments in general. Upper vs lower
                                 case matters.

    [-r --rpn]                   Shows the "reverse polish notation" for the
                                 previously evaluated equation.

    [-d --decimalPlaces --DP <integer>]  The number of decimal places to show for
                                 floating point results. If unspecified, the
                                 default will be 3.

    [--clear]                    All stored memory (variables) will be cleared.

    [--showMemory --SM]          Show Memory

And this is what is shown to the user if they enter `calc -?`

    [<equ>]                      An algebraic equation that will be solve
    [-r --rpn]                   Shows the "reverse polish notation" for
    [-d --decimalPlaces --DP <integer>]  The number of decimal places to show for
    [--clear]                    All stored memory (variables) will be cl
    [--showMemory --SM]          Show Memory


<h2 id="embedded">Embedded Parsers</h2>

<h2 id="sources">Argument input from many sources</h2>

<h3 id="commandline">Command Line</h3>
<h3 id="xml">XML</h3>
<h3 id="propertiesfile">Properties File</h3>
<h3 id="handling">Special handling</h3>

<h4 id="comments">Comments</h4>
<h4 id="includes">Include Files</h4>
<h4 id="reset">Reset to default</h4>
