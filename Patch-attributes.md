The page outlines the new added HarmonyX patch attributes. The attributes can be generally applied to methods and classes like the normal `HarmonyPatch` attribute.

## `HarmonyWrapSafe`

Example:

```cs
[HarmonyPrefix]
[HarmonyWrapSafe]
[HarmonyPatch(typeof(TargetClass), "TargetMethod")]
static void ExamplePrefix();
```

The attribute will automatically wrap the patch into a generic `try`/`catch` block that catches all exceptions. Any exceptions thrown by the patch are logged by Harmony as errors but are otherwise skipped. *Other patches and original code are unaffected*.