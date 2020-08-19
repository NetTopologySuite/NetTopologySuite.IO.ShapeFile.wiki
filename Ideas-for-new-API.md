# Simple usage samples

## No .dbf file (or it's irrelevant)
```csharp
string shapefilePath = @"C:\path\to\file.shp";
foreach (var geom in Shapefiles.ReadWithoutData(shapefilePath))
{
    DoStuffWith(geom);
}
```

## Use data from .dbf file
```csharp
string shapefilePath = @"C:\path\to\file.shp";
foreach (var (geom, data) in Shapefiles.ReadWithData(shapefilePath))
{
    if (!data.GetFieldValue<bool>("BLOCKED"))
    {
        DoStuffWith(geom, data.GetFieldValue<int>("ID"));
    }
}
```

# More advanced usage samples

## Delayed-read, indexing (no .dbf file)
```csharp
string shapefilePath = @"C:\path\to\file.shp";

// the following line returns after reading the .shx file in full and only the header of the .shp
using var geoms = Shapefiles.OpenWithoutData(shapefilePath);
Parallel.For(0, geoms.Length, i =>
{
    // the following line uses the data we read from the .shx file before
    // it reads the range of bytes from the .shp file and decodes it to Geometry
    // if we open it as a memory-mapped file, this can be completely thread-safe
    DoStuffWith(geoms[i]);
});
```

## Delayed-read, cached field lookups, indexing (.dbf file)
```csharp
string shapefilePath = @"C:\path\to\file.shp";

using var geoms = Shapefiles.OpenWithData(shapefilePath);

// .GetFieldValue<T>(string fieldName) from above has two problems:
// 1. we have to look up the index of the field on every call
// 2. we have to check if the field is compatible on every call
// this is probably not the end of the world for most use cases, but
// when you process hundreds of millions of records split among scores
// of shapefiles, it would be nice to be able to do that once per
// shapefile, such that the only check we need to do is "did this
// DataField<T> instance come from this actual shapefile?".
DataField<bool> blockedField = geoms.GetDataField<bool>("BLOCKED");
DataField<int> idField = geoms.GetDataField<int>("ID");
Parallel.For(0, geoms.Length, i =>
{
    // combine the basic concepts from before.  .dbf files support
    // seeking just fine on their own: every record is the same size.
    var (geom, data) = geoms[i];
    if (!data.GetFieldValue(blockedField))
    {
        DoStuffWith(geom, data.GetFieldValue(idField));
    }
});
```