## Map Binding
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

## HasValue Binding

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

MORE EXAMPLES COMING SOON