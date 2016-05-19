#Input
**ClanLib\Examples\Input\Input\**

Пример демонстрирует работу с клавиатурой, мышью и игровыми устройствами ввода, а также демонстрирует технику работы с отрисовкой произвольного количества "пуль", которые создаются при нажатии пользователем на клавишу и двигаются по траектории, зависящей от положения указателя мыши.
![Screenshot](Input1.png)

Пример состоит из трёх исполняемых модулей:
* app.cpp
* text_shooter.cpp
* precomp.cpp

Перед изучением данного примера рекомендуется ознакомиться со следующими примерами:
* [HelloWorld](HelloWorld_Russian)

Далее подробно описывается только новая техника, специфичная для текущего примера, но исходный код приведён полностью.

## app.h
Заголовок основного модуля программы.

Файл заголовка модуля содержит декларацию класса, произведённого от clan::Application.
```c++
#pragma once

#include "text_shooter.h"
#include <list>

class App : public clan::Application
{
public:
	App();
	bool update() override;

private:
	void on_input_down(const InputEvent &key);
	void on_mouse_down(const InputEvent &key);
	void on_controller_down(const InputEvent &key, int controller_number);
	void on_window_close();

	void create_shooter( const InputEvent &key, const std::string &str, bool use_red, bool use_green, bool use_blue);
	void draw_text_shooter(Canvas &canvas);

	void draw_keyboard_state(Canvas &canvas, int yoffset);
	void draw_mouse_state(Canvas &canvas, int yoffset);
	void draw_controller_state(Canvas &canvas, InputDevice controller, int controller_number, int yoffset);

private:
	bool quit = false;

	DisplayWindow window;
	SlotContainer sc;

	Font vector_font;
	clan::Font font;
	
	std::list<TextShooter> text_shooter;

	Canvas canvas;
};
```
В заголовочном файле объявляется конструктор и функция главного цикла, 4 обработчика событий, функции для добавления и отрисовки "пули", 3 функции для отрисовки состояния устройств ввода. Кроме методов объявляются флаг для прерывания работы, главное окно, контейнер для хранения обработчиков событий, 2 шрифта, контейнер для "пуль" и канву.


## app.cpp
### Конструктор
В начале модуля выделяется память под экземпляр главного модуля программы и приводится код конструктора.
```c++
#include "precomp.h"
#include "app.h"

clan::ApplicationInstance<App> clanapp;

App::App()
{
#if defined(WIN32) && !defined(__MINGW32__)
	clan::D3DTarget::set_current();
#else
	clan::OpenGLTarget::set_current();
#endif


	// Setup the window
	DisplayWindowDescription win_desc;
	win_desc.set_allow_resize(true);
	win_desc.set_title("Input Example");
	win_desc.set_size(Size( 1000, 700 ), false);
	window = DisplayWindow(win_desc);
```
В конструкторе сделана условная инициализация графической платформы для того, чтобы быть уверенным, что под Windows мы используем D3D как более быстродействующую.

Далее назначаются обработчики событий о закрытии главного окна и о событиях от клавиатуры, мыши и игровых контроллеров.
```c++
	// Connect the slots that we require
	sc.connect(window.sig_window_close(), this, &App::on_window_close);
	sc.connect(window.get_keyboard().sig_key_down(), this, &App::on_input_down);
	sc.connect(window.get_mouse().sig_key_down(), this, &App::on_mouse_down);
	sc.connect(window.get_mouse().sig_key_dblclk(), this, &App::on_mouse_down);

	auto &controllers = window.get_game_controllers();
	int id = 0;
	for (auto &elem : controllers)
	{
		sc.connect(elem.sig_key_down(), [=](const clan::InputEvent &input_event) {on_controller_down(input_event, id); });
		id++;
	}

	canvas = Canvas(window);

	font = clan::Font("tahoma", 16);
	clan::FontDescription font_desc;
	font_desc.set_height(256);
	vector_font = Font(font_desc, "../../Display_Text/Font/Resources/bitstream_vera_sans/VeraBd.ttf");
}
```    
После обработчиков событий инициализируются остальные переменные и конструктор на этом заканчивается.

