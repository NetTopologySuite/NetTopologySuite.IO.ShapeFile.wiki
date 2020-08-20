# Simple usage samples

## No .dbf file

```csharp
var geoms = BuildMyGeometryInstances(); // must be IReadOnlyList<Geometry>
try
{
    Shapefiles.Write(@"C:\path\to\shapefile.shp", geoms);
}
catch (NoRecordsException)
{
    // the list is empty
}
catch (TooManyPointsException)
{
    // the geometries hold too much data for a single shapefile
}
catch (IncompatibleGeometriesException)
{
    // the list has geometries of multiple different types
}
catch (UnsupportedOrdinatesException)
{
    // the list has geometries with spatial dimensions > 3 or measures > 1
}
```

## With a `.dbf` file
```csharp
var features = BuildMyFeatureInstances(); // must be IReadOnlyList<IFeature>
try
{
    Shapefiles.Write(@"C:\path\to\shapefile.shp", Encoding.UTF8, features);
}
catch (NoRecordsException)
{
    // the list is empty
}
catch (TooManyPointsException)
{
    // the geometries hold too much data for a single shapefile
}
catch (IncompatibleGeometriesException)
{
    // the list has geometries of multiple different types
}
catch (UnsupportedOrdinatesException)
{
    // the list has geometries with spatial dimensions > 3 or measures > 1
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

# More advanced usage samples

## Streamed, fully forward-only, no .dbf file
Separate methods are primarily in order to make the caller give us enough information to compute the final file length.

Exceptions are mostly the same as the "simple" case, minus one or two, plus some more if the extra metadata we got ahead of time is inconsistent with the actual data.

Points:

```csharp
var geoms = BuildMyGeometryInstances(); // this can be any IEnumerable<Geometry>

using Stream mainFileStream = OpenSomeStream();
using Stream indexFileStream = OpenSomeOtherStream();
Shapefiles.WritePointsWithoutData(
    mainFileStream: mainFileStream,
    indexFileStream: indexFileStream,
    geometryCount: 90210,
    ordinates: Ordinates.XY,
    geometries: geoms);
```

MultiPoints:
```csharp
var geoms = BuildMyGeometryInstances(); // this can be any IEnumerable<Geometry>

using Stream mainFileStream = OpenSomeStream();
using Stream indexFileStream = OpenSomeOtherStream();
Shapefiles.WriteMultiPointsWithoutData(
    mainFileStream: mainFileStream,
    indexFileStream: indexFileStream,
    geometryCount: 90210,
    combinedPointCount: 291725,
    ordinates: Ordinates.XY,
    geometries: geoms);
```

LineStrings:
```csharp
var geoms = BuildMyGeometryInstances(); // this can be any IEnumerable<Geometry>

using Stream mainFileStream = OpenSomeStream();
using Stream indexFileStream = OpenSomeOtherStream();
Shapefiles.WriteLineStringsWithoutData(
    mainFileStream: mainFileStream,
    indexFileStream: indexFileStream,
    geometryCount: 90210,
    combinedPointCount: 291725,
    ordinates: Ordinates.XY,
    geometries: geoms);
```

MultiLineStrings:
```csharp
var geoms = BuildMyGeometryInstances(); // this can be any IEnumerable<Geometry>

using Stream mainFileStream = OpenSomeStream();
using Stream indexFileStream = OpenSomeOtherStream();
Shapefiles.WriteMultiLineStringsWithoutData(
    mainFileStream: mainFileStream,
    indexFileStream: indexFileStream,
    geometryCount: 90210,
    combinedLineStringCount: 291725,
    combinedPointCount: 981781,
    ordinates: Ordinates.XY,
    geometries: geoms);
```

Polygons:
```csharp
var geoms = BuildMyGeometryInstances(); // this can be any IEnumerable<Geometry>

using Stream mainFileStream = OpenSomeStream();
using Stream indexFileStream = OpenSomeOtherStream();
Shapefiles.WritePolygonsWithoutData(
    mainFileStream: mainFileStream,
    indexFileStream: indexFileStream,
    geometryCount: 90210,
    combinedRingCount: 291725,
    combinedPointCount: 981781,
    ordinates: Ordinates.XY,
    geometries: geoms);
```

MultiPolygons:
```csharp
var geoms = BuildMyGeometryInstances(); // this can be any IEnumerable<Geometry>

using Stream mainFileStream = OpenSomeStream();
using Stream indexFileStream = OpenSomeOtherStream();
Shapefiles.WriteMultiPolygonsWithoutData(
    mainFileStream: mainFileStream,
    indexFileStream: indexFileStream,
    geometryCount: 90210,
    combinedPolygonCount: 291725,
    combinedRingCount: 981781,
    combinedPointCount: 3712653,
    ordinates: Ordinates.XY,
    geometries: geoms);
```