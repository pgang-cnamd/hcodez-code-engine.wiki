CodeType is an enum that contains different types of codes, along with their regular expression representations.

# Enum values

- **PRIVATE** a private Code that only has an identifier
- **PUBLIC_NO_PASSCODE** a public Code that includes the identifier and the owner username
- **PUBLIC_WITH_PASSCODE** a public Code that includes the identifier, the owner username along with the passcode that protects this Code

# Methods

- _getRegex()_ get the regular expression representation of this CodeType(in String form)
- _getPattern()_ get the compiled Pattern for this CodeType(it can be used for matching patterns in an input String)
