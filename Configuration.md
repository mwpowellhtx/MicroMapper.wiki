## Initialization
Initialization is the preferred mode of configuring MicroMapper, and should be done once per AppDomain:

```C#
mapper.Initialize(cfg =>
{
    cfg.CreateMap<Foo, Bar>();
    cfg.AddProfile<FooProfile>();
});
```

Mapping configuration is static and should not change/be modified.

## Profile Instances
Can be used to organize MicroMapper Configuration:

```C#
public class OrganizationProfile : Profile 
{
    protected override void Configure()
    {
        // Put CreateMap... Etc.. here
    }

    public override string ProfileName  
    { 
        get { return this.GetType().Name; }
    } 
}
```

Initialize the profile like so:

```C#
mapper.Initialize(cfg =>
{
  cfg.AddProfile<OrganizationProfile>();
});
```

## Naming Conventions
You can set the source and destination naming conventions:

```C#
mapper.Initialize(cfg =>
{
  cfg.SourceMemberNamingConvention = new LowerUnderscoreNamingConvention();
  cfg.DestinationMemberNamingConvention = new PascalCaseNamingConvention();
});
```

This will map the following properties to each other: ``property_name -> PropertyName``.

You can also set this at a per profile level:

```C#
public class OrganizationProfile : Profile 
{
  protected override void Configure() 
  {
    //Put your Mapper.CreateMap... Etc.. here
    SourceMemberNamingConvention = new LowerUnderscoreNamingConvention();
    DestinationMemberNamingConvention = new PascalCaseNamingConvention();
  }
}
```

## Replacing characters
You can also replace individual characters or entire words in source members during member name matching:

```C#
public class Source
{
    public int Value { get; set; }
    public int Ävíator { get; set; }
    public int SubAirlinaFlight { get; set; }
}

public class Destination
{
    public int Value { get; set; }
    public int Aviator { get; set; }
    public int SubAirlineFlight { get; set; }
}
```

We want to replace the individual characters, and perhaps translate a word:

```C#
apper.Initialize(cfg =>
{
    cfg.ReplaceMemberName("Ä", "A");
    cfg.ReplaceMemberName("í", "i");
    cfg.ReplaceMemberName("Airlina", "Airline");
});
```

## Recognizing pre/postfixes

Sometimes your source/destination properties will have common pre/postfixes that cause you to have to do a bunch of custom member mappings because the names don't match up. To address this, you can recognize pre/postixes:

```C#
public class Source
{
    public int frmValue { get; set; }
    public int frmValue2 { get; set; }
}

public class Dest
{
    public int Value { get; set; }
    public int Value2 { get; set; }
}

mapper.Initialize(cfg =>
{
    cfg.RecognizePrefix("frm");
    cfg.CreateMap<Source, Dest>();
});

mapper.AssertConfigurationIsValid();
```

By default MicroMapper recognizes the prefix "Get", if you need to clear the prefix:

```C#
mapper.Initialize(cfg =>
{
    cfg.ClearPrefixes();
    cfg.RecognizePrefixes("tmp");
});
```

## Global property/field filtering

By default, MicroMapper tries to map every public property/field. You can filter out properties/fields with the property/field filters:

```C#
mapper.Initialize(cfg =>
{
    cfg.ShouldMapProperty = pi => pi.IsPublic || pi.IsPrivate;
});
```

## Configuring visibility

By default, MicroMapper only recognizes public members. It can map to private setters, but will skip internal/private methods and properties if the entire property is private/internal. To instruct MicroMapper to recognize members with other visibilities, override the default BindingFlags:

```C#
mapper.Initialize(cfg =>
{
    cfg.BindingFlags = BindingFlags.Public | BindingFlags.NonPublic | BindingFlags.Instance;
    cfg.CreateMap<Source, Destination>();
});
```

Map configurations will now recognize internal/private members.