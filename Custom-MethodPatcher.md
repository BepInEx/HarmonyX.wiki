The core benefit of HarmonyX is the ability to extend the patching backend to support patching alternative methods. This allows to use Harmony's attribute-based patching on methods that are not managed by default.

Some use cases for specifying the custom patching backend:

* Ability to patch mono internal calls and `DllImport` methods. A basic implementation already exists in HarmonyX: [`NativeDetourMethodPatcher`](https://github.com/BepInEx/HarmonyX/blob/master/Harmony/Public/Patching/NativeDetourMethodPatcher.cs)
* Ability to patch Il2Cpp methods like managed methods. An example implementation with Il2CppUnhollower: [IL2CPPDetourMethodPatcher](https://github.com/BepInEx/BepInEx/blob/07a69cf99b29f123f480ef26eaffe63a6879aa46/BepInEx.IL2CPP/Hook/IL2CPPDetourMethodPatcher.cs)

## Basic usage

To implement a custom method patcher:

1. Create a new class that inherits [`MethodPatcher`](https://github.com/BepInEx/HarmonyX/blob/master/Harmony/Public/Patching/MethodPatcher.cs) and implement the required methods. Refer to the documentation that explains each method in detail. In addition, refer to two example implementations:
    * [`ManagedMethodPatcher`](https://github.com/BepInEx/HarmonyX/blob/master/Harmony/Public/Patching/ManagedMethodPatcher.cs) (patched normal managed methods); 
    * [`NativeDetourMethodPatcher`](https://github.com/BepInEx/HarmonyX/blob/master/Harmony/Public/Patching/NativeDetourMethodPatcher.cs) (patches icalls and DllImports)
2. Implement a resolver method. This is a simple static method with the following signature:
    ```cs
    public static void TryResolve(object sender, PatchManager.PatcherResolverEventArgs args)
    {
    }
    ```
    
    The method will be called by HarmonyX when a method is to be patched. The resolver should check the method passed in the `args` and initialize the instance of the custom `MethodPatcher` if there is a match. In most cases the body of `TryResolve` is:

    ```cs
    if (/* some logic to check if args.Original should be patched with the custom patcher */)
        args.MethodPatcher = new MyCustomMethodPatcher(args.Original);
    ```
3. Register your resolver with [`PatchManager.ResolvePatcher`](https://github.com/BepInEx/HarmonyX/blob/master/Harmony/Public/Patching/PatchManager.cs#L24-L34) event. You simply register your resolver as an event handler before applying your patches:
    ```cs
    PatchManager.ResolvePatcher += TryResolve;
    ```