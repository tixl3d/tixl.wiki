# Create new Operators

TODO: add video link and more documentation here.

## Adding Down parameters
Internally drop down parameters like _BlendMode_ are treated as integer parameters and only "presented" as drop down options by the UI. This means you can treat them as integer values: animate them, or connect them to with ops like [CountInt]. To display the option as a drop down list, the Editor needs to know how to map each integer value to an option name. This is done by two steps:

1. You need to add an `enum` definition to your class or refer to a definition within another class. You have to insert the following lines in the `Operator\Types\user\yourname\YourOp.cs` file:

```
enum MyOptions {
  Option1,
  Option2,
}
```

2. You have to tell the input to use this `enum`-definition. To do this add the `MappedType = typeof(...)` attribute to your input definition:

```
        [Input(Guid = "AAAAAAAA-BBBB-CCCC-DDDD-EEEEEEEEEEEE", MappedType = typeof(MyOptions))]
        public readonly InputSlot<int> ParameterWithOptions = new();
```

You don't need an IDE to compile these. Just edit the cs file while Tooll is running. But be careful not to modify the GUID of the input. Tooll will notice that the file has been changed and automatically recompile one the fly. 

In the long run, it would be nice to have a UI inside Tooll to do this.