### Обновление экрана
Регулярно вызываемая функция в главном цикле
```c++
bool App::update()
{
	canvas.fill_rect(Rect(0, 0, canvas.get_width(), canvas.get_height() / 2), Gradient(Colorf(0.2f, 0.2f, 0.8f, 1.0f), Colorf(0.0f, 0.0f, 0.2f, 1.0f)));
	canvas.fill_rect(Rect(0, canvas.get_height()/2, canvas.get_width(), canvas.get_height()), Gradient(Colorf(0.0f, 0.0f, 0.2f, 1.0f), Colorf(0.2f, 0.2f, 0.8f, 1.0f)));

	font.draw_text(canvas, 8, 20, "Press any key, mouse button or controller button to fire text. Use mouse to control direction.");

	int yoffset = canvas.get_height() - 20;
	const int y_gap = 20;

	// Draw Keyboard Information
	draw_keyboard_state(canvas, yoffset);
	yoffset -= y_gap;

	// Draw Mouse Information
	draw_mouse_state(canvas, yoffset);
	yoffset -= y_gap;
	
	// Draw Controllers Information
	auto &controllers = window.get_game_controllers();
	int id = 0;
	for (auto &elem : controllers)
	{
		draw_controller_state(canvas, elem, id, yoffset);
		yoffset -= y_gap;
		id++;
	}

	draw_text_shooter(canvas);

	window.flip(1);

	return !quit;
}```
Первым делом очищается окно путём заливки двумя зеркальными градиентами, выводится информационная надпись в вехней части окна. Далее определяется координата строки для вывода текста в нижней части окна, печатается состояние клавиатуры, мыши и игровых контроллеров. В завершение вызывается функция для отрисовки "пуль", после чего выполняется обновление экрана и функция завершается.

Функция для отрисовки "пуль" определена следующим способом
```c++
void App::draw_text_shooter(Canvas &canvas)
{
	uint64_t current_time = System::get_time();

	std::list<TextShooter>::iterator it;
	for (it = text_shooter.begin(); it != text_shooter.end();)
	{
		if (it->draw(canvas, current_time))
		{
			++it;
		}
		else
		{
			it = text_shooter.erase(it);
		}
	}
}
```
Перебираются все элементы контейнера `text_shooter` и для каждого вызывается метод `draw()`, и если он вернул ложь, то это означает, что "пуля" закончила свой жизненный цикл и её необходимо удалить из контейнера.

### Обработчики событий
Обработчики событий, кроме события закрытия главного окна, вызывают функцию для создания "пули" `create_shooter()` с разными параметрами
```c++
void App::on_input_down(const InputEvent &key)
{
	if(key.id == keycode_escape)
	{
		quit = true;
	}
	else
	{
		create_shooter(key, key.str, true, false, false);
	}
}

void App::on_mouse_down(const InputEvent &key)
{
	const char *str="Unknown";
	switch (key.id)
	{
		case mouse_left:
			str="Left";
			break;
		case mouse_right:
			str="Right";
			break;
		case mouse_middle:
			str="Middle";
			break;
		case mouse_wheel_up:
			str="Up";
			break;
		case mouse_wheel_down:
			str="Down";
			break;
		case mouse_xbutton1:
			str="Button 1";
			break;
		case mouse_xbutton2:
			str="Button 2";
			break;
		default:
			break;
	}
	create_shooter(key, str, false, true, false);
}

void App::on_controller_down(const InputEvent &key, int controller_number)
{
	std::string str(string_format("J%1 B%2", controller_number, key.id));
	create_shooter(key, str, true, true, false);
}
void App::on_window_close()
{
	quit = true;
}

```
Константы для разных типов событий перечислены в Include\ClanLib\Display\Window\input_code.h 


