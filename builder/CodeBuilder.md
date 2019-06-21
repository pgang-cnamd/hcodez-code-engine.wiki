CodeBuilder is a utility class the aids in the process of creating a Code: instead of having to write a lot of setters after instantiating a Code object, you have to chain a number of methods and that's it.

# Methods

- _createBuilder()_ create a new CodeBuilder instance(used for method chaining)
- _build()_ return the Code that's being built
- _withIdentifier()_ assign an identifier to the Code that's being built
- _withOwner()_ assign an owner to the Code that's being built
- _withPasscode()_ assign a passcode to the Code that's being built
- _withIdentifier()_ assign an identifier to the Code that's being built
- _withName()_ assign a name to the Code that's being built
- _withUrl()_ assign an URL to the Code that's being built
- _withPublicStatus()_ change the public status flag for the Code that's being built
- _withCreateTime()_ assign a create timestamp to the Code that's being built
- _withUpdateTime()_ assign an update timestamp to the Code that's being built

# Examples

## Build a new Code

```java
Code Code = CodeBuilder.createBuilder().withIdentifier("aB12")
                .withOwner("examplename")
                .withPasscode("ExaMple_PaSscode121")
                .withName("An example code")
                .withPublicStatus(true)
                .withUrl(new URL("https://example.com"))
                .withCreateTime(new Instant(1560354133))
                .withUpdateTime(new Instant(1560357733))
                .build(); // returns a Code with the given field values
```
