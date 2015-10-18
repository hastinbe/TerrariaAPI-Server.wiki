This is the official coding standard, which should be used as part of the process for reviewing patches. It is based on the [.NET conventions](http://msdn.microsoft.com/en-us/library/czefa0ke), which should be consulted where guidelines are missing here.

For your convenience this repository supports [EditorConfig](http://editorconfig.org/) to set up source code editors according to this projects format convention.

## The Short Version

* Use tabs for indentation, not spaces.
* Write code, comments, and commit messages in English using standard ASCII encoding.  Patches that add a Byte Order Mark to a file will be rejected.
* Use `var` when declaring temporary variables inside methods.
* Naming:
  * Type, property, and method names are always PascalCase
  * Private variable names are camelCase
  * Public variable names are PascalCase.
* Keep functions short, and return early instead of nesting conditionals.
* Braces around code blocks should reside on their own line, and should be omitted if the block contains a single statement.  The exception to this rule is when there is a short statement (such as a property definition) where the entire statement can reside on a single line.
* Avoid excessive parenthesis around calculations.
* Include a single space around binary operators.
* Don't use excessive xml documentation. A short `/// <summary />` is usually sufficient.  If you find that you need to explain what each of your parameters does, then you should consider renaming the parameters or splitting the function into smaller chunks.
* Comments go on the line above what you want to comment on.

## Additional Details

### Structure
  * One class per file, except in very special cases. The only common exception is traits, which require a `Foo/FooInfo` pair.
  * Files should have the same name as the (primary) class they contain.
  * Don't create new dependencies between assemblies unless you have a really good reason for it.
  * Put classes in the namespace which fits their purpose best.

### Naming
  * Type names are PascalCase. If a typename contains an acronym longer than two characters, don't capitalize the whole thing. For two character acronyms, the correct case depends on context. GL, AL, etc should probably be capitalized; but Cg is always written with the lowercase 'g'.
 * All methods, properties, and events are PascalCase, regardless of visibility.
  * Public fields are PascalCase. There is nothing evil about public fields -- they are preferable to 'dumb' properties.
  * Private fields are camelCase.
  * Function parameters are camelCase. This allows the `Foo = foo;` pattern without requiring one side to be qualified with `this.`
  * Local variables are camelCase.
  * The name for a lambda argument which you don't care about is `_`. For example, `_ => Foo.Bar()` is a lambda function which ignores its argument.
  * Spell typenames correctly. If the spelling varies between dialects of English, prefer the US spelling. `Color`, not `Colour`. `Program`, not `Programme`. This is for consistency with the platform APIs, which are almost always US English.
### Use of Variables, etc.
  * Assign to each local variable exactly once, at its point of definition. Use `var` instead of writing a typename if at all possible (there are a few cases where you can't).

### Use of Types:
  * Do not declare your own delegate types, unless it is impossible to use `Action<>` or `Func<>`. A rare but valid case where this *is* impossible is if a delegate type must take an `out` or `ref` parameter. To obtain a delegate type which would match `void Foo(ref int x)`, you cannot say `Action<ref int>`, since `ref int` is not a valid type parameter. This occurs in the Blowfish implementation, don't treat it as a good pattern to copy.
  * If you need pairs of things, use `Pair<>`. `Pair.New()` enables type inference for this. If at some point you need a third item, don't do `Pair<A,Pair<B,C>>`; that way lies madness. That's a good time to make a real type.
  * If computing some value repeatedly is expensive, don't roll your own caching. Use `Lazy<>`, and use the `Lazy.New()` wrapper to enable type inference.
  * If you want caching which can be invalidated, use `Cached<>`, and use the `Cached.New()` wrapper to enable type inference there too.
  * If you want a lazy key-value mapping, don't roll your own on `Dictionary<>`; use `Cache<>`, and `Cache.New()` for the type inference.
  * Avoid nested types. They are poorly supported by various tools (VS included), and cannot be made less verbose by `using`. A partial exception to this is an enum of values to be used only by the enclosing class, but this is usually poor design.

### General guidelines:
  * Convert `break/continue` to `return` by extracting a function. 
  * Favor standard query operators (in `System.Linq`) over hand-rolled loops whenever possible.
  * Iterator blocks for infinite sequences are *good*. They can be easily composed with a filter such as `.Take(n)`.
  * Iterator blocks which may take an arbitrarily long time to produce an element are *very bad*. For example, this simple iterator for infinitely repeating a sequence is poorly-behaved, since it hangs forever if `ts` is empty:

```csharp
IEnumerable<T> Cycle<T>(this IEnumerable<T> ts)
{
	for(;;)
		foreach(var t in ts)
			yield return t;
}
```
