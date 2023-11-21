# Add EAP to your Build File
Getting started with Espresso Argument Parser is easy with modern build tools. Currently, EAP is not on Maven Repository or others. The only way to include the dependency in your project is by downloading the .jar from releases and adding it to your build file.

## Gradle
1. Create a new directory, call it `libs`
2. Place the `eap.jar` file in libs
3. Under `dependencies`, add `implementation(files("libs/eap.jar"))` (or the Groovy DSL equivalent)
4. Reload the Gradle project


# Setting up an `EspressoArgumentParser`
In your program's entrypoint method, define a new `EspressoArgumentParser`:
```java
EspressoArgumentParser espressoArgumentParser = new EspressoArgumentParser("Application Name", "Application Description");
```
**Note**: `EspressoArgumentParser` is a singleton, and the data & state will be shared across all instances. If you attempt to instantiate another `EspressoArgumentParser`, a `RuntimeException` will be thrown. To retrieve the singleton instance, call
`EspressoArgumentParser.getInstance();`.

# Define a `CommandContainer`
Command Containers are similar to directories in your filesystem. They can be named after resources in your application, like images in Docker. 
```java
CommandContainer commandContainer = new CommandContainer("hello", "My first command container!");
```

# Define a `Command`
Commands actually handle your business logic, and they are the lowest structures in the tree. In 
```java
Command command = new Command("world", "This is my first command!") {
    @Override
    public void execute(List<CommandModifier commandModifiers) {
        System.out.println("Hello world");
    }
}
// add the command to the aforementioned command container
commandContainer.addCommand(command);
```

# Call the Parser
Calling the parser will automatically determine what the user input and call the proper command `execute()` method, or throw an appropriate exception depending on what went wrong.
```java
espressoArgumentParser.parse(args) // <- args is a String[] from your main method
```
