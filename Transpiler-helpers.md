In addition to common Harmony transpiler helpers like [`CodeInstructionExtensions`](https://harmony.pardeike.net/api/HarmonyLib.CodeInstructionExtensions.html) and [`Transpilers`](https://harmony.pardeike.net/api/HarmonyLib.Transpilers.html), HarmonyX provides some additional helpers to make writing transpilers easier.

This guide assumes you are already familiar with the basics of writing Harmony transpilers and IL manipulation in general. If not, check out the following resources:

* [Transpilers - Harmony Documentation](https://harmony.pardeike.net/articles/patching-transpiler.html)
* [CodeInstruction - Harmony Documentation](https://harmony.pardeike.net/articles/patching-transpiler-codes.html)
* [Working with IL - R2Wiki](https://github.com/risk-of-thunder/R2Wiki/wiki/Working-with-IL)

## Additional transpilers

### `EmitDelegate`

In some cases transpilers are used to insert some complicated logic in the middle of the original method. Especially additional control logic -- conditionals and loops -- are difficult to write out with pure transpilers. In these cases you'd usually make a helper method that contains the desired code and then inject a `call` to your method in the correct position. This can be quite annoying to do for multiple methods.

Borrowing from MonoMod, HarmonyX introduces a helper method [`Transpilers.EmitDelegate`](https://github.com/BepInEx/HarmonyX/blob/master/Harmony/Public/Transpilers.cs#L18-L23) that emits a `call` to an arbitrary delegate.

Example:

```cs
static void SomeOtherMethod();
static void Original()
{
  // ldc.i4.1
  // stdloc.0
  int foo = 1;
  // ldloc.0
  // ldc.i4.s 10
  // add
  // stloc.0
  foo += 10;
  // ldloc.0
  // call SomeOtherMethod(int32)
  SomeOtherMethod(foo);
}


IEnumerable<CodeInstruction> Prefix(IEnumerable<CodeInstruction> instructions)
{
  foreach(CodeInstruction instruction in instructions)
  {
    // Match against call SomeOtherMethod(int32)
    // At that point the value of `foo` is on the stack, in which case our delegate will consume it
    // This is why our delegate returns the new value that's pushed onto the stack
    if (instruction.opcode == OpCodes.Call)
       yield return Transpilers.EmitDelegate<Func<int, int>>(foo => foo + 5); // Emit a `call Delegate`
    yield return instruction;
  }
}
```

## CodeMatcher

Originally Harmony contained `CodeMatcher` class that was [removed from Harmony 2](https://github.com/pardeike/Harmony/commit/25fede0e5e489c328deb13bfb0c73bc12e009981) due to its API not being ready. We decided to add it back and fix the few things to suit our needs better. 

[CodeMatcher](https://github.com/BepInEx/HarmonyX/blob/master/Harmony/Tools/CodeMatcher.cs) allows to write transpilers as a steam of predicates and filters. If you ever used [Unix `sed`](https://www.gnu.org/software/sed/manual/sed.html), you can think of CodeMatcher as a stream editor for IL instructions -- except CodeMatcher supports moving into multiple directions in the IL stream. If you ever used MonoMod, you will find that CodeMatcher is remarkably similar to [`ILCursor`](https://github.com/MonoMod/MonoMod/blob/master/MonoMod.Utils/Cil/ILCursor.cs).

### Basic usage

To use `CodeMatcher`, simply instantiate it passing a collection of instructions to manipulate. At the end of the manipulation, simply call `InstructionEnumeration` to output the manipulated instructions as a `IEnumerable<CodeInstruction>` collection.

Thus, the simplest CodeMatcher is

```cs
IEnumerable<CodeInstruction> Transpiler(IEnumerable<CodeInstruction> instructions)
{
    return new CodeMatcher(instructions)
                 .InstructionEnumeration();
}
```

This matcher takes the instructions are returns the instructions back unmodified.

### Finding patterns

To find a pattern, you can use manly two types of methods:

* `SearchForward` and `SearchBack` -- match against a predicate (`Func<CodeInstruction, bool>`)
* `MatchForward` and `MatchBack` -- match against a `CodeMatch` instance

The first two simply check each a code instruction for a predicate and stop matching once the predicate returns `true`. On the other hand, the latter two are of more interest and thus shall be discussed in more detail.

`Match*` methods take an array of `CodeMatch` instances that represent full or partial matches of an IL instruction. You can think of `CodeMatch` as a glob pattern for an instruction. With `CodeMatch`, you can match an instruction as follows:

* match by just the opcode: for example `new CodeMatch(OpCode.Ldfld)` matches any `ldfld` instruction not caring about the operand;
* match by just operand: for example `new CodeMatch(null, 10)` matches any instruction that has integer `10` as the operand;
* by both the opcode and operand: for example `new CodeMatch(OpCode.Ldstr, "Test")` will match `ldstr "Test"`
* by an arbitrary predicate: for example `new CodeMatch(i => i.opcode == OpCode.Ldfld)` will match if the opcode of the instruction is `ldfld`. You can use any of the [`CodeInstructionExtensions`](https://harmony.pardeike.net/api/HarmonyLib.CodeInstructionExtensions.html) helpers here and more complex logic

With `Match*` methods, you can combine multiple `CodeMatch`es to match a string of instuctions.

Examples:

**Example 1**

```cs
new CodeMatcher(instructions)
    .MatchForward(false, // false = move at the start of the match, true = move at the end of the match
        new CodeMatch(OpCode.Ldstr),
        new CodeMatch(OpCode.Call, AccessTools.Method(typeof(Foo), "Foo")),
        new CodeMatch(OpCode.Ret),
  )
```

will match the following code:

```asm
ldstr ?  ;any string
call Foo.Foo
ret
```

**Example 2**

```cs
new CodeMatcher(instructions)
    .MatchForward(false, // false = move at the start of the match, true = move at the end of the match
        new CodeMatch(OpCodes.Stfld),
        new CodeMatch(OpCodes.Ldarg_0),
        new CodeMatch(i => i.opcode == OpCodes.Ldfld && ((FieldInfo)i.operand).Name == "test"),
  )
```

will match

```asm
stfld ?  ;any field
ldarg.0
ldfld ?.test ;any field the name of which is `test`
```