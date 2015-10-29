## Getting Started
First you will need to import the dependency:
```xml
<dependency>
    <groupId>nz.co.doltech</groupId>
    <artifactId>databind</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```

Now that you have the dependency in your project you can add them to your GWT module.
```xml
<inherits name="nz.co.doltech.databind.DataBind" />
```

## Usage Guide
First thing to understand when using this library with GWT is that it will generate basic field-based reflection data for the classes you wished to support binding. In order to keep the generated code from bloating the application you need to specify the required classes like so:
```java
@Reflected( classes = {
    ListBox.class,
    TextBox.class,
    Label.class,
    JavaScriptObject.class
})
public interface ReflectionBundle {}
```

You can also add ignored classes to the reflected annotation to avoid creating reflections for certain super classes, since the reflection is done transitively.
```java
@Reflected( classes = {
    ListBox.class,
    TextBox.class,
    Label.class,
    JavaScriptObject.class
},
ignored = {
    IncompatibleClass.class
})
public interface ReflectionBundle {}
```

Now you can start the [Binding Guide](https://github.com/BenDol/Databind/wiki/Binding-Guide)