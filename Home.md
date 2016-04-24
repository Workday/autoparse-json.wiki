Autoparse JSON is a java library built specifically for Android that will parse JSON into custom objects in your project. While there are existing libraries that accomplish this same task, Autoparse uses code generation rather than reflection to populate your project's custom objects. As such, Autoparse does not suffer the performance from using reflection and is ideal for applications on devices with limited resources (e.g. phones).

## The Problem

Suppose you receive a JSON response from your server like the following.
```json
{
    "widget":"root",
    "title":"My Page",
    "children":[
        {
            "widget":"button",
            "label":"Settings",
            "uri":"/a/path/to/somewhere"
        },
        {
            "widget":"text",
            "label":"This is important!",
            "value":"Just kidding..."
        }
    ]
}
```

And you would like to parse that into some custom objects like the following

```java
public class Root {
    String title;
    List<Object> children;
}

public class Button {
    String label;
    String uri;
}

public class Text {
    String label;
    String text;
}
```

Using a JsonReader to populate all of your classes by hand might not be such a terrible task if you have a small base of models to parse. But if you have many possible objects that can be created, some of which contain many fields, it can become quite a pain.

## The Solution

Autoparse attempts to make your life easier by making you do the minimal amount of work to define how your custom objects relate to the JSON. All you have to do is state which field goes with which name. So our Root class will look like this.

```java
@JsonObject
public class Root {

    @JsonValue("title")
    private String title;

    @JsonValue("children")
    private List<Object> children;
}
```

That is all you need to do for Autoparse to know how to parse Root.

Now, you'll notice that our example JSON had a peculiarity about it. Every object has a string keyed by "widget". This is a tag for the type of object the JSON represents. Autoparse calls this construct a Discrimination Name-Value Pair, and refers to the individual components as the Discrimination Name and the Discrimination Value. Autoparse can use this construct to determine which object to create when parsing the JSON. You can tell Autoparse which discrimination value your object corresponds to by adding it to the @JsonObject annotation on the class. So a complete class definition for Button would be the following.

```java
@JsonObject("button")
public class Button {

    @JsonValue("label")
    String label;

    @JsonValue("uri")
    String uri;
}
```

To actually parse your JSON input stream, you just need to do the following.

```java
JsonStreamParser parser = JsonStreamParserFactory.newJsonStreamParser(
    new JsonParserSettingsBuilder.withDiscriminationName("widget").builld());

InputStream in = ... // get input stream for your JSON document
Root root = (Root) parser.parseStream(in);
```

And you're done.

## Requirements

For Autoparse to work with your objects, they must each have a non-private no-argument constructor. Without this, Autoparse will not be able to create new instances of your objects, and you will therefore get a compilation error.
Also, each field you want Autoparse to set must be non-private and non-final. Autoparse will give you a compilation error on a private or final field annotated with `@JsonValue`.

Autoparse can natively handle any field of a primitive type (e.g. boolean, int, short, char) along with their boxed counterparts, String, BigDecimal, BigInteger, JSONObject, and JSONArray. It can also handle Collections of these objects (namely Collection, List, Set, LinkedList, ArrayList, HashSet, and LinkedHashSet) recursively, that is to say, Autoparse can populate a field of type `Collection<List<String>>`, assuming the appropriate element in the JSON is an array of arrays of strings.

Any other object type Autoparse will attempt to parse into a custom object. If if it cannot find a suitable parser, then Autoparse will attempt to assign the field as a JSONObject or JSONArray. If it can't do that, you will get a runtime exception.

## Other Constructs

### Settings

A JsonParserSettings object lets you configure a particular JsonStreamParser. Several of the constructs discussed below are configured this way and examples are provided. You may construct a new settings object via the JsonParserSettingsBuilder, and use it in the `JsonStreamParserFactory.newJsonStreamParser(JsonParserSettings)` method.

### Alternate names

Autoparse allows objects to map to more than one discrimination name

```java
@JsonObject({"button", "commandButton", "colorButton"})
public class Button { ... }
```

or fields to map to more than one name.

```java
@JsonValue({"value","rawValue"})
String value;
```

However, two objects cannot map to the same discrimination name,

```java
// DON'T DO THIS! This will result in a compilation error.
@JsonObject("button")
public class Button1 { ... }

@JsonObject("button")
public class Button2 { ... }
```

and two fields within an object cannot map to the same discrimination name.

```java
// DON'T DO THIS! This will result in a compilation error.
@JsonObject("button")
public class Button {

    @JsonValue("value")
    String value;

    @JsonValue("value")
    String otherValue;
}
```

If you have such a setup, Autoparse will give you a compilation error.

Also, if within a object of the JSON document both "value" and "rawValue" show up, and your field is annotated with both of those name, either value could be assigned to the the field. The behavior is undefined.

### Setters

Autoparse can do everything mentioned about fields with setters. These must be non-private methods that take a single parameter. The type of the parameter is equivalent to the type of the field. A setter is annotated the same way.

