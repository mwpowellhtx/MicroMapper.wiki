# Getting Started Guide
## What is MicroMapper?

MicroMapper is an object-object mapper.  Object-object mapping works by transforming an input object of one type into an output object of a different type.  What makes MicroMapper interesting is that it provides some interesting conventions to take the dirty work out of figuring out how to map type A to type B.  As long as type B follows MicroMapper's established convention, almost zero configuration is needed to map two types.

## Why use MicroMapper?

Mapping code is boring.  Testing mapping code is even more boring.  MicroMapper provides simple configuration of types, as well as simple testing of mappings.  The real question may be "why use object-object mapping?"  Mapping can occur in many places in an application, but mostly in the boundaries between layers, such as between the UI/Domain layers, or Service/Domain layers.  Concerns of one layer often conflict with concerns in another, so object-object mapping leads to segregated models, where concerns for each layer can affect only types in that layer.

## How do I use MicroMapper?

First, you need both a source and destination type to work with.  The destination type's design can be influenced by the layer in which it lives, but MicroMapper works best as long as the names of the members match up to the source type's members.  If you have a source member called "FirstName", this will automatically be mapped to a destination member with the name "FirstName".  MicroMapper also supports [[Flattening]].

MicroMapper will ignore null reference exceptions when mapping your source to your target. This is by design. If you don't like this approach, you can combine MicroMapper's approach with [[Custom-value-resolvers]] if needed.

Once you have your types, and a reference to MicroMapper, you can create a map for the two types.

```C#
mapper.CreateMap<Order, OrderDto>();
```

The type on the left is the source type, and the type on the right is the destination type.  To perform a mapping, use the Map method.

```C#
OrderDto dto = Mapper.Map<OrderDto>(order);
```

MicroMapper also has non-generic versions of these methods, for those cases where you might not know the type at compile time.

## Where do I configure MicroMapper?

If you're using the static Mapper method, configuration should only happen once per AppDomain.  That means the best place to put the configuration code is in application startup, such as the Global.asax file for ASP.NET applications.  Typically, the configuration bootstrapper class is in its own class, and this bootstrapper class is called from the startup method.

## How do I test my mappings?

To test your mappings, you need to create a test that does two things:

* Call your bootstrapper class to create all the mappings
* Call ```IMapperConfigurationContext.AssertConfigurationIsValid```

Here's an example:

```C#
MicroMapperConfiguration.Configure();
mapper.AssertConfigurationIsValid();
```

## Can I see a demo?

Check out the [dnrTV episode on AutoMapper](http://www.dnrtv.com/default.aspx?showNum=155). The fundamentals of the mapping approach are the same as with MicroMapper.
