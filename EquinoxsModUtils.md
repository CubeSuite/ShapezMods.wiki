# Equinox's Mod Utils

This library is a collection of tools for modders to use to make developing mods easier and avoid duplicating code. Limited uses for now, but it will grow as I develop more mods.

How to use:
1. Download and install like any other mod
1. In Visual Studio, add a reference to EquinoxsModUtils.dll
1. Add `using EquinoxsModUtils;` to the top of any files where you want to use it. 

## Reflection

### GetPrivateField

```csharp
public static object GetPrivateField<T>(
  FieldSearchInfo<T> info
)
```

Gets the value of a private field. Can be used with static fields / static classes by tweaking the options in `FieldSearchInfo`. More info on this class after these three functions.

Example use:

```csharp
HUDCameraManager camera = GetCamera();

// .Viewport is a private field in the `HUDCameraManager` class, so use GetPrivateField() to access it.

FieldSearchInfo<HUDCameraManager> viewportInfo = new FieldSearchInfo<HUDCameraManager>(
  fieldName: "Viewport",
  instance: camera
);

Viewport viewport = (Viewport)EMU.Reflection.GetPrivateField(viewportInfo);
```

### SetPrivateField

```csharp
public static void SetPrivateField<T>(
  FieldSearchInfo<T> info,
  object value
)
```

Sets the value of a private field. Can be used with static fields / static classes by tweaking the options in `FieldSearchInfo`. 

Example use:

```csharp
// See example of GetPrivateField for the creation of the FieldSearchInfo and Viewport objects

viewport.TargetZoom = 6400;
EMU.Reflection.SetPrivateField(viewportInfo, viewport);
```

### InvokePrivateMethod<T>

```csharp
public static void InvokePrivateMethod<T>(
  FieldSearchInfo<T> info,
  object[] args
)
```
This function allows you to call a private method that belongs to the class `T`.

Example use:

```csharp
HUDCameraManager camera = GetCamera();

FieldSearchInfo<HUDCameraManager> info = new FieldSearchInfo<HUDCameraManager>(
  fieldName: "ApplyCameraTransform",
  instance: camera
);

float angle = 0;
float zoom = 500;
EMU.Reflection.InvokePrivateMethod(info, new object[]{ angle, zoom });
```
#### FieldSearchInfo

I'm personally not keen on functions that take lots of arguments, so sometimes I like to create container classes like this one to pass into a function instead. I especially do this when the instance of the class can be reused between functions. In the examples above, `viewportInfo` is used for both `GetPrivateField()` and `SetPrivateField()`. This class contains the information about the field you're trying to access:

```csharp
public class FieldSearchInfo<T> {
  private string fieldName;
  private T instance;
  private bool classIsStatic;
  private bool fieldIsStatic;
}
```

You can set each of these fields via the constructor. Here's what each of them represents:

- `T` - The class that the field / method belongs to.
- `fieldName` - the name of the private field / method you're trying to access.
- 'instance' the instance of the class `T` to get the value from. Use `null` if the class is static.
- `classIsStatic` - Whether the class `T` is static or not. Defaults to false.
- `fieldIsStatic` - Whether the field / method is static or not. Defaults to false.