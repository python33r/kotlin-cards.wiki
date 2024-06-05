### Abstractness

Does `CardCollection` really need to be abstract?

If it isn't, then users will be able to use `CardCollection<Card>` without necessarily needing to create a subclass.

OTOH, creating a subclass allows a more meaningful class name to be used, improving code readability.

### Separating Out General-Purpose Classes

`Card` and `CardCollection` are general-purpose classes and could be moved into a separate library, managed as a Gradle subproject, on which the Baccarat-specific classes are dependent.