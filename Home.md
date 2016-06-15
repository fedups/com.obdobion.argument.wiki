"argument" is a full featured command line argument processor for Java.  Essentially, it allows your program to get run-time direction from the user as they execute it on the command line.  Example: `yourProgram --tail`.  This assumes that you have
written a program called "yourProgram" and that it will need to do something special if the users also enters the `--tail` argument.  "argument" is a library that makes handling this type
of command line interaction very easy to implement.

This is a very easy tutorial to set up the previous example.  There are many other [[Argument Examples]] in this wiki.

In the "main" method in your program (line#1), or somewhere similar, you would need to create an instance of the CmdLine class (line#2), tell it to compile the command line arguments you want to
allow (line#3), and then ask it to parse the command line that your program received (line#4).

		
    public static void main (final String[] args) {
        ICmdLine cmdline = new CmdLine();
        cmdline.compile("-t boolean -k tail");
        cmdline.parse(CommandLineParser.getInstance('-', args));
        System.out.println("tail = " + cmdline.arg("--tail").getValue());
    }

The `cmdline.parse` method wants a parser to be provided (CommandLineParser) in this example.  There are other parsers that allow parameters to be entered via a property file or an XML file for instance.  In this case we just want the command line as input.

Line#3 defines what you want the parser to recognize and line#4 tells that parser to use it against the command line so your program can find out what the user entered.

You will notice that line#3 has you specifying the parser using `-t` and `-k`.  `-t` is the type of command line argument and `-k` is the name for it that the user of your program will
specify.  And further it is also the name with which you request the parser to give you its value after parsing (see line#4), `cmdline.arg("--tail")`.

What else can be done?

The many different [[Argument Types]].

How to specify [[Single character argument names]], [[Full word or phrase argument names]], [[CamelCaps for argument names]], and even [[Metaphone for argument names]].

[[Define your parser with argument notation]] or [[Define your parser with code]].

Allow your user to enter [[Arguments to your program from the command-line]], [[Arguments to your program from an XML file]] or [[Arguments to your program from a properties file]].

After parsing the user's input your program can [[Access argument values using getValue()]] or [[Access argument values using variables]].

[[Define embedded parsers]] to provide a rich set of arguments for your program.

Put [[Comments in command-line arguments]] for [[Included files of arguments]].

Allow the user to [[Enter multiple values for an argument]], [[Require an argument]] to be entered by the user, require the user to use [[Case-sensitive values for arguments]], provide a [[Default Value for arguments]], require the user's
[[Input to be from a range]] of possible values, use a [[REGEX to validate argument values]], require the user to [[Choose a value from a list]],  or to [[Choose a value from an Enum list]].

Some arguments can be [[Unnamed Arguments for ease of input]].  The user can also [[Reset the argument to Default]] for cases where [[Included files of arguments]] have arguments set that are not wanted this time.

Your program's arguments are self-documented via the [[Help results]].

Argument can [[Generate Java Code]] for you so that you can take full advantage of the advanced features (especially variable processing) with little effort.