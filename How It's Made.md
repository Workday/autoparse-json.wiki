This document explains the structure of the Autoparse JSON library for anyone wishing to contribute to it. It is important first to understand what the library is trying to accomplish, so as a prerequisite, please read the overview.

Autoparse accomplishes its goal by generating in code the parsers for each custom object annotated with `@JsonObject` in the user's project (unless a user-defined parser is provided). Thus all the custom logic is generated at compile time. All generic parsing logic, and indeed the more complicated logic of parsing JSON, is handled by JsonParserUtils.

## The Structure of the Project

Each of the major components of the library are split into separate packages. The annotations are in the `annotations` package (oddly enough), the code that generates the parsers is in `codegen`, the code that does the actual parsing, including the public interfaces, are in `parser`, and the settings and context are in `context`.

## Code Generation

The most difficult part of the project to follow is undoubtedly the part in `codegen`. This is not the kind of java that most java developers are familiar with. It works with the `javax.lang.model` packages (meta java if you will) and the Javawriter library to actually generate code.

Everything starts with the AutoparseJsonProcessor. This class extends AbstractProcessor from the `javax.annotation.processing` package and is declared in `META-INF.services` as an annotation processor. As such, the java compiler will run this class when compiling a project in which Autoparse JSON is included.

The AutoparseJsonProcessor scans though all of the classes annotated with `@JsonObject` and collects them into various lists and maps depending on whether they need a parser generated for them or if they are associated with a discrimination value. AutoparseJsonProcessor then delegates to JsonObjectParserMapGenerator to generate a map from discrimination value to parser instance, and to JsonObjectParserGenerator to generate a parser for each class that needs one.

JsonObjectParserGenerator generates implementations to JsonObjectParser by dividing the work of `.parseJsonObject(JSONObject, JsonReader)` into two methods: `.parserFromJSONObject(T, JSONObject)` and `.parserFromReader(T, JsonReader)`. The main method is always implemented as follows.

```java
@Override
public T parseJsonObject(JSONObject jsonObject, JsonReader jsonReader) {
    T object = new T();
    if (jsonObject != null) {
        parseFromJsonObject(object, jsonObject);
    }
    if (reader != null) {
        parseFromReader(object, reader);
    }
    return object;
}
```

The two private method are very similar. The method `.parseFromJsonObject()` is a list of if statements like the following

```java
if (jsonObject.has("name")) {
    out.field = jsonObject.getString("name");
}
```

It gets a little more complicated if the field or setter takes an object or collection.
The method `.parseFromReader()` generates a switch statement inside of a while loop instead

```java
while (reader.hasNext()) {
    String name = reader.nextName();
    switch (name) {
        case "name":
            out.string = JsonParserUtils.nextString();
            break;

        default:
            reader.skipValue();
    }
}
```

The contents of each if statement in `.parseFromJsonObject()` and each case in `.parserFromReader()` are written by ValueAssigners. The decisions for what kind of ValueAssigner is needed and and how to customize it are handled by ValueAssignerFactory.

## Parsing and the Context

Most of the actual and difficult part of parsing the JSON (such as collections, objects, and nulls) is handled by JsonParserUtils. JsonParserUtils is a static utility, and to allow the possibility of multiple JsonStreamParsers to be used without colliding with each other (with different discrimination names), we created a Context and a ContextHolder. The Context simply holds the Settings and the JsonObjectParserMap for convenience. The ContextHolder is a static utility class that holds a ThreadLocal variable for the Context. StandardJsonStreamParser sets its Context in the ContextHolder as the first thing it does in `.parserJsonStream()` and clears the Context as the last thing it does in the same method. Thus, JsonParserUtils may ask ContextHolder for the Context and it will receive the Context for the current thread, i.e. the one for the current JsonStreamParser.

Most of the time, generated parsers will pass JsonParserUtils the correct parser to use when calling `.parseNextObject()`, since the type of the field and thus the parser to use are known at that time. When this is the case JsonParserUtils' job is very simple: begin the object, call the parser's method, end the object, and return the result, handling null in the JSON gracefully. When this is not the case, JsonParserUtils must find the correct parser based on the discrimination value, if there is one.

JsonParserUtils will attempt to use the correct parser as soon as possible. It will check the first name in the object to see if it is the discrimination name. If it is, it grabs the correct parser and uses it. If not, JsonParserUtils creates a JSONObject and starts storing values into it until it finds the discrimination value. This is known as delayed parsing. When the correct parser is eventually found, that parser will convert the JSONObject into the correct type and finish out the parsing. If the discrimination name is never encountered, then JsonParserUtils just returns the JSONObject.

## Concluding Remarks

Hopefully this elucidates some of the more complex parts of the project for you and the rest you can figure out by reading the code and the documentation provided there.
