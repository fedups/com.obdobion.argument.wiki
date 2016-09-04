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
