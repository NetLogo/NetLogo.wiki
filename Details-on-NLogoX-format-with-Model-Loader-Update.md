
# Table of Contents

1.  [Introduction into the NLogoX branch](#orgf41edbe)
    1.  [Concerns addressed by the NLogoX branch](#org0682311)
    2.  [File-loading relies on the text instead of the file format](#org786c951)
    3.  [Word of Caution with Duplicate Commits from the Archive](#org873bc75)
    4.  [Key Commits](#org028303e)
        1.  [Adds first pass ".nlogox" format, simplifies ".nlogo" loading](#org4b4d69a)
        2.  [Consolidate view display mode logic and resizing methods](#orgf9d9b18)
        3.  [Switch XmlReader generation to plugin](#org1fff359)
        4.  [Make .nlogox authoritative for 2D & 3D](#orgcb24101)
    5.  [File Loader](#org5e1e185)
    6.  [Code Generation](#org2dee695)
    7.  [Default XML Saving/Opening](#org6ba97f8)
        1.  [Non-XML](#orgaff2553)
        2.  [XML](#org708f033)
    8. [Test Files have not been included](#orgf97f530)



<a id="orgf41edbe"></a>

# Introduction into the NLogoX branch

-   From an archived branch

For most users, the saving, opening, and editing features should be sufficient for normal users.
The schema for the nlogox format is built using W3C XML schema (sometimes referred to as xsd).
It is a standard format for describing xml-based data representations. NLogoX files are also valid
XML files and may be operated on using XMl tools such as XSLT and Xpath.

There are several major areas that this guide covers. Many users are only interested in a single
type or section of the format; we recommend using the table of contents (below) to learn more about
your area of interest.

This page is divided into several topics. The first of these mentions concerns addressed with
the feature. The later sections discuss how recent changes may influence how updates are applied.
Their content in terms of these types have links where appropriate.

<a id="org0682311"></a>

## Concerns addressed by the NLogoX branch

As NetLogo has grown in complexity and versatility, general purpose file formats like XML and
JSON have grown in popularity and support. A disadvantage of the old format was that
few programs (besides NetLogo) could understand the details of objects stored in it.

By adding support for XML, it would address the limitations of the old file format, which
would encode more data into the file. With XML, one thing that encourages this change 
is the use XML generators instead of coding the parser, which is less error-prone.

### Brief Note

With the partial addition of the NLogoX branch, there are a couple commits that need to
be included to ensure the NLogoX branch works with the latest branch. Some features include:
  - Adding the world dimension update, which updates how models are represented in space in NetLogo
  - Adding the new xml generators, which produce the XML reader and writer

With the NLogoX update, the file loading in NetLogo relies on code provided by the Cats library.
This means that the project would need to mention the Cats library, I believe. Some dependencies
included are cats-core and cats-kernel
Reference: <https://github.com/NetLogo/NetLogo/commit/63ffff618a1ca3bed3b5a27bc1df9f5a3c6a2204>


<a id="org786c951"></a>

## File-loading relies on the source instead of the file extension

With a recent change between 6.0.4 and 6.1, the file loader module no longer determines its
model dimension through the file extension, but through the source code. This changes some of
the expectations with the earlier NLogoX branch that utilizes the old mechanism for determining
model dimension. With the update in file extensions, this might influence how XML loaders will 
determine their NetLogo representation, which could be a time consuming read in NetLogo.


<a id="org873bc75"></a>

## Word of Caution with Duplicate Commits from the Archive NLogoX Branch

One of the issues with the old NLogoX branch was that it contained duplicate commits that appear
in the history of the master branch (hexy, at the time). This would cause some mismatch with the
commit history. So, the next section would be on which branches should be considered for updating
the NLogoX branch


<a id="org028303e"></a>

## Key Commits

These commits contain major changes that apply for the NLogoX branch, which will help with piecing
together the expected result.

<a id="org4b4d69a"></a>

### Adds first pass ".nlogox" format, simplifies ".nlogo" loading

-   f938458d6ae5849329b92674aec32cfa11e037b2

This initial commit provided the first working example for NLogoX and can be "easily" merged with 
minimal adjustments (though it does exist in wip-add-nlogox)

<a id="orgf9d9b18"></a>

### Consolidate view display mode logic and resizing methods

-   a747984293ce656de338f41c36ec8d953ebc9bf0


<a id="org1fff359"></a>

### Switch XmlReader generation to plugin

-   a5030ef9576686859642794a43237f72646fdfc8
-   This requires caution since it commits changes to the WorldDimension which could cause some
    issues
-   This commit has two features added in and is somewhat confusing.
    -   Adding a new world data structure for NetLogo, along with updating imports
    -   Update XML schema and plugin (branch contained a simpler generator, but with this commit the
        generator is added as a plugin)


<a id="orgcb24101"></a>

### Make .nlogox authoritative for 2D & 3D

-   e058dbf30d84569fadf9b3898d922e95fa33fe9c
-   This commits adds XML and XSD updates
-   Along with adding more XSD updates, NLogoFormats no longer apply

<a id="org5e1e185"></a>

## Notes on the File Loader

At the moment, there are a couple classes that generalize the process for loading and saving
files. ModelLoader.scala, ModelFormat.scala, ModelReader.scala, and AbstractModelFormat. These
may need to be updated to parse a source with a NLogoX format.

-   ModelLoader is responsible for storing "formatters" that can be used with OpenModel and SaveModel objects, which are responsible for opening and saving files.

-   ModelReader is responsible for providing methods for reading in files and error handling
  + The ModelLoader has two version basicLoader and standardLoader, which can
    be found in App.scala and NetLogo/model/org/nlogo/models/package.scala
-   ModelFormat is a class that manages how formats read, write, and manage source code
-   AbstractModelFormat provides more implementation details with how to read the .nlogo source code
    with different serializers/deserializers



<a id="org2dee695"></a>

## Code Generation

With the xml plugin, there are a couple external requirements:
The latest requirements in the wip-add-nlogox branch is the xml-lib and xml-format-library
in the NetLogo organization. The repository is private and required updates on the bintray
project. This may need to be updated again later in the process.


<a id="org6ba97f8"></a>

## Default XML Saving/Opening


<a id="orgaff2553"></a>

### Non-XML

-   Opening: The model is read normally, creating a model that will save as a non-xml file
-   Saving: The model is saved as its original format
-   Save as: The model is defaulted to an XML format


<a id="org708f033"></a>

### XML

-   Opening: The model is read normally, creating a model that will save as an xml file
-   Saving: The model is saved as its original format
-   Save as: The model is defaulted to an XML format


<a id="orgf97f530"></a>

## Test Files have not been included

Because of some delays, the tests were not included since dependencies did not match up in most
cases, which would cause compilation errors. Since the model loader had some updates
with reading in formats, the tests are no longer valid.