```java
@JsonValue("My List of Buttons")
void setButtons(List<Button> buttons) { ... }
```

### Parse by Type
Autoparse will use the discrimination value to determine the type of an object in the JSON if it cannot otherwise determine what type the object should be. The primary way Autoparse determines the type is based on the type of the field (or parameter of the setter) to which the object must be assigned.

For example, suppose you have a grid with rows and columns

```java
@JsonObject("grid")
public class Grid {

    @JsonValue("rows")
    List<Row> rows;

    @JsonValue("columns")
    List<Column> columns;
}

@JsonObject
public class Row { ... }

@JsonObject
public class Column { ... }
```

and suppose that Autoparse is parsing the following JSON

```json
{
    "widget":"grid",
    "columns":[
        {
            "label":"my col"
        }
    ],
    "rows":[
        {
            "value":1.2
        },
        {
            "value":2.5
        }
    ]
}
```

When Autoparse encounters the "columns" element, it will use the generated parser for Column for each object in the array. Similarly, when Autoparse encounters the "rows" element, it will use the generated parser for Row for each object in the array. In fact, it would not matter if there was a "widget":"button" in the column object. Autoparse knows that the object must be a Column because that is what the field requires, so it will only attempt to parse it as a Column.

However, if you had not annotated the Column class with @JsonObject, then Autoparse would not know how to parse that object and as a result, a runtime exception would be thrown when trying to parse the JSON document.

### Custom Parsers

Autoparse JSON allows you plug your own custom parsers into the process. You parser must implement the JsonObjectParser interface and follow the complete contract there. Once done, you may register your parser on the object that it parses

```java
@JsonObject(value = "customObject", parser = CustomObjectParser.class)
public class CustomObject { ... }
```

In this case, Autoparse will not generate a parser for CustomObject, but will use CustomObjectParser directly anytime a CustomObject is required or if the "customObject" discrimination value is encountered.

Alternatively, you may specify a particular parser for a field.

```java
@JsonValue(value = "a special button", parser = SpecialButtonParser.class)
Button specialButton;
```

Even though Autoparse generated a parser for Button, it will use SpecialButtonParser for that field. You may also do this for objects that are not annotated with `@JsonObject`. For instance

```java
@JsonValue(value = "map", parser = MapParser.class)
Map<String, String> myMap;
```

If you write a custom parser, it should be a singleton and must declare a non-private, static field named "INSTANCE" in order for Autoparse to use it. If your parser does not contain such a field, then Autoparse will give you a compilation error.

### The Unknown Object Parser

Suppose you have an annotated field that can take any object.

```java
@JsonValue("anything")
Object aThing;
```

If the JSON value of "anything" is a string, number, or boolean, `aThing` will be given a String, the appropriate boxed number, or a Boolean. But, if the value of "anything" is an object without a discrimination value, Autoparse will assign a JSONObject to `aThing`.

If you would rather have a custom object be returned instead of a JSONObject, you can use the Unknown Object Parser feature. There are two ways you can do this.

One is to provide a special parser for when unknown objects are encountered.

```java
new JsonParserSettingsBuilder().withUnknownObjectParser(MyUnknownObjectParser.INSTANCE).build();
```

The other is annotate a class with `@JsonObject` and provide that class.

```java
new JsonParserSettingsBuilder().withUnknownObjectClass(MyUnknownObject.class).build();
```

In this case, Autoparse will use the generated parser for MyUnknownObject.

Note that even with this setting, you may force Autoparse to provide you with a JSONObject by specifying JSONObject as the type of the field.

### The JsonSelfValues Annotation

Sometimes you may want to retain the key-value pairs in a JSON object as a Map rather than saving the individual values to fields. If so, you can use `@JsonSelfValues` to annotate a field of type `Map<String, Object>`. Anything in the object not assigned to another field or passed to a setter will be put into a map and assigned to the indicated field. This can be especially useful when the object being parsed is the Unknown Object.

### Partitions

Sometimes you may only want Autoparse to consider a subset of your custom objects when trying to parse a JSON document. In this case, the JsonParserPartition annotation will help you. This annotation marks a package and should normally be used in a `package-info.java` file, like so.

```java
@JsonParserPartition
package my.very.own.partition;

import com.workday.autoparse.json.annotation.JsonParserPartition;
```

You may configure a JsonStreamParser to use a particular set of partitions with the settings object.

```java
new JsonParserSettingsBuilder().withPartitions("my.very.own.partition").build();
```

All classes annotated with `@JsonObject` that exist in this package and its subpackages (excluding subpackages also annotated with `@JsonParserPartition`) will be included in this partition. Any classes annotated with `@JsonObject` that do not have an ancestor package annotated with `@JsonParserPartition` will be placed into a default partition.

Note that it is especially important for libraries that use Autoparse to avoid using the default partition. Due to an implementation detail, if two libraries using the default partition are included in the same project, that project will encounter a duplicate class compilation error.
