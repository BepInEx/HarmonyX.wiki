When you use the **PatchAll(Assembly assembly)** call, Harmony will search through all classes and methods inside the given **assembly** looking for specific Harmony annotations.

A typical patch consists of a class with annotations that looks like this:

	**[HarmonyPatch(typeof(SomeTypeHere))]**
	**[HarmonyPatch("SomeMethodName")]**
	class SomeReplacementClass
	{
		static void Postfix(...)
		{
			...
		}
	}

This will annotate the class with enough information to identify the method to patch. Usually, you will have one class for each method that you want to patch. Inside that class, you define a **Prefix** and/or a **Postfix** method. Harmony will find them by their name. If you annotate those methods you can even have different names.

To indicate that a class contains patch methods it needs to be annotated with at lease one of the following class annotations:
	
* [HarmonyPatch(Type)]
	Defines the class to be patched

* [HarmonyPatch(string)]
	Defines the method to be patched

* [HarmonyPatch(Type[])]
	Defines the attributes of the method to be patched

The combination of those annotations defines the target method. Examples:

Method **string.ToUpper()**

	[HarmonyPatch(typeof(string))]
	[HarmonyPatch("ToUpper")]

Property **Account** in class **MyClass**

	[HarmonyPatch(typeof(MyClass))]
	[HarmonyPatch("get_Account")]

Method **list.CopyTo(string[], int)**

	[HarmonyPatch(typeof(string))]
	[HarmonyPatch("CopyTo")]
	[HarmonyPatch(new Type[] { typeof(string[]), typeof(int) })]

Next: [[Execution flow | Execution-Flow]]