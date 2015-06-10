#HelloWorld
**ClanLib\Examples\Display\FullScreen\**

Пример демонстрирует переключение в полноэкранный и возврат в оконный режим, а также перемещение спрайтов по кругу.
![Screenshot](http://i.imgur.com/ANUh7L0.png)

Пример состоит из двух исполняемых модулей:
* fullscreen.cpp
* precomp.cpp (технический)

Перед изучением данного примера рекомендуется ознакомиться со следующими примерами:
* [HelloWorld](HelloWorld_Russian)
* [TextureView](TextureView_Russian)
* [HSVSprite](HSVSprite_Russian) - необязательно для понимания.

Далее описывается только новая техника, специфичная для текущего примера.

## fullscreen.h
В заголовочном файле появляется функция `void create_window()` и два флага: `fullscreen_requested, is_fullscreen`
```c++
class FullScreen : public clan::Application
{
public:
	FullScreen();
	bool update() override;

private:
	void on_input_down(const InputEvent &key);
	void on_window_close();
	void create_window();

private:
	DisplayWindow window;
	SlotContainer sc;
	Canvas canvas;
	bool quit = false;
	bool fullscreen_requested = false;
	bool is_fullscreen = false;

	Sprite spr_logo;
	Sprite spr_background;
	float sin_count = 0.0f;
	clan::Font font;

	GameTime game_time;

};
```
Назначение остальных элементов должно быть понятно из ранее изученных примеров.

## fullscreen.cpp
Конструктор довольно коротенький
```c++
FullScreen::FullScreen()
{
	// We support all display targets, in order listed here
	clan::D3DTarget::enable();
	clan::OpenGLTarget::enable();

	create_window();

	spr_logo = Sprite(canvas, "../Basic2D/Resources/logo.png");
	spr_background = Sprite(canvas, "../../Display/Path/Resources/lobby_background2.png");

	font = clan::Font("tahoma", 24);
	game_time.reset();
}
```
В нём, помимо инициализации графической платформы, вместо привычных операций по инициализации окна содержится вызов 'create_window()', а также создаются два спрайта, которые после будут двигаться по-кругу.

Регулярно вызываемая функция.
```c++
bool FullScreen::update()
{

	const float virtual_screen_width = 800.0f;
	const float virtual_screen_height = 600.0f;
	game_time.update();

	// Check for fullscreen switch
	if (fullscreen_requested != is_fullscreen)
	{
		is_fullscreen = fullscreen_requested;
		create_window();
	}

	if (window.get_gc() != canvas.get_gc()) 
	{
		canvas = Canvas(window); // Always get the graphic context, the window may have been recreated
	}
```
Константы `virtual_screen_width` и `virtual_screen_height` задают размер окна, подразумеваемого нашей программой (виртуальный экран), то есть под который определён исходный размер текста и спрайтов.
Каждый раз проверяем, не изменилось ли состояние "полноэкранный/оконный режим" и, при необходимости, пересоздаём окно.

Остаток функции содержит код для отрисовки содержимого окна.
```c++

	canvas.clear(Colorf(0.0f,0.0f,0.2f));

	int font_size = 28;
	font_size *= canvas.get_width() / virtual_screen_width;
	font.set_height(font_size);
	canvas.set_transform(Mat4f::identity());
	if (is_fullscreen)
	{
		font.draw_text(canvas, 16, font_size, "Full Screen Mode. Press 'F' to switch to resizable window.");
	}
	else
	{
		font.draw_text(canvas, 16, font_size, "Resizable Window. Press 'F' to switch to full screen mode.");
	}

	// Scale the drawing to the screen to a virtual screen size
	Mat4f matrix = Mat4f::scale( (float) canvas.get_width() / virtual_screen_width, (float) canvas.get_height() /virtual_screen_height, 1.0f);
	canvas.set_transform(matrix);

	spr_logo.draw(canvas, virtual_screen_width-spr_logo.get_width(), virtual_screen_height-spr_logo.get_height());

	spr_background.set_scale(0.5f, 0.5f);
	spr_background.draw(canvas, 100, 100);

	// Show a few alpha-blending moving rectangles that moves in circles
	float x = cos(sin_count)*120.0f;
	float y = sin(sin_count)*120.0f;
	sin_count += 2.0f * game_time.get_time_elapsed();
	canvas.fill_rect(Rectf( 320.0f + x -30.0f, 300.0f + y -30.0f, Sizef(60.0f, 60.0f)), Colorf(0.0f, 1.0f, 0.0, 0.5f));
	x = cos(sin_count+3.14159f)*120.0f;
	y = sin(sin_count+3.14159f)*120.0f;
	canvas.fill_rect(Rectf( 320.0f + x -30.0f, 300 + y -30.0f, Sizef(60.0f, 60.0f)), Colorf(1.0f, 1.0f, 0.0, 0.5f));

	window.flip(1);

	return !quit;
}
```
При отрисовке текст и спрайты масштабируются под реальный размер окна относительно исходного (виртуального), заданного через `virtual_screen_width` и `virtual_screen_height`.

Далее следуют стандартные обработчики событий.
```c++
// A key was pressed
void FullScreen::on_input_down(const InputEvent &key)
{
	if(key.id == keycode_escape)
	{
		quit = true;
	}

	if ((key.str == "f") ||  (key.str == "F"))
	{
		fullscreen_requested = !fullscreen_requested;
	}
}

// The window was closed
void FullScreen::on_window_close()
{
	quit = true;
}
```

И в заключение функция со знакомыми по предыдущим примерам операциями инициализации окна, но сейчас с учётом флага полноэкранности режима.
```c++
void FullScreen::create_window()
{
	DisplayWindowDescription window_description;
	window_description.set_title("ClanLib FullScreen Example");
	window_description.set_size(Size(700, 600), true);

	if (is_fullscreen)
	{
		window_description.set_fullscreen(true);
		window_description.show_caption(false);
	}
	else
	{
		window_description.set_allow_resize(true);
	}

	window = DisplayWindow(window_description);

	sc.connect(window.sig_window_close(), clan::bind_member(this, &FullScreen::on_window_close));
	sc.connect(window.get_ic().get_keyboard().sig_key_down(), clan::bind_member(this, &FullScreen::on_input_down));
	canvas = Canvas(window);
}
```
В этой функции задаём атрибут для полноэкранного режима или для оконного с изменяемым размером. При полноэкранном режиме прячем заголовок.

Текущий пример демонстрирует механизм переключения из оконного в полноэкранный режим и обратно.

**Успехов!**