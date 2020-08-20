# Simple usage samples

## No .dbf file

```csharp
var geoms = BuildMyGeometryInstances(); // must be IReadOnlyList<Geometry>
try
{
    Shapefiles.Write(@"C:\path\to\shapefile.shp", geoms);
}
catch (TooManyPointsException)
{
    // geoms holds too much data for a single shapefile
}
```

## With a `.dbf` file
```csharp
var features = BuildMyFeatureInstances(); // must be IReadOnlyList<IFeature>
try
{
    Shapefiles.Write(@"C:\path\to\shapefile.shp", Encoding.UTF8, features);
}
catch (TooManyPointsException)
{
    // the geometries hold too much data for a single shapefile
}
catch (IncompatibleAttributesException)
{
    // the attributes tables for different features are incompatible with one another
    // e.g., one feature has "ID" as int, but another has "ID" as Guid
}
catch (InvalidAttributeTypesException)
{
    // some feature has an attribute whose type can't be written to DBF
}
catch (AttributeNameTooLongException)
{
    // some feature has an attribute whose name exceeds 255 characters or whatever
}
catch (SingleAttributeTooBigException)
{
    // some attribute's data would require entirely too much space on its own (and we're not using memos)
}
catch (AttributesRecordTooBigException)
{
    // the combination of all attributes among all features take up more space than the largest legal record
}
```