# Not applicable
# Compatibility
***
## Application Compatibility
The ArcMap Raster Editor can be installed at any computer that have installed ArcMap 10.X. Be sure that you select and install the correct library compatible to a specific version because [add-ins are not backward compatible][1]. Add-in is a new feature introduced since ArcMap 10.0, so the tool is not compatible with ArcMap 9.3 and earlier versions.

**Note**: The beta version can only support ArcMap 10.2. The following release will have fully compatibility.

* * *
## Development Compatibility
The ArcMap Raster Editor is using Visual Studio 2012 in C# based on .Net Framework 3.5 and ArcObject SDK 10.2. If you want to follow or rewrite the project and use other platforms, please check the following guide.

### Other Versions of Visual Studio
Solutions of different version of Visual Studio are completely convertible. If you are not developing on Visual Studio 2012, the most convenient way is to use tool like [Visual Studio Project Converter][2] to convert my project to the proper version. Or your can manually modify the **RasterEditor.sln**:
#### 1) Find the first two lines of the file:

    Microsoft Visual Studio Solution File, Format Version 12.00
    # Visual Studio 2012
#### 2) Change for Visual Studio 2010:

    Microsoft Visual Studio Solution File, Format Version 11.00
    # Visual Studio 2010
#### 3) Change for Visual Studio 2008:

    Microsoft Visual Studio Solution File, Format Version 10.00
    # Visual Studio 2008

### Other Version of ArcObject SDK
Because of the minor difference among ArcObject SDK 10.X, it is easy to move the project to other versions by replacing the incorrect libraries.

[1]: http://resources.arcgis.com/en/help/main/10.1/index.html#//014p0000001m000000
[2]: http://vsprojectconverter.codeplex.com/

    