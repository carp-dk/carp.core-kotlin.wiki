This library supports serialization of CARP domain objects, for both the JVM and JavaScript runtime. This is achieved by relying on the [`kotlinx.serialization`](https://github.com/Kotlin/kotlinx.serialization) library and compiler plugin. Classes are made serializable by applying a `@Serializable` annotation to the class definition. Custom serializers for classes and properties can be specified through an optional `KClass` parameter of `@Serializable` which specifies the custom `KSerializer<T>` to use, e.g., `@Serializable( CustomSerializer::class )`.

Most of this is self-explanatory when looking at the codebase. [`StudyProtocolSnapshot`](https://github.com/cph-cachet/carp.core-kotlin/blob/develop/carp.protocols.core/carp.protocols.core-common/src/main/dk/cachet/carp/protocols/domain/StudyProtocolSnapshot.kt) is a good starting point to see how composite objects with complicated hierarchies of inheriting objects can be serialized (through helper methods `fromJson` and `toJson`). But, what follows are several pointers on how to use this library which are not as well documented in `kotlinx.serialization`, and might be useful **in case you need to understand the codebase, extend on base types, or introduce new ones**.

In addition, documentation is provided on how **polymorph serialization** is enabled on the JavaScript runtime; something which is not supported by default by `kotlinx.serialization`, and our (novel?) approach to **(de)serializing unknown objects** extending from a known base class (`UnknownPolymorphicSerializer`).

# Abstract types and inheritance

**Summary**:

- Apply `@Serializable` to bass classes.
- Apply `@Transient` to abstract properties in base classes.

To support serializing inheriting types, the `@Serializable` attribute also needs to be applied to base classes. Otherwise, properties defined in the base class (and not overriden in extending classes) won't be serialized. Conversely, properties which are overridden in extending types should have a `@Transient` attribute applied to them in the base class, [otherwise they will appear twice in the serialized output](https://github.com/cph-cachet/carp.core-kotlin/issues/4).
```
@Serializable
abstract class DeviceDescriptor
{
    @Transient
    abstract val roleName: String
}
```

# JavaScript compiler plugin limitations

- Custom serializers are not found by the JavaScript compiler plugin when they are marked as _private_. A not-so-helpful error _"Can't locate default serializer for class ..."_ appears. **We recommend marking custom serializers as _internal_**.
- The [serializer for classes with named companion objects cannot be found](https://github.com/Kotlin/kotlinx.serialization/issues/226). **We recommend not to name companion objects.** The compiler plugin adds a `serializer()` method to the companion object, and the JavaScript runtime relies on the default name of companion objects (`Companion`). This is [something I fixed for the JVM runtime](https://github.com/Kotlin/kotlinx.serialization/pull/130), but seems harder to do for the JS runtime.

# Polymorph serialization

The JVM runtime relies on a `PolymorphicSerializer` to serialize polymorph types (i.e., base class definitions with extending types). However, due to current limitations in reflection support for the Kotlin JavaScript runtime, [this serializer is simply not supported by `kotlinx.serialization`](https://github.com/Kotlin/kotlinx.serialization/issues/101). Therefore, the JavaScript compiler plugin throws errors when `@Serializable` is added to classes which contain polymorph types.

With a bit of extra work (making up for Kotlin JS reflection shortcomings), we managed to get a custom `PolymorphicSerializer` to work. This custom serializer requires **each type extending from a polymorph base class to be registered exactly once as follows**:

```
package dk.cachet.carp.protocols.domain.devices

@Serializable
data class StubDeviceDescriptor( override val roleName: String = "Stub device" )
    : DeviceDescriptor()
{
    companion object
    {
        init
        {
            PolymorphicSerializer.registerSerializer( StubDeviceDescriptor::class, "dk.cachet.carp.protocols.domain.devices.StubDeviceDescriptor" )
        }
    }
}
```

Through the first parameter, the concrete serializer of the extending type can be retrieved, and **the second parameter is the fully qualified name (including the namespace) of the type**. One downside (minor, considering the considerable amount of code reuse this offers) is that types with duplicate names cannot be registered (during serialization, JS only has access to the class name); an error is thrown when trying to do so.

To use this serializer it needs to be specified as the custom serializer wherever polymorph types are expected. [This is in line with the current design proposal of Kotlin 1.3](https://github.com/Kotlin/KEEP/blob/serialization/proposals/extensions/serialization.md#polymorphism), so is unlikely to change significantly in the future.


```
@Serializable
class Nested(
    @Serializable( PolymorphicSerializer::class )
    val field: BaseClass )
```

For _lists_ of polymorph objects, `PolymorphicArrayListSerializer` can be used, and similar serializers can/will be added for other collection types:

```
@Serializable
class Nested(
    @Serializable( PolymorphicArrayListSerializer::class )
    val list: List<BaseClass> )
```

# UnknownPolymorphicSerializer: (De)serializing unknown types

A core design principle of our architecture is to be extensible. Many of the (domain model) classes contained in this library can be---and are meant to be---extended by external users. The question then arises how we should 'load' such custom classes when they are sent to our infrastructure which is unaware about them.

To enable this, we rely on **a custom serializer for each of the base classes which are designed for extension**. When encountering unknown types, these serializers extract the _base properties_ they do know about, and 'wrap' the unknown type in a custom type definition deriving from the same base class, thereby providing transparent access to base properties without having to know the concrete type (the type does not need to be 'loaded' at runtime). When serializing unknown types, the original serialized form is output again. Thus, the **'wrapper' is only ever present while the custom domain objects are held in memory on a runtime which does not have the concrete type available**. We envision this will greatly facilitate dealing with (or simply ignoring) such objects, making the codebase more stable and maintainable.

To facilitate the creation of these custom serializers, the abstract base class `UnknownPolymorphicSerializer<P: Any, W: P>` can be used, which is a _"serializer for polymorph objects of type [P] which wraps extending types unknown at runtime as instances of type [W]."_ A helper function `createUnknownPolymorphicSerializer` simplifies creating these concrete classes by only having to pass a method which constructs the custom wrapper based on incoming JSON data. For example, the following code creates an `UnknownPolymorphicSerializer` for a list of abstract `TaskDescriptor` objects.

```
internal object TasksSerializer : KSerializer<List<TaskDescriptor>> by ArrayListSerializer<TaskDescriptor>(
    createUnknownPolymorphicSerializer { className, json -> CustomTaskDescriptor( className, json ) }
)
```

The `CustomTaskDescriptor` needs to extend from the base class, and in addition also implement `UnknownPolymorphicWrapper` (simply providing access to class name and original JSON source). The only real work thus lies in extracting the base properties using traditional JSON parsing. The `kotlinx.serialization` multiplatform JSON parser can be used to this end, as exemplified in [`CustomTaskDescriptor`](https://github.com/cph-cachet/carp.core-kotlin/blob/develop/carp.protocols.core/carp.protocols.core-common/src/main/dk/cachet/carp/protocols/domain/tasks/CustomTaskDescriptor.kt).

Lastly, similar to how normally `PolymorphicArrayListSerializer` would be applied to the property which needs to be serialized as polymorph, the custom serializer needs to be specified:

```
data class StudyProtocolSnapshot(
    ...
    @Serializable( TasksSerializer::class )
    val tasks: List<TaskDescriptor>
    ...
```