### Создание "пули"
```c++
void App::create_shooter( const InputEvent &key, const std::string &str, bool use_red, bool use_green, bool use_blue)
{
	// Set the firing line
	Vec3f vector(0.0f, 0.0f, 20.0f);
	float width = (float) canvas.get_width();
	float height = (float) canvas.get_height();

	vector.x = ((key.mouse_pos.x - width/2)* 10.0f) / width;
	vector.y = -((key.mouse_pos.y - height/2) * 10.0f) / height;

	// Create the text offset
	TextShooter shooter(vector_font, str);
	shooter.set_start_time(System::get_time());
	shooter.set_duration(2 * 1000);
	shooter.set_initial_white_time(1000);
	shooter.set_end_fade_time(1000);
	shooter.set_start_position(Vec3f(0.0f, 0.0f, 0.2f));
	shooter.set_end_position(vector);
	shooter.set_color_component(use_red, use_green, use_blue);
	text_shooter.push_back(shooter);
}

```
В функцию передаётся также объект события `const InputEvent &key` для получения информации о местонахождении указателя мыши в момент события. Именно в момент события, а не в момент выполнения текущего кода. Далее создаётся объект `TextShooter shooter` и после передачи ему необходимой информации помещается в контейнер `text_shooter`. Дальнейшая работа с "пулей", состоящей из текста нужного цвета осуществляется в модуле text_shooter.cpp. Также следует отметить, что помимо координат X и Y задаются стартовое и конечное значение для элемента Z структуры `Vec3f vector`, которое используется для масштаба, то есть для изменения размера "пули" в процессе её полёта.


### Отрисовка состояния
Последними в коде главного модуля остаются три функции, отрисовывающие в указанном месте строки текста с информацией о состоянии клавиатуры, мыши и игровых контроллеров.
```c++
void App::draw_keyboard_state(Canvas &canvas, int yoffset)
{
	InputDevice &keyboard = window.get_keyboard();

	std::string text(string_format("Keyboard : %1 : %2 is %3", 
		keyboard.get_name(),
		keyboard.get_key_name(keycode_space),
		keyboard.get_keycode(keycode_space) ? "Pressed" : "Released"));

	font.draw_text(canvas, 8, yoffset, text);
}

void App::draw_mouse_state(Canvas &canvas, int yoffset)
{
	InputDevice &mouse = window.get_mouse();

	std::string text(string_format("Mouse : %1 : ", 
		mouse.get_name() ));

	text = text + string_format("Left %1 : ", 
		mouse.get_keycode(mouse_left) ? "Pressed" : "Released" );

	text = text + string_format("Middle %1 : ", 
		mouse.get_keycode(mouse_middle) ? "Pressed" : "Released" );

	text = text + string_format("Right %1 : ", 
		mouse.get_keycode(mouse_right) ? "Pressed" : "Released" );

	Pointf position = mouse.get_position();
	text = text + string_format("Position (%1,%2)", 
		 position.x, position.y);

	font.draw_text(canvas, 8, yoffset, text);
}

void App::draw_controller_state(Canvas &canvas, InputDevice controller, int controller_number, int yoffset)
{
	std::string text(string_format("Controller (%1) : %2 : ",
		controller_number,
		controller.get_name() ));

	std::vector<int> axis_ids = controller.get_axis_ids();
	int num_axis = axis_ids.size();
	text = text + string_format("%1 Axis (", 
		num_axis );

	for (int axis_count = 0; axis_count < num_axis; axis_count++)
	{
		// Only display the maximum of 4 axis
		if (axis_count == 4)
		{
			text = text + ", ...";
			break;
		}

		text = text + string_format("%1 %2", 
			axis_count ? ", " : "",
			controller.get_axis(axis_ids[axis_count]) );
	}

	int num_buttons = controller.get_button_count();
	text = text + string_format(") : %1 Buttons ", num_buttons);

	for (int button_count = 0; button_count < num_buttons; button_count++)
	{
		text = text + string_format("%1", controller.get_keycode(button_count) ? "X" : "-" );
	}

	font.draw_text(canvas, 8, yoffset, text);
}
```


