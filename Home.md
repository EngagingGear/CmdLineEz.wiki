# Introduction 
There are a few packages to help manage command line arguments available, however, in my experience they are complicated and hard to use. Command line argument parsing should be something that is simple and quick to do, not involving lots of complication and so this package is designed to do exactly that.

## How to Use
First of all you must install the package:

`Install-Package CmdLineEz`

This will add the nuget package and its necessary dependencies. Now the package is very easy to use. In your main function do something like this:

```
using System;
using System.IO;
using CmdLineEzNs; // This is he namespace to use

namespace HelloWorld
{
    public static class Program
    {
        public static void Main(string[] args)
        {
            try
            {
                var cmdLine = new CmdLineEz()
                    .Flag("capitalize")
                    .Param("filename")
                    .Required("filename")
                    .AllowTrailing();
                cmdLine.Process(args);
                using (var fileStream = new FileStream(cmdLine.ParamVal("filename"), FileMode.OpenOrCreate))
                {
                    using (var streamWriter = new StreamWriter(fileStream))
                    {
                        foreach (var item in cmdLine.TrailingVal())
                            if (cmdLine.FlagVal("capitalize")??false)
                                streamWriter.WriteLine(item.ToUpper());
                            else
                                streamWriter.WriteLine(item);
                    }
                }
            }
            catch (ArgumentException e)
            {
                Console.WriteLine("Invalid command argument: " + e.Message);
            }
        }
    }
}
```

This program takes several command line arguments. For example:

```
program.exe /filename test.txt test1 test2 test3
```

Here the program will create a file called test.txt, and write the words test1, test2 and test3 on a line in the file.

You can also add a flag:

```
program.exe /capitalize /filename test.txt test1 test2 test3
```

In this case the words test1, test2 and test3 will be capitalized before being written.

Notice that if you do:

```
program.exe /capitalize test1 test2 test3
```

The program will throw an exception since `filename` is marked as a required argument.


## Examining the Program in More Detail
Let's walk through this code.

### Constructor and Configuration
The first part is to create a parser for the command line arguments:

```
                var cmdLine = new CmdLineEz()
                    .Flag("capitalize")
                    .Param("filename")
                    .Required("filename")
                    .AllowTrailing();
```

This is a simple constructor, however, we using fluid function calls (each returns a reference to this) to specify the different allowable arguments.

CmdLineEz recognizes four types of arguments:

* Flag arguments -- these are arguments that set a flag to true, in this example, `capitalize`
* Param arguments -- these are arguments that have on single parameter following, in this example `filename`
* ParamList arguments -- these are arguments that have more than one parameter following (no example given here, we will get into this later)
* Trailing arguments -- this is the rest of the arguments after all the others have been processed. So in the command lines above this is test1, test2 and test3.

In the code we specify each argument with the `Flag`, `Param` and `ParamList` functions. If we want to allow trailing arguments we can also add `AllowTrailing`.

Arguments are, by default, optional. However, if they are required simply add a `Required` call with the argument name, as above for `filename`. Although not shown here you can also specified .RequiredFirst(....). This requires that that argument be there, and that it is the first argument. This is useful when it comes to action parameters (see later) where you might want, for example, to guarantee a config file is the first parameter.

Note that although we are using fluid chained arguments, this is not necessary. The following code is of identical effect as the above:

```
                var cmdLine = new CmdLineEz();
                cmdLine.Flag("capitalize");
                cmdLine.Param("filename");
                cmdLine.Required("filename");
                cmdLine.AllowTrailing();
```


### Parsing the Arguments
The next line is:

```
                cmdLine.Process(args);
```

Here we pass in the `string[]` of arguments. The expectation is that you would pass in the args parameter of main, but of course you can pass something else too.

