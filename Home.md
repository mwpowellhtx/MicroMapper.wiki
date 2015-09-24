A convention-based object-object mapper.

MicroMapper uses a fluent configuration API to define an object-object mapping strategy. MicroMapper uses a convention-based matching algorithm to match up source to destination values. MicroMapper is geared towards model projection scenarios to flatten complex object models to DTOs and other simple objects, whose design is better suited for serialization, communication, messaging, or simply an anti-corruption layer between the domain and application layer.

MicroMapper supports the following platforms:
* .NET 4+
* Silverlight 5
* Windows Phone 8+
* .NET for Windows Store apps (WinRT)
* Windows Universal Apps
* Xamarin.iOS
* Xamarin.Android

New to MicroMapper? Check out the [[Getting Started]] page first.

# General Features
* [[Flattening]]
* [[Projection]]
* [[Configuration Validation]]
* [[Lists and Arrays]]
* [[Nested Mappings]]
* [[Custom Type Converters]]
* [[Custom Value Resolvers]]
* [[Null Substitution]]
* [[Before and after map actions]]
* [[Containers]]
* [[Mapping Inheritance]]
* [[Queryable Extensions]] (LINQ)
* [[Configuration]]
* [[Conditional Mapping]]
* [[Open Generics]]

# Conventions Used
All conventions used throughout this documentation will assume that there is an ``IMapperContext`` instance named ``mapper``.

# Samples
The source code contains unit tests and samples for all of the features listed above.  To view the samples, browse the [source code](https://github.com/mwpowellhtx/MicroMapper/tree/develop/src/AutoMapperSamples).

# Housekeeping

The latest builds can be found at [NuGet](http://www.nuget.org/packages/micromapper)

~~The dev builds can be found at [MyGet](https://www.myget.org/F/micromapperdev/api/v2)~~ (TBD: probably AppVeyor)

The discussion group is hosted on [Google Groups](http://groups.google.com/group/micromapper-users)
