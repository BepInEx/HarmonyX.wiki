# Harmony annotations

To indicate that a class contains patch methods it needs to be annotated with at lease one of the following class annotations:
	
* **[HarmonyPatch(Type)]**  
	Defines the class to be patched

* **[HarmonyPatch(string)]**  
	Defines the method to be patched

* **[HarmonyPatch(Type[])]**  
	Defines the attributes of the method to be patched

The combination of those annotations defines the target method.

Examples:

Method **string.ToUpper()**

	[HarmonyPatch(typeof(string))]
	[HarmonyPatch("ToUpper")]
	class MyPatch
	{
		//...
	}

Property **Account** in class **MyClass**

	[HarmonyPatch(typeof(MyClass))]
	[HarmonyPatch("get_Account")]
	class MyPatch
	{
		//...
	}

Method **list.CopyTo(string[], int)**

	[HarmonyPatch(typeof(string))]
	[HarmonyPatch("CopyTo")]
	[HarmonyPatch(new Type[] { typeof(string[]), typeof(int) })]
	class MyPatch
	{
		//...
	}
	
Inside the class Harmony searches for methods with the specific names `TargetMethod()`, `Prepare()`, `Prefix()` or `Postfix()`. Instead of relying on those names, you can also use the method annoations `[HarmonyTargetMethod ]`, `[HarmonyPrepare]`, `[HarmonyPrefix]` or `[HarmonyPostfix]`.

**TargetMethod** (Optional)

Most of the times, you will use a combination of `HarmonyPatch()` annotations on the class to define the method you want to patch. Sometimes though, it is necessary to calculate the method with code. For this, Harmony searches for a method called

	static MethodInfo TargetMethod()
	static MethodInfo TargetMethod(Harmony instance)
	// or
	[HarmonyTargetMethod]
	static MethodInfo CalculateMethod(...)
	
That method, if it exists, is expected to return a `MethodInfo` of the method to be patched. You can optionally receive the harmony instance if you want to run other Harmony methods inside your code. Note: *You cannot remove all attributes from the class so keep at least an empty* **`[HarmonyPatch]`** *for Harmony to find it.*

**Prepare** (Optional)

Before the patching, Harmony gives you a chance to prepare your state. For this, Harmony searches for a method called

	static bool Prepare()
	static bool Prepare(Harmony instance)
	static bool Prepare(Harmony instance, MethodInfo original)
	// or
	[HarmonyPrepare]
	static bool MyInitializer(...)
	
That method, if it exists, is expected to return a boolean that controls if patching will happen. You can optionally receive the harmony instance if you want to run other Harmony methods inside your code.

**Prefix** (Optional)

	static bool Prefix(...)
	// or
	[HarmonyPrefix]
	static bool MyPrefix(...)

This method defines the code that is executed before the original method. It follows the guidelines defined in [[Patching|Patching]].

**Postfix** (Optional)

	static bool Postfix(...)
	// or
	[HarmonyPostfix]
	static bool MyPostfix(...)

This method defines the code that is executed after the original method. It follows the guidelines defined in [[Patching|Patching]].