This function processes the command line arguments into internal dictionaries in the cmdLine object. We can access these values other ways too though. See [Action Parameters](#ActionParameters) below.

### Accessing the Values
Once the command line is parsed we can access the values passed in. Each type of argument has its own access function. Each takes the name of the parameter to access.

* FlagVal -- gets a flag parameter. Note it returns `bool?` null if the parameter is not set
* ParamVal -- gets a param parameter's value. Returns a string
* ParamListVal -- gets a paramList parameter's value. Returns `list<string>`
* TrailingVal -- (takes no parameter, since there is only one trailing list), returns a list of trailing parameters: `List<string>`

### Exceptions
The code will throw an exception if there is an error. The message of the error gives a user displayable string to explain the error. Errors are of the following categories:

* Using an non existent parameter
* Using an ambiguous parameter name
* Missing a required parameter
* Using a parameter wrongly (calling ParamVal on a flag parameter for example)
* Incorrect parameters (for example, a param argument with no parameter)
* Trailing arguments without `AllowTrailing` being called.
* Missing a required argument.

## Advanced Usage Notes
### Partial Matches
Parameters are matched on the shortest string. So, in our example, we can have a command line:

```
program.exe /cap /f test.txt test1 test2 test3
```

Here we used /cap for /capitalize and /f for /filename. However, this is only true in the command line itself (from the main args parameter) you must use the full name in in code references (for example, FlagVal, ParamVal, Required etc.)

### Argument Case
Normally the case of the parameters are ignored, though again you must use the correct case in code references. However, if you would like case to be considered you can add the ConsiderCase() function to the constructor.

```
                var cmdLine = new CmdLineEz()
                    .Flag("capitalize")
                    .Param("filename")
                    .Required("filename")
                    .AllowTrailing()
                    .ConsiderCase;
```

Here this following command line would throw an exception

```
program.exe /Filename test.txt test1 test2 test3
```

### Flag Markers
In the illustrations above we have shown the standard Windows use of / as a flag indicator. However, CmdLineEz will accept '--' and '-' too. So the following are all equivalent.

```
program.exe /capitalize /filename test.txt test1 test2 test3
program.exe --capitalize --filename test.txt test1 test2 test3
program.exe -capitalize -filename test.txt test1 test2 test3
program.exe /capitalize --filename test.txt test1 test2 test3
```

### Param Lists
Param lists are like Param except that you can have several parameters. The parser will keep reading arguments until it finds another flag or gets to the end of the argument list. There is a certain ambiguity between param list arguments and trailing arguments, and param list arguments take preference.

For example, assuming `/users` is defined as a param list argument:

```
program.exe /capitalize /users joe fred mary /filename test.txt test1 test2 test3
```

A call to ParamListVal("users") will return a list containing "joe", "fred" and "mary". Notice how the '/filename' flag stopped the list enumeration.

If you tried:
```
program.exe /capitalize /users joe fred mary test1 test2 test3
```

CmdLineEz would not distinguish between the trailing arguments "test1", "test2" and "test3". It will treat all six as part of the /users ParamList.

### Action Params
For convenience argument values are stored in the cmdLineEz object. However, sometimes you might prefer to load them directly. To do this you should use Action parameters:

```
                var cmdLine = new CmdLineEz()
                    .Flag("capitalize", (n, v) => setFlag(v))
                    .Param("filename", (n, v) => setFilename(v))
                    .Required("filename")
                    .AllowTrailing((v) => setTrailing(v));
```

Here we supply action functions as the second parameter of the parameter definitions, and, instead of storing the values internally, the action functions are called to store the value. The action functions take two paramters, the first is the name of the parameter, and the second is the value.

A great usage of this is if you have a config file that you load and then want to override settings with config. Arguments are processed in the order in which they are found on the command line, so this is a case where RequiredFirst() is useful. For example:

```
                ConfigFile config = null;
                var cmdLine = new CmdLineEz()
                    .Param("configfile", (n, v) => { config = ReadConfigFile(v); })
                    .RequiredFirst("configfile")
                    .Flag("capitalize", (n, v) => { config.Capitalize = v; } )
                    .Param("filename", (n, v) => { config.Filename = v; })
                    .Required("filename")
                    .AllowTrailing((v) => setTrailing(v));
```

Here we require configfile parameter to be first since that loads it into the config variable. Meaning that subsequent action parameters can fill in the details, and override if necessary.

Please note there is also an OptionalFirst function here that defines a parameter as being optional, but it must be first. This can be used in a similar way, but allow you to provide a default config, if the user does not specify one in the parameter line.


### Filename Globbing (*.txt)
It is a common requirement to use filename "globbing", a term meaning using patterns to match several files. For example, if you have a program to read all text files in the current directory you might have:

```
program.exe *.txt
```

Filename globbing is not included in CmdLineEz because Micosoft provides a package to do this. There is an excellent article explaining how to do this [at this link](https://www.goatly.net/post/file-globbing-in-dotnet/)




