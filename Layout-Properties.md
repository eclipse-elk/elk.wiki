Layout properties or layout options are key-value pairs that configure the behavior of automatic layout algorithms. Let's look at all of the involved classes first before we concentrate on how to actually use them in practice.


# Involved Classes

When it comes to properties, there are two main types we need to cover: the properties themselves, and the objects we can configure through properties.


## Properties

The most important type when it comes to properties is the `IProperty` interface. Instances of that interface describe the abstract attributes of each kind of property has:

1. An identifier that, well, identifies the kind of property.
1. A default value that is used if a property has not been explicitly set.
1. Optional lower and upper bounds that define the valid range of values for that property.

Note the `IProperty` is actually `IProperty<T>`, whose type parameter `T` corresponds to the type of the property's values.

The most important implementation of `IProperty` is the `Property` class. Chances are you won't have to provide your own implementation of `IProperty` since the `Property` class should cover all your needs.


## Property Holders

Classes that implement `IPropertyHolder` are basically maps from `IProperty` objects to property values. All graph elements are usually annotated with an instance of `KLayoutData`, which implements the `IPropertyHolder` interface. To get hold of the properties of a graph element, use code such as this:

```java
KGraphElement graphElement = ...;
KLayoutData layoutData = graphElement.getData(KLayoutData.class);
boolean debugMode = layoutData.getProperty(CoreOptions.DEBUG_MODE);
```

Of course, since `IProperty` is a generic type, there is no explicit type casting involved here. Also, if the `CoreOptions.DEBUG_MODE` property is not set on `layoutData`, the `getProperty(...)` method will simply return the property's default value, which in this case is `false`.

To set a property's value on a property holder, use this code:

```java
KGraphElement graphElement = ...;
KLayoutData layoutData = graphElement.getData(KLayoutData.class);
layoutData.setProperty(CoreOptions.DEBUG_MODE, true);
```