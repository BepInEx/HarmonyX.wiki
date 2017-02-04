When you use the **PatchAll(Assembly assembly)** call, Harmony will search through all classes and methods inside the given **assembly** looking for specific Harmony annotations.

A typical patch consists of a class with annotations that looks like this:

	[HarmonyPatch(typeof(SomeTypeHere))]
	[HarmonyPatch("SomeMethodName")]
	class MyPatchClass
	{
		static void Postfix(...)
		{
			...
		}
	}

This will annotate the class with enough information to identify the method to patch. Usually, you will have one class for each method that you want to patch. Inside that class, you define a **Prefix** and/or a **Postfix** method. Harmony will find them by their name. If you annotate those methods you can even have different names.

To indicate that a class contains patch methods it needs to be annotated with at lease one of the following class annotations:
	
* **[HarmonyPatch(Type)]**
	Defines the class to be patched

* **[HarmonyPatch(String)]**
	Defines the method to be patched

* **[HarmonyPatch(Type[])]**
	Defines the attributes of the method to be patched

The combination of those annotations defines the target method. Examples:

To patch method **String.ToUpper()** :

	[HarmonyPatch(typeof(String))]
	[HarmonyPatch("ToUpper")]

To patch property **Account** in class **MyClass** :

	[HarmonyPatch(typeof(MyClass))]
	[HarmonyPatch("get_Account")]

To patch method **list.CopyTo(string[], int)** :

	[HarmonyPatch(typeof(String))]
	[HarmonyPatch("CopyTo")]
	[HarmonyPatch(new Type[] { typeof(String[]), typeof(int) })]

Patch classes can be public or private, static or not. Patch methods can be public or private but must be static since the patched original method does not have any reference to an instance of your patch class. If you use the manual way to specify the patch methods, your patch methods can even be DynamicMethod's.

Next: [[Execution flow | Execution-Flow]]