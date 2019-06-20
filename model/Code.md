This is a Java Bean for a basic code.

## Fields

- _identifier_ the 4-character code identifier
- _owner_ the owner of the code(user name, extracted by parsing, not by interacting with the database)
- _passcode_ the passcode of this code(extracted by parsing, not by interacting with the database)
- _name_ the name of this code(or description)
- _url_ the base API URL for this code(for future requests or operations)
- _publicStatus_ flag that describes whether the code is public or not(extracted by parsing, not by interacting with the database)
- _createTime_ a timestamp that describes when this code was created
- _updateTime_ a timestamp that describes when this codes was last updated

## Methods

- _toString()_ return the String version of this code, like the one used by parsing
- _toJson()_ return the JSON representation of this Code
- _fromJson_ parse a JSON and return an appropriate Code
- _getCodeType()_ get the CodeType of this Code
