This is a Java Bean for a basic code.

# Fields

- _identifier_ the 4-character code identifier
- _owner_ the owner of the code(user name, extracted by parsing, not by interacting with the database)
- _passcode_ the passcode of this code(extracted by parsing, not by interacting with the database)
- _name_ the name of this code(or description)
- _url_ the base API URL for this code(for future requests or operations)
- _publicStatus_ flag that describes whether the code is public or not(extracted by parsing, not by interacting with the database)
- _createTime_ a timestamp that describes when this code was created
- _updateTime_ a timestamp that describes when this codes was last updated

# Methods

- _toString()_ return the String version of this code, like the one used by parsing
- _toJson()_ return the JSON representation of this Code
- _fromJson_ parse a JSON and return an appropriate Code
- _getCodeType()_ get the CodeType of this Code

# Examples

## Create a new Code, assign field values and get field values

```java
// Create a new Code instance
Code code = new Code();

// Assign field values
code.setIdentifier("aB12");
code.setOwner("examplename");
code.setPasscode("mY-_PasScode1213");
code.setName("An example code for the wiki");
code.setUrl("https://example.com");
code.setPublicStatus(true);
code.setCreateTime(new Instant(1561031256));
code.setUpdateTime(new Instant(1561031256));

// Get field values
code.getIdentifier(); // returns "aB12"
code.getCodeType(); // returns CodeType.PUBLIC_WITH_PASSCODE
```

## Convert a Code to String

```java
Code code = new Code();

code.setIdentifier("aB12");
code.setOwner("examplename");
code.setPasscode("mY-_PasScode1213");

code.toString(); // returns <aB12@examplename!mY-_PasScode1213>
```

## Create a JSON representation for a Code

```java
// Create a new Code instance
Code code = new Code();

// Assign a few field values
code.setIdentifier("aB12");
code.setOwner("examplename");
code.setPasscode("mY-_PasScode1213");

code.toJson(); // returns the JSON from below
```

The generated JSON:

```json
{
  "identifier": "aB12",
  "owner": "examplename",
  "passcode": "mY-_PasScode1213"
}
```

## Get a Code from a JSON String

The JSON used for parsing:

```json
{
  "identifier": "aB12",
  "owner": "examplename",
  "passcode": "mY-_PasScode1213"
}
```

```java
// Use the static fromJson() method to parse a JSON
Code code = Code.fromJson("the JSON from above ^");

// Get some field values
code.getIdentifier(); // returns "aB12"
code.getOwner(); // returns "examplename"
code.getPasscode(); // returns "mY-_PasScode1213"
code.getName(); // returns null
```

## Get the CodeType for a given Code

```java
// Create a new Code instance
Code code = new Code();

// Assign field values to see how the CodeType changes
code.setIdentifier("aB12");
code.getCodeType(); // returns CodeType.PRIVATE;

code.setOwner("examplename");
code.getCodeType(); // returns CodeType.PUBLIC_NO_PASSCODE;

code.setPasscode("mY-_PasScode1213");
code.getCodeType(); // returns CodeType.PUBLIC_WITH_PASSCODE;
```
