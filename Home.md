Welcome to the Autoparse JSON wiki! Here you'll find some interesting information like how to use Autoparse JSON, its motivation, and maybe even some notes on how it's implemented.

## What does Autoparse JSON do?


## How do I use Autoparse JSON?


## How does Autoparse JSON do what it does?

Autoparse JSON uses code generation rather than reflection to figure out what objects to create when parsing a JSON document. For every class marked with `@JsonObject`, Autoparse JSON generates a `JsonObjectParser` class. A static map is created that maps each parseable class to the singleton instance of its parser. All of this is done during compile time.

During runtime when your application is using Autoparse JSON to parse a JSON document, when the parser sees that it needs create a new object of type `T` from a JSON Object in the document, it goes to the map, finds the instance of the parser for type `T`, and asks the parser to create a new instance of `T` using the provide JSON Object.

If you use a _discrimination name_, a similar map is created which maps discrimination names to parsers, and it is used in a very similar way.
