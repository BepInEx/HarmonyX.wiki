#### Bootstrapping

To instantiate Harmony, you simply call

	var harmony = HarmonyInstance.Create("com.company.project.product"); 
The id should be in reverse domain notation and must be unique. In order to understand and react on existing patches of others, all patches in Harmony are bound to that id.

This allows other authors to execute their patches before or after a specific patch by using the `HarmonyBefore` and `HarmonyAfter` annotations.

Once you have a Harmony instance, you can delegate the search for patch methods to Harmony by calling


	harmony.PatchAll(typeof(Main).Module); 
which will search the give module for all classes that are annotated with Harmony annotations. All patches are registered automatically and you're done.

#### Manual patching

For more control, you can patch like this:

	var harmony = HarmonyInstance.Create("com.company.project.product"); 
	var original = typeof(TheClass).GetMethod("TheMethod");
	var prefix = typeof(MyPatchClass1).GetMethod("SomeMethod");
	var postfix = typeof(MyPatchClass2).GetMethod("SomeMethod");
	harmony.Patch(original, prefix, postfix);

Next: [[Patching | Patching]]