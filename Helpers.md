Helpers aim to improve the code responsible for the CodeDOM program graph generation, by making it more readable and easier to write.
# Factories
Most helpers are utility classes providing factory methods returning CodeDOM nodes. Below are some examples
```c#
var short2 = Primitives.Short(2); //returns a new CodePrimitiveExpression with a short 2 as value
var intRef = Types.Int; //returns a new CodeTypeReference for an int
var fieldRef = FieldReferenceExpression.This("field"); //returns a new FieldReferenceExpression referencing this.field
```
# Ensure
Utility class providing methods used to validate CodeDOM nodes creation.
```c#
class Example
{
    public int Property { get; set; }
}

//...
        var val = new CodePropertyReferenceExpression(
            new CodeVariableReferenceExpression("example"),
            typeof(Example).EnsurePropertyExists("Property")); //Ok
        var val = new CodeFieldReferenceExpression(
            new CodeVariableReferenceExpression("example"),
            typeof(Example).EnsureFieldExists("field")); //Throws an exception
//...
```
# FluentCalls
Utility class providing ways of concatenating methods invocations and property/fields access
```c#
var methodInvoke =
    FieldReferenceExpression.Default("test")
        .AndThenGet("Property")
        .AndThenInvoke("Method"); //test.Property.Method()
var invokeOnBase =
    new CodeBaseReferenceExpression()
        .AndThenGet("AnotherProperty")
         .AndThenInvoke(methodInvoke); //base.AnotherProperty.test.Property.Method()
```