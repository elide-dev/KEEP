# Java `Optional` as Kotlin nullable types

* **Type**: Design proposal
* **Authors**: Sam Gammon, Dario Valdespino (Elide)
* **Status**: Draft, not yet submitted
* **Discussion**: none yet
* **Related YouTrack issue**: to be filed
* **Prototype**: safe-call form only, as a compiler plugin (see [Prototype](#prototype))

## Abstract

We propose that the Kotlin/JVM compiler, behind a flag, load Java declarations
typed `java.util.Optional<T>` as the Kotlin type `T?`, and the primitive
specializations `OptionalInt`, `OptionalLong`, and `OptionalDouble` as `Int?`,
`Long?`, and `Double?`. The compiler inserts the wrap and unwrap calls at the
Java boundary. Kotlin code then uses `?.`, `?:`, `!!`, null checks, and smart
casts on these values with no new operator rules.

The mapping applies when the `Optional` itself is known to be non-null, which
JSpecify annotations let the compiler prove.

## Table of contents

* [Abstract](#abstract)
* [Motivation](#motivation)
* [Benefits to users](#benefits-to-users)
* [Proposal](#proposal)
  * [Type mapping](#type-mapping)
  * [Where the mapping applies](#where-the-mapping-applies)
  * [Nullness of the `Optional` itself](#nullness-of-the-optional-itself)
  * [Compiler flag](#compiler-flag)
  * [Compilation scheme](#compilation-scheme)
  * [Overriding and implementing Java members](#overriding-and-implementing-java-members)
  * [Signature clashes](#signature-clashes)
* [Compatibility and migration](#compatibility-and-migration)
* [Performance](#performance)
* [Alternatives considered](#alternatives-considered)
* [Open questions](#open-questions)
* [Prototype](#prototype)

## Motivation

Given this Java:

```java
@NullMarked
public class Sample {
  public final Long value = 5L;

  public static Optional<Sample> getSample() {
    return Optional.of(new Sample());
  }
}
```

a Kotlin user expects this to work:

```kotlin
fun main() {
  val value = Sample.getSample()?.value
  println("value: $value")
}
```

It does not compile. `Optional<Sample>` is an ordinary class to Kotlin, so the
user has to unwrap it by hand:

```kotlin
import kotlin.jvm.optionals.getOrNull

fun main() {
  val value = Sample.getSample().getOrNull()?.value
  println("value: $value")
}
```

`Optional<T>` and `T?` express the same thing: a value that may be absent.
Kotlin put that idea in the type system. Java, which could not change its type
system, shipped it as a library class in Java 8. Kotlin's nullable types were
designed before `Optional` existed, and the two have never been connected.

Kotlin already bridges this kind of gap elsewhere on the JVM:

* `java.lang.Integer` is loaded as `Int?`.
* `java.util.List` is loaded as `List` or `MutableList`.
* `@Nullable` and `@NonNull` annotations, including JSpecify, change the
  Kotlin type of a Java declaration.
* Java getters and setters appear as properties, and Java functional
  interfaces accept Kotlin lambdas.

`Optional` is the remaining common case where Java says "maybe absent" and
Kotlin does not hear it. The standard library answer, `getOrNull()` and its
siblings in `kotlin.jvm.optionals`, works, but it puts the burden on every
call site and needs an import each time.

What has changed since this was last discussed is JSpecify. The reason to be
careful with `Optional` was always that the `Optional` reference can itself be
null, which gives three states where `T?` has two. Inside `@NullMarked` code,
or with an explicit `@NonNull`, the compiler now knows the reference is
non-null. Two states remain, and they are exactly the two states of `T?`.

## Benefits to users

**Java APIs read like Kotlin APIs.** `Optional` is common in the JDK and in
major frameworks. With the mapping:

```kotlin
// Spring Data
val user = repository.findById(id) ?: throw NotFound(id)

// Streams
val first = names.stream().filter { it.startsWith("A") }.findFirst() ?: "none"
val max: Int = numbers.stream().mapToInt { it }.max() ?: 0

// java.net.http
val type = response.headers().firstValue("Content-Type")?.lowercase()

// Smart casts
val parent = ProcessHandle.current().parent()
if (parent != null) println(parent.pid())
```

Today each of these needs `.getOrNull()`, `.orElse(null)`, or the `Optional`
combinator API, which duplicates what the language already has.

**One way to handle absence.** Kotlin users learn `?.`, `?:`, `!!`, `let`, and
smart casts. They should not need a second vocabulary (`map`, `flatMap`,
`orElse`, `orElseThrow`, `ifPresent`) only because the callee was written in
Java.

**Mixed codebases get simpler.** Teams migrating from Java to Kotlin often
keep `Optional` in Java signatures for a long time. Kotlin callers in the same
project see idiomatic types immediately, without touching the Java code.

**Java library authors are not penalized.** `Optional` return types are the
recommended Java style. Libraries that follow it currently give Kotlin users a
worse API than libraries that return `@Nullable T`. The mapping removes that
difference.

**No allocation habits to learn.** Users do not need to know that
`Optional<Int>` boxes twice or that `OptionalInt` exists. They see `Int?`.

## Proposal

### Type mapping

| Java type | Kotlin type |
|---|---|
| `Optional<T>` | `T?` |
| `Optional<? extends T>` | `T?` |
| `Optional<?>` | `Any?` |
| `OptionalInt` | `Int?` |
| `OptionalLong` | `Long?` |
| `OptionalDouble` | `Double?` |

`Optional` cannot hold null, so the `T` in the result is always treated as
non-null. Where `T` is a type parameter, the result is `(T & Any)?`.

### Where the mapping applies

The mapping applies to the top-level type of:

* return types of Java methods,
* parameter types of Java methods and constructors,
* Java fields, for both reads and writes,
* synthetic properties derived from Java getters and setters.

It does not apply to:

* **Nested positions.** Type arguments, array component types, and bounds are
  left alone. `List<Optional<T>>` stays `List<Optional<T>>`, and
  `Function<T, Optional<R>>` stays as is. Converting these would require
  copying or wrapping the container. `Optional<Optional<T>>` maps only the
  outer layer, giving `Optional<T>?`.
* **The `Optional` classes themselves.** Members of `java.util.Optional`,
  `OptionalInt`, `OptionalLong`, and `OptionalDouble` are loaded unchanged.
  `Optional.of(x)` still returns an `Optional`, so Kotlin code can still build
  and inspect real `Optional` values when it needs them.
* **Kotlin declarations.** A Kotlin function declared to return `Optional<T>`
  returns `Optional<T>`. The feature is a rule for loading Java declarations
  and does not change the meaning of any Kotlin source type.

### Nullness of the `Optional` itself

The mapping needs to know whether the `Optional` reference can be null.

* **Proven non-null.** The declaration is in `@NullMarked` scope or the type
  is annotated `@NonNull` (JSpecify or any annotation the compiler already
  recognizes). The mapping applies.
* **JDK declarations.** The JDK carries no JSpecify annotations, but its
  `Optional`-returning methods (`Stream.findFirst`, `IntStream.max`,
  `HttpHeaders.firstValue`, and so on) never return a null `Optional` by
  contract. Declarations in `java.*` and `javax.*` are treated as proven
  non-null for this purpose.
* **Proven nullable.** The type is annotated `@Nullable`. The mapping does not
  apply, because three states do not fit in `T?`. The type stays
  `Optional<T>?`.
* **Unknown.** The type is a platform type, `Optional<T>!`. Behavior depends
  on the flag mode below.

### Compiler flag

```
-Xjvm-optional-as-nullable={disable|warn|strict|lenient}
```

* `disable`: current behavior. This is the default.
* `warn`: no mapping. The compiler reports each use that would change meaning
  under `strict`, so a project can migrate first.
* `strict`: map only where the `Optional` is proven non-null.
* `lenient`: also map platform-typed `Optional`s. A null `Optional` reads as
  `null`, the same as an empty one.

The flag is per module and JVM only. It has no effect on other targets, which
never see `java.util.Optional`.

### Compilation scheme

The compiler inserts conversions at the call site. Java bytecode and Java
signatures are unchanged.

Reading a value (return value or field read):

```kotlin
val s: Sample? = Sample.getSample()
// compiles as
val s: Sample? = Sample.getSample().orElse(null)
```

Passing a value (argument or field write):

```kotlin
service.setOwner(owner)          // owner: User?
// compiles as
service.setOwner(Optional.ofNullable(owner))
```

Primitive specializations:

```kotlin
val m: Int? = ints.max()
// compiles as
val tmp = ints.max()
val m: Int? = if (tmp.isPresent) tmp.asInt else null

sink.accept(count)               // count: Int?
// compiles as
sink.accept(if (count != null) OptionalInt.of(count) else OptionalInt.empty())
```

In `lenient` mode the read uses a null-safe unwrap, so a null `Optional`
yields `null`.

Callable references to mapped members, such as `Sample::getSample`, have the
mapped type `() -> Sample?` and are compiled as adapted references.

### Overriding and implementing Java members

A Kotlin class that overrides a mapped Java member writes the mapped type:

```java
@NullMarked
public interface Finder {
  Optional<Sample> find(String key);
}
```

```kotlin
class MapFinder(private val map: Map<String, Sample>) : Finder {
  override fun find(key: String): Sample? = map[key]
}
```

The compiler emits the JVM signature `Optional<Sample> find(String)` and wraps
the result. Java callers see a normal implementation of `Finder`. The same
applies to SAM conversion: a lambda for a Java functional interface whose
method returns `Optional<T>` returns `T?`.

### Signature clashes

If mapping would give two members of the same class the same Kotlin signature,
for example `f(Optional<String>)` next to `f(@Nullable String)`, or
`f(OptionalInt)` next to `f(Integer)`, none of the clashing members are mapped
and the compiler reports a warning at the use site.

## Compatibility and migration

**Binary compatibility.** Nothing changes in compiled Java code. Kotlin
modules compiled with and without the flag interoperate. For Kotlin overrides
of mapped members, Kotlin metadata records the unmapped signature, so the flag
setting of one module does not leak into its consumers.

**Source compatibility.** With the flag enabled, Kotlin code that uses the
`Optional` API on a mapped value stops compiling. This is why the feature is
opt-in. `warn` mode finds these sites, and each has a mechanical replacement:

| Before | After |
|---|---|
| `x.getOrNull()`, `x.orElse(null)` | `x` |
| `x.orElse(d)`, `x.getOrDefault(d)` | `x ?: d` |
| `x.orElseGet { d() }`, `x.getOrElse { d() }` | `x ?: d()` |
| `x.orElseThrow()`, `x.get()` | `x!!` |
| `x.orElseThrow { e() }` | `x ?: throw e()` |
| `x.isPresent` | `x != null` |
| `x.isEmpty` | `x == null` |
| `x.map { f(it) }` | `x?.let { f(it) }` |
| `x.ifPresent { f(it) }` | `x?.let { f(it) }` |

These are suitable for IDE quick-fixes and for an automated migration.

**Identity.** A mapped value has no `Optional` identity. `Optional` is
documented as a value-based class whose identity must not be relied on, so no
correct program observes the difference. Equality is preserved:
`Optional.equals` already compares the contained values.

## Performance

* Reading a mapped value allocates nothing in Kotlin. The `Optional` returned
  by Java is unwrapped and discarded.
* Passing a mapped value allocates one `Optional`, the same as a Java caller
  would.
* `OptionalInt` and its siblings become `Int?`, `Long?`, and `Double?`, which
  box when stored. When the value is consumed immediately by `?:`, `!!`, or a
  null check, the compiler can branch on `isPresent` and avoid the box.

## Alternatives considered

**Keep `getOrNull()`.** This is the status quo. It works, but it is paid at
every call site, and it leaves Java APIs that follow recommended Java style
looking worse in Kotlin than those that return `@Nullable`.

**Rewrite only `?.` on `Optional`.** This was our first design:
`opt?.member` becomes `opt.orElse(null)?.member`. It is small, but it has a
resolution problem. `opt?.map { }`, `opt?.let { }`, and `opt?.toString()`
compile today against `Optional`, so the compiler must choose between the
wrapper's members and the content's members by name. Any rule there is
surprising. It also covers only one operator.

**Special-case each operator.** Extending the rewrite to `?:`, `!!`, `== null`,
and smart casts multiplies the same problem. Each of these already has a
meaning on a non-null `Optional` value, and each would need its own exception.
Mapping the type once gives all of them for free, with the semantics users
already know.

**A compiler plugin.** A plugin can rewrite IR, but the change that matters is
in how Java types are loaded and resolved. That also has to be visible to the
IDE, to documentation tools, and to every other consumer of the frontend. It
belongs in the compiler.

**Map unconditionally, with no flag.** This would break existing code that
calls the `Optional` API. An opt-in flag with a `warn` mode gives projects a
controlled migration.

## Open questions

1. **Passing an existing `Optional`.** Kotlin code can still hold an
   `Optional<T>`, for example from a nested position. Passing it to a mapped
   parameter currently requires unwrapping first. Should the compiler accept
   it directly and skip the wrap?
2. **Default for platform types.** Is `lenient` worth having, or should
   unannotated Java simply stay unmapped?
3. **Guava and other option types.** `com.google.common.base.Optional` has the
   same shape. Should the set of mapped types be fixed to `java.util`, or
   configurable?
4. **Kotlin reflection.** Should `KFunction` and `KProperty` report the mapped
   type or the declared Java type?
5. **Path to default.** If the feature proves out, should it become the
   default in a future language version for `@NullMarked` code?
6. **Escape hatch.** Is a per-call or per-declaration way to see the raw
   `Optional` needed, beyond re-wrapping with `Optional.ofNullable`?

## Prototype

Elide has prototyped the narrower safe-call form
(`opt?.member` to `opt.getOrNull()?.member`) as a Kotlin compiler plugin. The
design in this document changes type loading and overriding, so it needs
frontend support and is not implementable as an IR-only plugin. We intend to
prototype it against the compiler behind the flag described above.
