* [Embedded Parsers](#embedded)
* [Using Factories]
* [Multiple Args for the same Variable]
* [Argument input from other sources](#sources)
    * [Command Line](#commandline)
    * [XML](#xml)
    * [Properties File](#propertiesfile)
    * [Special handling](#handling)
        * [Comments](#comments)
        * [Include Files](#includes)
        * [Reset to default](#reset)


<h2 name="embedded">Embedded Parsers</h2>

Although embedded parsers sounds complex and is in fact in the advanced section of the documentation it is a pretty simple thing in practice.  It is when you are annotating a variable that is a type of class that also has annotated variables.  Here is a very straightforward example.

    public static class Name {
        @Arg
        private String firstName;
        @Arg
        private char middleInitial;
    }

    public static class Address {
        @Arg
        private String city;
    }

    public static class Person {
        @Arg
        private Name name;

        @Arg
        private Address address;
    }

The code to load the command line into this structure is the same as it was to load into a single level structure:

    Person person = new Person();
    CmdLine.load(args, person);

Notice how the Person class annotates two other classes and each of those has annotations in them.  Argument deals with this by requiring the user to enter parentheses around the embedded classes.

    > ... --name (--firstName Chris --middleInitial J) --address (--city Lisle)

Another example is in specifying keys to a sort.  I won't provide all of the details (see funnelsort for a complete working example) but you can see that an array is also possible.

    public static class Key {
        @Arg(positional=true)
        private String fieldName;
     
        @Arg(positional=true, inList={"ASC","DESC"}, defaultValues="ASC")
        private String direction;
    }

    @Arg
    private Key[] key;

And the user would enter it like this for 3 keys.

    >... --key(field1, ASC)(field2, DESC)(anotherField)

Commas are optional, btw.  Every set of parentheses create an additional element in the array.  Argument is nothing if not flexible.  The user could also get the exact same results with this command by being more explicit.

    >... --key(field1, ASC) --key(field2, DESC) --key(anotherField)

<h2 name="sources">Argument input from many sources</h2>

<h3 name="commandline">Command Line</h3>
<h3 name="xml">XML</h3>
<h3 name="propertiesfile">Properties File</h3>
<h3 name="handling">Special handling</h3>

<h4 name="comments">Comments</h4>
<h4 name="includes">Include Files</h4>
<h4 name="reset">Reset to default</h4>
