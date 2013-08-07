If you are familiar with, or have a project using the ClanLib 1.0 API, here are some guidelines to help you port over the code to ClanLib 2. It is not a complete guide, but it should get you started. If you discover some new issues that you think would fit into this document, please write a post on the forum and we'll try to get it updated. Notice that porting GUI from ClanLib 1.0 to 2.0 is completely out of the scope of this overview, and won't be covered. 
 
==Code Design== 
If your old code creates objects as follows: 
<source lang="cpp"> 
CL_Sprite *mysprite = new CL_Sprite(...);
...
delete mysprite;
</source> 
consider using ClanLibs handle objects instead: 
<source lang="cpp"> 
CL_Sprite mysprite(...);
 
..or..
 
CL_Sprite mysprite;
mysprite = CL_Sprite(...);
</source> 
This will help prevent objects not being destroyed when exceptions are thrown, and you won't have to delete pointers manually. 
 
Most ClanLib's objects use shared pointers for the implementation: 
<source lang="cpp"> 
CL_Sprite mysprite(...);
CL_Sprite mysprite2 = mysprite;
</source> 
Now, mysprite and mysprite2 both relate to the same object. The overhead is only setting up a new shared pointer.
If you do require a real copy of the object, a few clanLib objects support the "clone" function: 
<source lang="cpp"> 
CL_Sprite mysprite3(gc);  // note CL_Sprite mysprite3; will not work, it requires a gc!
mysprite3.clone(mysprite2);
</source> 
 
==Graphic Contexts== 
 
Since ClanLib 2.0 directly supports multiple windows all graphic functions require a CL_GraphicContext to operate on. This is obtained from the display window. 
<source lang="cpp"> 
CL_GraphicContext gc = window.get_gc();
..
mysprite.draw(gc, 100, 200);
</source> 
 
This usually means that you should pass the graphic context to every drawing function. Note, passing by reference is faster than passing by object. 
<source lang="cpp"> 
void Player::draw(CL_GraphicContext &gc) 
{ 
   mysprite.draw(gc, 100, 200); 
}
</source> 
 
==CL_ClanApplication== 
 
ClanLib 1.0: 
<source lang="cpp"> 
class Application : public CL_ClanApplication
{
public:
	virtual int main(int argc, char **argv);
}
</source> 
 
ClanLib 2.0: 
<source lang="cpp"> 
class Application
{
	void int start(const std::vector<CL_String> &args)
	{
	...
	}
};
 
class Program
{
public:
	static int main(const std::vector<CL_String> &args)
	{
		CL_SetupCore setup_core;
 
		Application app;
		return app.start(args);
	}
};
CL_ClanApplication app(&Program::main);
</source> 
 
You don't have to use 2 classes like above, but it enforces CL_SetupCore is always called first before any other clanlib objects, and the destruction order is correct.

==Target Setup== 
 
ClanLib 1.0 
<source lang="cpp"> 
CL_SetupCore::init();
CL_SetupDisplay::init();
..
CL_SetupCore::deinit();
CL_SetupDisplay::deinit();
</source> 
 
ClanLib 2.0: 
<source lang="cpp"> 
CL_SetupCore setup_core;
CL_SetupDisplay setup_display;
</source> 
 
Core must be initialized before Display. Display must be initialized before GL (or other display targets). 
 
If you want to support multiple target targets, you can do the following: 
<source lang="cpp"> 
CL_SetupGL target_gl2;
CL_SetupGL1 target_gl1;
CL_SetupGDI target_gdi;
CL_SetupSDL target_sdl;
 
target_gdi.set_current();
</source> 
 
==Exceptions== 
 
ClanLib 1.0: 
<source lang="cpp"> 
catch (CL_Error err)
{
	std::cout << err.message.c_str() << std::endl;
}
</source> 
 
ClanLib 2.0: 
<source lang="cpp"> 
catch(CL_Exception &exception)
{
	CL_ConsoleWindow console("Console", 80, 160);
	CL_Console::write_line(exception.message);
	console.display_close_message();
}
</source> 
 
See the Basic2D example to display the call stack when an exception occurs. 
 
==Window Creation== 
 
Fullscreen mode on ClanLib 2.0 does not change the screen resolution, unlike ClanLib 1.0. It will only maximize to the current desktop resolution. 
 
If your ClanLib 1.0 window size is fixed (eg 800x600), the following option is ideal in most situations: 
<source lang="cpp"> 
CL_DisplayWindowDescription desc;
desc.set_title("mygame");
desc.set_size(CL_Size(800,600), true);
if(fullscreen)
{
	desc.set_fullscreen(true);
	desc.set_decorations(false);
}
else
{
	desc.set_allow_resize(true);
}
main_window = CL_DisplayWindow(desc);
</source> 
You can also scale the output to match the current resolution: 
<source lang="cpp"> 
CL_GraphicContext gc = main_window.get_gc();
CL_Mat4f matrix = CL_Mat4f::scale( (float) gc.get_width() / 800.0f, (float) gc.get_height() / 600.0f, 1.0f);
gc.set_modelview(matrix);
</source> 
 
==Clear, Keep Alive and Flip!== 
 
ClanLib 1.0: 
<source lang="cpp"> 
CL_Display::clear(CL_Color(0, 0, 0));
CL_System::keep_alive();
CL_Display::flip(x);
</source> 
ClanLib 2.0: 
<source lang="cpp"> 
gc.clear(CL_Colorf(0.0f, 0.0f, 0.0f));
CL_KeepAlive::process();
window.flip(x);
</source> 
 
==Surfaces== 
CL_Surface class no longer exist, but you find a close match in CL_Image. You also need to change resources: 
 
ClanLib 1.0: 
<source lang="cpp"> 
<surface name = "logo" file = "misc/logo.png"/>
</source> 
 
ClanLib 2.0: 
<source lang="cpp"> 
<image name = "logo"><image-file file = "misc/logo.png"/></image>
</source> 
 
==Keyboard== 
 
ClanLib 1.0: 
<source lang="cpp"> 
CL_Keyboard::get_keycode(key);
</source> 
 
ClanLib 2.0: 
<source lang="cpp"> 
CL_InputDevice keyboard = window->get_ic().get_keyboard();
...
keyboard.get_keycode(key);
</source> 
 
==File I/O== 
 
ClanLib 1.0: 
<source lang="cpp"> 
CL_InputSource_File input_file(options_file);
CL_OutputSource_File output_file(options_file);
 
input_file.tell();
input_file.size();
input_file.read_string();
</source> 
 
ClanLib 2.0: 
<source lang="cpp"> 
CL_File input_file(options_file);
CL_File output_file(options_file, CL_File::create_always, CL_File::access_write);
 
input_file.get_position();
input_file.get_size();
input_file.read_string_a();
</source> 
 
==Resource Loading From ZipArchive== 
 
ClanLib 1.0: 
 
<source lang="cpp"> 
CL_Zip_Archive zip(skin);
CL_ResourceManager gfx("menu_skins.xml", &zip, false);
</source> 
 
ClanLib 2.0: 
<source lang="cpp"> 
CL_VirtualFileSystem vfs(skin, true);
CL_VirtualDirectory vd(vfs, "./");
CL_ResourceManager gfx("menu_skins.xml", vd);
</source>


==ClanGUI== 
 
ClanGUI was completely rewritten in ClanLib, so unfortunately if you have alot of GUI code, it will require as rewrite as well. 

Read the forum post at http://www.rtsoft.com/forums/showthread.php?4623-ClanLib-2.3.4-questions for some explanations of the new styling system compared to ClanLib 1.0.