## text_shooter.h
Объект, осуществлющий отрисовку "пули", объявлен следующим образом
```c++
class TextShooter
{
public:
	TextShooter(Font &new_vector_font, const std::string &new_text);

	void set_start_position(const Vec3f &new_start_position);
	void set_end_position(const Vec3f &new_end_position);
	void set_duration(int new_duration);
	void set_start_time( uint64_t new_start_time);
	void set_end_fade_time(int new_end_fade_time);
	void set_initial_white_time(int new_initial_white_time);
	void set_color_component(bool new_red, bool new_green, bool new_blue);

	// Returns false when the text has reached the destination position
	bool draw(Canvas &canvas, uint64_t current_time);

private:
	Font vector_font;
	std::string text;

	Vec3f start_position;
	Vec3f end_position;
	int duration;
	uint64_t start_time;

	float end_fade_time;
	float initial_white_time;

	bool use_red_component;
	bool use_green_component;
	bool use_blue_component;
};
```
В публичной секции объявлены конструктор, 7 методов для изменения значений полей и функция отрисовки, которая вызывается каждый раз из основного модуля для каждого экземпляра данного класса.

## text_shooter.cpp
Код начинается с определения конструктора и методов для доступа к приватным полям.
```c++
#include "precomp.h"
#include "text_shooter.h"

TextShooter::TextShooter(Font &new_vector_font, const std::string &new_text) : vector_font(new_vector_font), text(new_text)
{
	duration = 2 * 1000;
	start_time = 0;
	end_fade_time = 1000.0f;
	initial_white_time = 1000.0f;
	use_red_component = false;
	use_green_component = false;
	use_blue_component = false;
}

void TextShooter::set_start_position(const Vec3f &new_start_position)
{
	start_position = new_start_position;
}

void TextShooter::set_end_position(const Vec3f &new_end_position)
{
	end_position = new_end_position;
}

void TextShooter::set_duration(int new_duration)
{
	duration = new_duration;
}

void TextShooter::set_start_time(uint64_t new_start_time)
{
	start_time = new_start_time;
}

void TextShooter::set_end_fade_time(int new_end_fade_time)
{
	end_fade_time = (float) new_end_fade_time;
}

void TextShooter::set_initial_white_time(int new_initial_white_time)
{
	initial_white_time = (float) new_initial_white_time;
}

void TextShooter::set_color_component(bool new_red, bool new_green, bool new_blue)
{
	use_red_component = new_red;
	use_green_component = new_green;
	use_blue_component = new_blue;
}
```
Возможно в данном примере стоило бы поместить передачу начальных значений полей сразу в конструктор, но это сделало бы его громоздким. Плюс при таком построении есть возможность пренебречь русской народной поговоркой о том, что "коней на переправе не меняют" и менять поля в середине процесса для создания неожиданных эффектов.

Последняя функция из модуля text_shooter.cpp должна вычислить актуальную позицию "пули" и отрисовать её.

```c++
bool TextShooter::draw(Canvas &canvas, uint64_t current_time)
{
	int time_delta = current_time - start_time;
	if (time_delta < 0)	// Not on screen
		return true;

	if (time_delta >= duration)	// Reached destination
		return false;
```
Функция начинается с проверки этапа жизненного цикла "пули" - если время истекло, то функция возвращает ложь, что приведёт к удалению "пули". Как видно из кода, можно создавать "пули" с отложенным временем старта.

Далее вычисляется позиция "пули" от стартовой точки до финальной пропорционально прошедшему времени и яркость цвета.
```c++
	Vec3f current_position;

	// Get position
	current_position.x = start_position.x + (((end_position.x - start_position.x) * time_delta) / duration);
	current_position.y = start_position.y + (((end_position.y - start_position.y) * time_delta) / duration);
	current_position.z = start_position.z + (((end_position.z - start_position.z) * time_delta) / duration);

	// Get fade towards end
	float font_alpha = (float) (duration  - time_delta);
	font_alpha /= end_fade_time;
	if (font_alpha > 1.0f) font_alpha = 1.0f;

	// Get initial white colour setting
	float font_white = (float) time_delta;
	font_white /= initial_white_time;
	if (font_white > 1.0f) font_white = 1.0f;
	font_white = 1.0f - font_white;

	// Calculate color
	Colorf font_color;
	if (use_red_component)
	{
		font_color.r = 1.0f;
	}
	else
	{
		font_color.r = font_white;
	}

	if (use_green_component)
	{
		font_color.g = 1.0f;
	}
	else
	{
		font_color.g = font_white;
	}

	if (use_blue_component)
	{
		font_color.b = 1.0f;
	}
	else
	{
		font_color.b = font_white;
	}

	font_color.a = font_alpha;
```
На технике управления цветом при помощи параметров `initial_white_time` и `end_fade_time` стоит остановиться подробнее. 

