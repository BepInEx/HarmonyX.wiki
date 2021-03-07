In addition to the normal Harmony transpiler, HarmonyX provides the additional `ILManipulator` patch type, which enables the use of common MonoMod helpers such as `ILCursor`. These patches will allow you to receive an (optional) `ILContext` for the method you're patching as well as the (optional) `MethodBase` of the original method. 

ILManipulators are meant as an alternative to Transpilers, and are fully integrated and compatible with everything else that Harmony provides.

## Usage
ILManipulators can be used in all of the same contexts as Transpilers, with an attribute, with the correct name, or as part of a Reverse Patch.

ILManipulators should always return `void`.

Examples for each usage:
```cs
public class ExampleClassToBePatched
{
    public string ExampleMethod()
    {
        return "example string";
    }
}

[HarmonyPatch(typeof(ExampleClassToBePatched), "ExampleMethod")]
public class PatchClass
{
    // With the correct naming scheme
    public static void ILManipulator(ILContext il, MethodBase original) { }

    // With the correct attribute applied to the method
    [HarmonyILManipulator]
    public static void SomeOtherILManipulator(ILContext ctx, MethodBase orig) { } // parameter names can be anything

    // As part of a reverse patch
    [HarmonyReversePatch]
    [MethodImpl(MethodImplOptions.NoInlining)] // make sure the method is never inlined so the patch as actually called in our code
    public static string ExampleMethodReverse()
    {
        void Manipulator(ILContext il) { } // can be named anything, and all parameters are optional

        Manipulator(); // get rid of compiler warning about unused method
        return default(string); // get rid of compiler error about no value being returned
    }
}
```

TODO: Write comprehensive examples unique to HarmonyX
## External references
To see more details about implementation of MonoMod's ILContext and its helpers to manipulate it, please reference:

* [Unit Tests for HarmonyX](https://github.com/BepInEx/HarmonyX/blob/master/HarmonyTests/Patching/Assets/PatchClasses.cs#L1266)
* [R2wiki Page on Manipulating IL](https://github.com/risk-of-thunder/R2Wiki/wiki/Working-with-IL)

TODO: Find more resources for MonoMod's helpers