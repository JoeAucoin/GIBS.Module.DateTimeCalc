# GIBS.Module.DateTimeCalc

This module provides date/time calculation functionality for Oqtane.

When both a start and end date are supplied, the record displays in obituary mode with Born on and Deceased dates. Time of day is ignored for its calculations; configured totals and custom templates are still displayed. Records with only one date retain their date/time behavior.

## Requirements

- .NET 11 SDK and Oqtane Framework 11.0.0.
- A sibling `oqtane.framework` checkout with its server already built in Debug for `net11.0`, so local assembly references resolve.

## Build and package

- Run `dotnet build Package\GIBS.Module.DateTimeCalc.Package.csproj -c Release` to build the module projects and create `Package\GIBS.Module.DateTimeCalc.11.0.0.nupkg`.
- Release packaging reads local project outputs and removes older DateTimeCalc packages only after a successful pack. It does not deploy to the framework checkout; install the package through Oqtane.
- On non-Windows systems, Release packaging requires `nuget` and GNU `sort` (with `-V`) on `PATH`.
- The Package project's Debug post-build script copies files into `oqtane.framework`. Avoid Debug Package or solution builds if that checkout must remain unchanged.