Переменная `font_alpha` вместе с параметром `end_fade_time` управляет альфа-каналом цвета "пули", то есть её прозрачностью, а именно создаётся эффект затухания к концу жизненного цикла. Его значение определяет, за какой период времени "пуля" должна погаснуть, причём гаснуть она должна в конце жизненного цикла, таким образом, результат зависит также и от общего времени жизни "пули" `duration`. В примере `duration` = 2 секунды, `end_fade_time` = 1 секунду, соответственно первую секунду пуля летит как есть, а начиная со второй она начинает гаснуть и к концу второй секунды гаснет полностью. Если задать `end_fade_time` = 4 секунды, то пуля появится уже наполовину погашенной, чтобы успеть полностью погаснуть за 2 секунды отведённого ей времени существования. В продемонстрированном примере весь этот алгоритм реализуется всего тремя строками текста, что демонстрирует высокий уровень программирования.

Переменная `font_white` вместе с параметром `initial_white_time` задаёт, как быстро цвет "пули" от белого окрасится до заданного. А точнее, за какое время необходимо полностью отключить все незаданные компоненты цвета. В начальный момент времени все "пули" появляются белыми. В примере для события от мыши `initial_white_time` = 1 секунду, и это означает, что через 1 секунду "пуля" станет только зелёного цвета. Если задать `initial_white_time` очень маленьким, например, 1 миллисекунду, то "пуля" практически сразу будет появляться заданным (для мыши - зелёным) цветом. А если большим, например 4000 миллисекунд, то при жизни "пули" в 2000 миллисекунд она успеет позеленеть лишь чуть-чуть. На практике если параметр `initial_white_time` превышает `duration` в пять и более раз, то визуально пуля остаётся белой до конца. Иначе говоря, значение `initial_white_time` определяет, насколько быстро "пуля" выцветает из белого до заданного цвета.

Напоследок остаётся лишь отобразить на экране "пулю", то есть строку с текстом.

```c++
	// Draw the text
	current_position.x = ((current_position.x + 1.0f)  * canvas.get_width()) / 2.0f;
	current_position.y = canvas.get_height() - ((current_position.y + 1.0f)  * canvas.get_height()) / 2.0f;

	canvas.set_transform(clan::Mat4f::translate(current_position.x, current_position.y, 0.0f) * clan::Mat4f::scale(1.0f/current_position.z, 1.0f/current_position.z, 1.0f/current_position.z));

	Sizef text_size = vector_font.measure_text(canvas, text).bbox_size;

	clan::Brush brush = clan::Brush::solid(font_color);
	vector_font.draw_text(canvas, clan::Pointf(-text_size.width/2, text_size.height/4), text, font_color);
	canvas.set_transform(clan::Mat4f::identity());

	return true;
}
```
Стоит пояснить, что происходит в третьей строчке кода по шагам:
* `clan::Mat4f::scale()` создаёт массив значений, обратный к текущему масштабу
* `clan::Mat4f::translate()` создаёт массив на основе передаваемых координат
* массивы перемножаются между собой, то есть по факту координаты X и Y делятся на масштаб из Z
* результат передаётся в функцию `canvas.set_transform()`, которая далее применяет полученный массив для трансформации координат при вызове функций рисования.
Затем вызывается `vector_font.draw_text()` для отрисовки текста таким образом, чтобы его геометрический центр пришёлся на точку с координатами 0, 0. Но с учётом ранее трансформированных координат "пуля" появляется в нужном месте. Вызов `canvas.set_transform(clan::Mat4f::identity());` восстанавливает систему координат канвы в исходном виде, без трансформаций.


На этом код программы завершён.


**Успехов!**