# Target method annotations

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