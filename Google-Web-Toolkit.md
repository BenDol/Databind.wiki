## Getting Started
First you will need to import the dependency:
```xml
<dependency>
    <groupId>nz.co.doltech</groupId>
    <artifactId>databind-gwt</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```

Now that you have the dependency in your project you can add the GWT module.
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

## GWT Examples

### Map Binding
Map binding allows the binding of two objects detecting their fields and matching them together.

Dimension.java
```java
public class Dimension {
    private double m2;
    private boolean approx;

    ...
}
```
DimensionEditor.java
```java
public class DimensionEditor {
    private TextBox m2;
    private CheckBox approx;

    ...
}
```
Binding Implementation
```java
// Create a new Dimension object
Dimension dimension = new Dimension();
dimension.setApprox(true);
dimension.setM2(10.5);

// Create the Dimension editor
DimensionEditor editor = new DimensionEditor();

// Bind the Dimension to the DimensionEditor
Binder.bindObject(dimension).mapTo(editor);

// You can ensure the values have been bound
assertTrue(editor.getApprox().getValue());
assertEquals(editor.getM2().getText(), "10.5");

// Change the editor value
editor.getM2().setValue("12.4", true);

// Ensure the Dimension has update properly
assertEquals(dimension.getM2(), 12.4);
```

### Deep Binding
Deep binding can be accomplished when you have bindings within a binding, note that the example below uses HasValue interface but this can be done without this also.

Dimension.java
```java
public class Dimension {
    private double m2;
    private boolean approx;

    ...
}
```
DimensionEditor.java
```java
public class DimensionEditor implements HasValue<Dimension> {
    private TextBox m2;
    private CheckBox approx;

    @Override
    public Dimension getValue() {
        String m2Text = m2.getText();
        if(!m2Text.isEmpty()) {
            dimension.setM2(Double.parseDouble(m2Text));
        }
        dimension.setApprox(approx.getValue());
        return dimension;
    }

    @Override
    public void setValue(Dimension dimension, boolean fireEvents) {
        String oldM2 = m2.getText();
        boolean oldApprox = approx.getValue();

        m2.setText(String.valueOf(dimension.getM2()));
        approx.setValue(dimension.isApprox());

        if(!oldM2.equals(m2.getText()) || oldApprox != approx.getValue()) {
            ValueChangeEvent.fire(this, dimension);
        }
    }

    ...
}
```
Property.java
```java
public class Property {
   private Dimension dimension;
   ...
}
```
PropertyEditor.java
```java
public class PropertyEditor {
   private DimensionEditor dimension;
   ...
}
```
Binding Implementation
```java
// Create a new Property object
Property property = new Property();

// Create a new Dimension object
Dimension dimension = new Dimension();
dimension.setApprox(true);
dimension.setM2(10.5);

// Set the property Dimension
property.setDimension(dimension);

// Create the Property editor
PropertyEditor propertyEditor = new PropertyEditor();

// Bind the Dimension to the DimensionEditor
Binder.bindObject(property).mapTo(propertyEditor);

// Now that the property is bound to its property editor
// the dimension within the property will also be bound to the
// PropertyEditor's DimensionEditor.
```