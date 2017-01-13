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

# Priorities

With Harmony, the order of patches is not linear. A plugin/mod that comes last can still execute first if necessary. For this to work, patches can be annotated with method annotations:

* **[HarmonyPriority(int)]**  
	Sets the priority of this Prefix/Postfix. Defaults to Priority.Normal (400)

* **[HarmonyBefore(string[])]**  
	Indicates that this Prefix/Postfix should be executed before any of the ID's given

* **[HarmonyAfter(string[])]**  
	Indicates that this Prefix/Postfix should be executed after any of the ID's given

Example:

Given the following method:

	class Foo
	{
		static string Bar()
		{
			return "secret";
		}
	}

and **Plugin 1**

	var harmony = HarmonyInstance.Create("net.example.plugin1");
	harmony.PatchAll(typeof(Main).Module);

	[HarmonyPatch(typeof(Foo))]
	[HarmonyPatch("Bar")]
	class MyPatch
	{
		static void Postfix(ref result)
		{
			result = "new secret 1";
		}
	}

and **Plugin 2**

	var harmony = HarmonyInstance.Create("net.example.plugin2");
	harmony.PatchAll(typeof(Main).Module);

	[HarmonyPatch(typeof(Foo))]
	[HarmonyPatch("Bar")]
	class MyPatch
	{
		static void Postfix(ref result)
		{
			result = "new secret 2";
		}
	}

a call to `Foo.Bar()` would return "new secret 2" because both plugins register their Postfix with the same priority and so the second Postfix overrides the result of the first one. As an author of Plugin 1, you could rewrite your code to

	var harmony = HarmonyInstance.Create("net.example.plugin1");
	harmony.PatchAll(typeof(Main).Module);

	[HarmonyPatch(typeof(Foo))]
	[HarmonyPatch("Bar")]
	class MyPatch
	{
		[HarmonyAfter(new string[] { "net.example.plugin2" })]
		static void Postfix(ref result)
		{
			result = "new secret 1";
		}
	}

and would be executed after net.example.plugin2 which gives you (for a Postfix) the chance to change the result last. Alternatively, you could annotate with [HarmonyPriority(Priority.Low)] to come after plugin1.

All priority annotations are also valid on the class. This will define the priorities for Prefix and Postfix at the same time.