[Русская версия](Home_Russian)

=ClanLib Overview Documentation=

==Introduction==

ClanLib is a cross platform toolkit library with a primary focus on game creation. The library is Open Source and free for commercial use, under the [[License | ClanLib License]].

The library is split into a number of sub-libraries, each providing different classes of functionality. The library is deliberately built so that the different parts try not to put more external dependencies than they absolutely have to. With the exception of clanCore, you can pretty much cherry pick which libraries and classes you find useful, and avoid using the rest. Because of this, you can easily use ClanLib for non-gaming purposes, or mix ClanLib classes with other libraries without getting forced a load of things upon you that you do not need.

==Getting Started with build environment==

The first step is to ensure that your build environment is set up and ready. We have the following guides to help you with this:

* [[Visual C++ on Windows | Visual C++ on Windows]]
* [[GNU C++ on Linux | GNU C++ (gcc) on Linux systems]]
* [[XCode on Mac OS X | XCode on Mac OS X]] (Not yet supported in Clanlib 3)
* [[MinGW | MinGW on Windows]], [[Anjuta | Anjuta]], [[KDevelop | KDevelop]] (Experimental)

After you have set up your build environment and successfully built ClanLib, you are ready to start creating your applications.

==Creating your applications==
ClanLib supports that you use the normal platform specific main functions, such as main or WinMain, but a more common approach is to use the [[Cross-Platform Application Main | cross platform application main]] provided by the clanApplication library. We have a few simple examples here on how very simple "Hello World" ClanLib applications can look like:

* [[Console "Hello World" Example | Console "Hello World" Example]]
* [[Display "Hello World" Example | Display "Hello World" Example]]

In general, ClanLib is used by simply constructing the objects you require. The only prerequisites is that for each ClanLib sub-library you need to first construct a CL_SetupXX object which performs any initializations and deinitializations required for the library. 

==Getting Help==

If you are having any problems with ClanLib or find some documentation to be limited about a certain topic you can always ask in our forums. These documents might help you as well:

* [[Frequently Asked Questions | Frequently Asked Questions]]
* [[Porting from ClanLib 1.0 API | Porting from ClanLib 1.0 API]]
* [[BreakingChanges | Breaking changes]] between versions.

* [[Class Type | ClanLib class object types overview]]

==Module Overviews==

For information about specific parts of ClanLib, see the module overviews below.

===Core===

* [[Threading | Threading]]
* [[Strings And Text Services | Strings and text services]]
* [[Template Callbacks | Template callbacks]]
* [[Xml Services | XML services]]
* [[Resource Management | Resource management]]
* [[Cascading Style Sheets | Cascading Style Sheets (CSS)]]
* [[File Services And I/O Devices | File services and I/O devices]]
* [[Math and Algorithms | Math and algorithms ]]
* [[SharePtr Usage | SharePtr Usage ]]

===Display===

* [[Window Management | Window management]]
* [[Drawing | Drawing]]
* [[User Input | User input]]
* [[Raster Graphics | Raster graphics]]
* [[Sprites | Sprites]]
* [[Sprite Resources | Sprites Resources]]
* [[Texture Resources | Texture Resources]]
* [[Fonts | Fonts]]
* [[Shader Programs | Shader programs]]
* [[OpenGL | OpenGL]]
* [[Collision Detection | Collision Detection]]
* [[Timing | Timing for Main Loop]]

===Graphical User Interface ===

* [[GUI Framework | GUI framework]]
* [[Theming Model | Theming model]]
* [[Standard Components | Standard Components]]
* [[GUI Framework Details | GUI framework details]]

===Network===

* [[Sockets and DNS | Sockets and DNS]]
* [[NetGame Engine | The NetGame Engine]]
* [[Web Protocols (HTTP, SOAP, etc) | Web protocols (HTTP, SOAP, etc)]]

===Misc===
* [[Sound | Sound]]
* [[Regular Expressions | Regular expressions]]
* [[Database Services | Database services]]
* [[Cross-Platform Application Main | Cross-platform application main]]
* [[Debugging with MSVC | Debugging with MSVC]]
