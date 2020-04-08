#FullScreen
**ClanLib\Examples\Display\Basic2D\**

Пример демонстрирует вывод логотипа ClanLib, перемещение области отсечения и двух полупрозрачных прямоугольников.
![Screenshot](Basic2D1.png)

Пример состоит из двух исполняемых модулей:
* basic2d.cpp
* precomp.cpp (технический)

Перед изучением данного примера рекомендуется ознакомиться со следующими примерами:
* [HelloWorld](HelloWorld_Russian)

Далее подробно описывается только новая техника, специфичная для текущего примера, но исходный код приведён полностью.

## basic2d.h
Заголовочный файл небольшой
```c++
#pragma once

class Basic2D : public clan::Application
{
public:
	Basic2D();
	bool update() override;

private:
	void on_input_up(const clan::InputEvent &key);

private:
	bool quit = false;
	clan::SlotContainer sc;
	clan::DisplayWindow window;
	clan::Canvas canvas;
	clan::Image logo;
	clan::Font font;
	clan::GameTime game_time;
	float sin_count = 0.0f;
};
```
В классе объявлен конструктор, переопределена периодически вызывающаяся функция, обработчик клавиатуры и необходимые объекты и переменные.

## basic2d.cpp
В конструкторе сделана условная инициализация графической платформы для того, чтобы быть уверенным, что под Windows мы используем D3D как более быстродействующую.
```c++
#include "precomp.h"
#include "basic2d.h"

clan::ApplicationInstance<Basic2D> clanapp;

Basic2D::Basic2D()
{
#if defined(WIN32) && !defined(__MINGW32__)
	clan::D3DTarget::set_current();
#else
	clan::OpenGLTarget::set_current();
#endif

	// Set the window
	clan::DisplayWindowDescription desc;
	desc.set_title("ClanLib Basic2D Example");
	desc.set_size(clan::Sizef(640.0f, 480.0f), true);
	desc.set_allow_resize(true);

	window = clan::DisplayWindow(desc);
	canvas = clan::Canvas(window);

	// Connect the Window close event
	sc.connect(window.sig_window_close(), [&](){quit = true; });

	// Connect a keyboard handler to on_key_up()
	sc.connect(window.get_keyboard().sig_key_up(), clan::bind_member(this, &Basic2D::on_input_up));

	// Load a sprite from a png-file
	logo = clan::Image(canvas, "Resources/logo.png");
	font = clan::Font("tahoma", 24);

	game_time.reset();
}
```
В нём, после инициализации графической платформы создаётся главное окно и назначаются обработчики событий на завершение работы и нажатия клавиш. Также загружается картинка с логотипом ClanLib, создаётся инструмент для вывода текста.
Объект `clan::GameTime game_time` будет использоваться при определении положения перемещающихся объектов в зависимости от прошедшего времени.

