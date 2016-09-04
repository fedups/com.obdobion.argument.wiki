"Argument" is a full featured command line argument processor for Java.  Essentially, it allows your program to get run-time direction from the user as they execute it on the command line.  Everything that Argument can do for your application is done through Java Annotations on variables.

It is as simple as the following to display a message on the console.

    public class MyTest {
      @Arg
      String message;
     
      public static void main (String... args) {
         CmdLine.load(this, args);
         System.out.println(message);
      }
    }


Then the user would enter this on the command line.

`> java MyTest --message "Hello World"`