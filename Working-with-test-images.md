# Dealing with test data

If the source repositories contained all the test images the library has received over the years, it'd be too large to clone in any reasonable amount of time. Instead, we keep a large number of test images in a separate git repository:

https://github.com/drewnoakes/metadata-extractor-images/wiki

These images are used in regression tests, and for comparisons between the outputs of both the .NET and Java implementations.

Repository sizes are currently (Sep 2016):

|Language|Clone|Source|Test Files|
|--------|-----|------|----------|
| Java | 10.76 MB | 1.2 MB | 2.8 MB |
| .NET | 6.22 MB | 1.2 MB | 2.8 MB |
| Images | 1.47 GB | 1.56 GB |

The Java project once included many sample images which are no longer on any live branch, but which still come as part of any clone, because Git (usually) maintains all history in clones. This project originally started with Subversion, during which time several images were added. After moving to Git, many of these were removed, but not from the history. The .NET project started as a conversion of the Java version more recently and doesn't include the full history of the Java project, hence it is smaller.

The images repo is larger on disk than the download size. It's basically add-only, and Git's compression helps a bit. Images are usually well compressed already, especially large ones.

# Unit testing

Images added to the sample image library are accompanied by metadata-extractor's verbose output. Often, adding several variations of images that exercise a piece of code does a better job of assuring QA than a hand written unit test.

# Extracting segments from test images

However there are cases that require bytes from the image file, usually from a known container (e.g. JPEG segment). Instead of adding the whole image, you can add a (small) segment to the source repository to assist with testing. There are several unit tests that demonstrate this process.

* Java [`ExifReaderTest.testStackOverflowOnRevisitationOfSameDirectory`](https://github.com/drewnoakes/metadata-extractor/blob/master/Tests/com/drew/metadata/exif/ExifReaderTest.java#L172)
* .NET [`ExifReaderTest.TestStackOverflowOnRevisitationOfSameDirectory`](https://github.com/drewnoakes/metadata-extractor-dotnet/blob/master/MetadataExtractor.Tests/Formats/Exif/ExifReaderTest.cs#L146)

The library has a command line tool for extracting segments from JPEG files.

* Java [`com.drew.tools.ExtractJpegSegmentTool`](https://github.com/drewnoakes/metadata-extractor/blob/master/Source/com/drew/tools/ExtractJpegSegmentTool.java#L37)
* .NET [`MetadataExtractor.Tools.JpegSegmentExtractor.Program`](https://github.com/drewnoakes/metadata-extractor-dotnet/blob/master/MetadataExtractor.Tools.JpegSegmentExtractor/Program.cs#L34)

But again, before extracting segments, ask yourself whether adding the image to the _metadata-extractor-images_ repository, manually checking the initial metadata file, and later seeing regressions (or improvements) happen automatically via diffs is very useful. Testing the whole image does a much better job of assuring the software works correctly in most cases.