Регулярно вызываемая функция.
```c++
bool Basic2D::update()
{
	game_time.update();

	// Update the moving elements
	sin_count += 4.0f * game_time.get_time_elapsed();

	// Clear the display in a dark blue nuance
	canvas.clear(clan::Colorf(0.0f, 0.0f, 0.2f));

	// Show the logo image.
	clan::Sizef canvas_size = canvas.get_size();
	logo.draw(canvas, canvas_size.width - logo.get_width(), canvas_size.height - logo.get_height());

	std::string text("Welcome to the ClanLib SDK");
	clan::Sizef text_size = font.measure_text(canvas, text).bbox_size;
	canvas.draw_line(0, 32, (float)canvas_size.width, 32, clan::Colorf(0.5f, 0.0f, 0.0f));
	font.draw_text(canvas, ((canvas.get_width() - text_size.width) / 2), 32, text, clan::Colorf::white);

	// Draw moving lines
	float ypos = sin(sin_count)*60.0f + 120.0f;
	canvas.draw_line(0, ypos - 1.0f, (float)canvas_size.width, ypos - 1.0f, clan::Colorf(0.5f, 0.0f, 0.0f));
	canvas.draw_line(0, ypos + 198.0f, (float)canvas_size.width, ypos + 198.0f, clan::Colorf(0.5f, 0.0f, 0.0f));

	// Add a clipping rect
	canvas.push_cliprect(clan::Rectf(0, ypos, canvas_size.width, ypos + 198.0f));

	// Draw a rectangle in the center of the screen
	// going from (240, 140) -> (440, 340) _not_ including the 
	// pixels in the right-most column and bottom-most row (440, 340)
	canvas.fill_rect(clan::Rectf(240.0f, 140.0f, 440.0f, 340.0f), clan::Colorf::white);

	// Frame the rectangle with red lines
	canvas.draw_box(240.0f, 140.0f, 440.0f, 340.0f, clan::Colorf(1.0f, 0.0f, 0.0f));

	// Show a few alpha-blending moving rectangles that moves in circles
	float x = cos(sin_count)*120.0f;
	float y = sin(sin_count)*120.0f;
	canvas.fill_rect(clan::Rectf(320.0f + x - 30.0f, 240.0f + y - 30.0f, clan::Sizef(30.0f, 30.0f)), clan::Colorf(0.0f, 1.0f, 0.0, 0.5f));
	x = cos(sin_count + clan::PI)*120.0f;
	y = sin(sin_count + clan::PI)*120.0f;
	canvas.fill_rect(clan::Rectf(320.0f + x - 30.0f, 240 + y - 30.0f, clan::Sizef(30.0f, 30.0f)), clan::Colorf(1.0f, 1.0f, 0.0, 0.5f));

	canvas.pop_cliprect();

	window.flip(1);

	return !quit;
}
```
Код функции достаточно самоочевиден:
* Вызовом `game_time.update();` обновляется счётчик времени и инициализируется переменная `sin_count`, используемая для нахождения позиции перемещающихся объектов.
* Очищается главное окно путём заливки его тёмно-синим цветом фона `canvas.clear(clan::Colorf(0.0f, 0.0f, 0.2f));`.
* Определяется текущий размер главного окна и в правом нижнем углу отображается логотип путём вызова `logo.draw()`.
* Вычисляется размер под приветственную надпись, после чего в верхней части окна отображается горизонтальная линия и текст.
* Вычисляется Y-координата, зависящая от времени, и вызовом `canvas.draw_line()` выводятся две горизонтальные параллельные линии на расстоянии 198 точек друг от друга.
* Вызовом `canvas.push_cliprect()` назначается область отсечения, совпадающая с прямоугольником, образованным только что отрисованными линиями.
* По центру экрана выводится белый прямоугольник `canvas.fill_rect()` в рамке красного цвета `canvas.draw_box()`.
* Вычисляются координаты для двух прямоугольников, перемещающихся по кругу, после чего они отрисовываются с полупрозрачным цветом. За прозрачность отвечает альфа-канал цвета `clan::Colorf(0.0f, 1.0f, 0.0, 0.5f)`, в котором значение 0.5 и означает полупрозрачность. Значение 0 означает полную прозрачность и объект становится невидимым, а значение 1 означает непрозрачный цвет.
* В заключение `canvas.pop_cliprect();` отменяет предыдущую область отсечения, `window.flip(1);` делает видимым на экране произведённые манипуляции на канве главного окна и функция возвращает флаг выхода.
Как видно из работы примера, после задания области отсечения на экран попадают только те части объектов, которые находятся внутри неё. Если вызов `canvas.push_cliprect()` переместить в начало функции, то будут отсекаться и приветственная надпись и логотип.

Далее следует обработчик событий клавиатуры.
```c++
// A key was pressed
void Basic2D::on_input_up(const clan::InputEvent &key)
{
	if(key.id == clan::keycode_escape)
	{
		quit = true;
	}
}
```
Обработчик можно было описать сразу в конструкторе в виде лямбда-функции, но для удобства его дополнения код вынесен в полноценный метод.

Текущий пример демонстрирует отображение картинки из файла, управление областью отсечения и отрисовку полупрозрачных объектов.

**Успехов!**