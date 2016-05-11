**ClanLib\Examples\UI\TextureView\**

Пример демонстрирует, в дополнение к [HelloWorld](HelloWorld_Russian), организацию правильной структуры программы.

![TextureView_Example](http://i.imgur.com/7UlPfUu.png)

Структура примера аналогична [HelloWorld](HelloWorld_Russian), собственно код примера содержится в модуле gui.

# GUI.h
В декларации класса появились объекты новых типов - `clan::Canvas`, `clan::Font`, `clan::GameTime`, `clan::Image` и `clan::BlendState`.
```c++
#pragma once

class GUI : public clan::Application
{
public:
	GUI();
	bool update() override;

private:
	void on_input_up(const clan::InputEvent &key);

private:
	clan::DisplayWindow window;
	clan::Canvas canvas;
	clan::Canvas gui_canvas;
	clan::Font font;
	clan::GameTime game_time;
	bool quit = false;
	clan::UIThread ui_thread;
	std::shared_ptr<clan::TextureWindow> ui_window;
	clan::SlotContainer sc;
	clan::Image gui_image;
	std::shared_ptr<clan::LabelView> label;
	clan::BlendState premultiply_src_blend;

};
```
`clan::Canvas` - полотно, оно же канва, предназначено для рисования на нём. Если в [HelloWorld](HelloWorld_Russian) в окне размещались готовые объекты и библиотека сама заботилась об их отрисовке, то в данном примере демонстрируется более гибкий подход. Полотно можно рассматривать как лист бумаги, к которому будут последовательно применятся разные инструменты - карандаши и кисти.

# GUI.cpp
Модуль начинается с традиционного объявления экземпляра класса и конструктора.
```c++
clan::ApplicationInstance<GUI> clanapp;

GUI::GUI()
{
	//clan::D3DTarget::set_current();
	clan::OpenGLTarget::set_current();

	// Set the window
	clan::DisplayWindowDescription desc;
	desc.set_title("ClanLib TextureWindow GUI Example");
	desc.set_size(clan::Size(640, 640), true);
	desc.set_allow_resize(true);

	window = clan::DisplayWindow(desc);
	canvas = clan::Canvas(window);
```
Конструктор начинается с инициализации графического API. В данном примере отображается частота обновления окна как мера быстродействия (FPS) и можно поиграть с выбором API. На среднем компьютере под управлением MS Windows использование `clan::D3DTarget` даёт 2600 FPS, а `clan::OpenGLTarget` только 1300.
В конструкторе после создания окна создаётся полотно для этого окна. Далее во избежание загромождения описания сосредоточимся только на новых элементах данного примера в отличие от HelloWorld.

## События от клавиатуры
Для получения событий от клавиатуры в конструкторе имеется следующая строка
```c++
	// Connect a keyboard handler to on_key_up()
	sc.connect(window.get_keyboard().sig_key_up(), clan::bind_member(this, &GUI::on_input_up));
```
Сначала у окна получаем ссылку на клавиатуру по-умолчанию и для неё назначаем обработчик события на отпускание клавиши.

События от клавиатуры операционная система формирует в следующем порядке. Когда пользователь нажимает на клавишу, программе, имеющей фокус ввода, посылается событие, что клавиша нажата. Затем, если пользователь продолжает держать клавишу нажатой, операционная система начинает повторять рассылку событий о нажатии клавиши. И лишь когда пользователь отпускает клавишу, создаётся событие о том, что клавиша отпущена. Таким образом, одному "отпусканию" клавиши может предшествовать много "нажатий" и какой событие использовать определяется логикой программы.

В текущем примере в качестве обработчика на отпускание клавиши назначается функция класса-примера
```c++
// A key was pressed
void GUI::on_input_up(const clan::InputEvent &key)
{
	if(key.id == clan::keycode_escape)
	{
		quit = true;
	}
}
```
В данном обработчике проверяется код отпущенной клавиши и если это была ESC, то устанавливается флаг завершения программы.

Функция `bind_member` является шаблоном и определена в библиотеке следующим образом
```c++
	template<class R, class T, class... Args>
	std::function<R(Args...)> bind_member(T* instance, R(T::*method)(Args...)) { return [=](Args && ... args) -> R { return (instance->*method)(std::forward<Args>(args)...); }; }
```

## Продолжение инициализации
Вернёмся в конструктор. После задания событий инициализируется объект шрифт (фонт).
```c++
	font = clan::Font("tahoma", 24);
```
У многих элементов управления можно задать шрифт в качестве свойства для определения начертания символов. В данном случае создаётся не свойство, а инструмент для вывода текста, который будет использован позднее, за пределами конструктора.

Создаются объекты для отрисовки пользовательского интерфейса - того, что находится в квадрате в левом верхнем углу.
```c++
	clan::Texture2D gui_texture = clan::Texture2D(canvas, (int)std::round(512 * canvas.get_pixel_ratio()), (int)std::round(512 * canvas.get_pixel_ratio()));
	gui_texture.set_pixel_ratio(canvas.get_pixel_ratio());
	gui_image = clan::Image(gui_texture, gui_texture.get_size());
	clan::FrameBuffer gui_framebuffer = clan::FrameBuffer(canvas);
	gui_framebuffer.attach_color(0, gui_texture);
	//gui_canvas = clan::Canvas(canvas);//, gui_framebuffer);
	gui_canvas = clan::Canvas(canvas, gui_framebuffer);
```
Сначала создаётся текстура - объект компьютерной графики, отвечающий за внешний вид какой-либо поверхности. Текстура "приклеивается" к поверхности, которая сама является частью какого-либо объекта, и при совершении трансформаций над объектом (повороты, масштабирование) картинка, выдаваемая текстурой, также правильно трансформируется без участия программиста.

Соотношение сторон [(Pixel aspect ratio)](http://en.wikipedia.org/wiki/Pixel_aspect_ratio) берётся с полотна.

В третьей строке создаётся графический объект - прямоугольная картинка, которая потом будет отрисовываться на полотне, транслируя содержимое текстуры.

Далее создаётся фреймбуфер (буфер кадра) и в качестве буфера цвета к нему подключается текстура. Введение в тему тут [Вики Framebuffer Object](https://ru.wikipedia.org/wiki/Framebuffer_Object)

В последней строке на основе полотна окна и фреймбуфера с текстурой создаётся новое полотно, которое можно назвать полотном пользовательского интерфейса - это то, что на скриншоте расположено в левом верхнем углу.

Далее на основе полотна пользовательского интерфейса создаётся панель.
```c++
	ui_window = std::make_shared<clan::TextureWindow>(gui_canvas);
	ui_window->set_window(window);
	ui_window->set_viewport(gui_texture.get_size());
```
Панель помещается в главное окно, и указывается, что она должна отображать всю текстуру пользовательского интерфейса. 
После идёт код создания элементов пользовательского интерфейса, аналогичный рассмотренному в примере [HelloWorld](HelloWorld_Russian), во-избежание загромождения текста он тут опущен. Из нового - инициализация впомогательного класса для отслеживания времени в программе.
```c++
game_time.reset();
```
Отсчёт времени начат!

В отличие от HelloWorld регулярно вызываемая функция `update()` тут не пустая
```c++
bool GUI::update()
{
	game_time.update();

	canvas.clear(clan::Colorf(0.3f,0.7f,0.2f));

	//ui_window->view_controller()->view->set_needs_layout();
	//ui_window->set_always_render();
	ui_window->update();
	gui_canvas.flush();

	canvas.set_blend_state(premultiply_src_blend);
	gui_image.draw(canvas, 0, 0);
	canvas.reset_blend_state();

	std::string fps = clan::string_format("%1 fps", clan::StringHelp::float_to_text(game_time.get_updates_per_second(), 1));
	font.draw_text(canvas, canvas.get_width() - 200, 30, fps);

	window.flip(0);

	return !quit;
}
```
В ней обновляются счётчики времени, очищается полотно путём заливки зелёным цветом, обновляется визуальное состояние элементов пользовательского интерфейса и в левом верхнем углу отрисовывается картинка с текстурой.

Далее на полотне окна выводится надпись с текущей скоростью обновления экрана.

В заключение переключение закадрового и отображаемого буферов [Вики Двойная буферизация](https://ru.wikipedia.org/wiki/%D0%94%D0%B2%D0%BE%D0%B9%D0%BD%D0%B0%D1%8F_%D0%B1%D1%83%D1%84%D0%B5%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)

Если в другом потоке был установлен флаг выхода из программы, то функция возвращает ложь и завершается.

## Заключение
Внешний эффект, полученный в данном примере, легко был достижим с помощью техники, описанной в [HelloWorld](HelloWorld_Russian). Ценность данного примера - в демонстрации структур и подходов, без которых написание реальных эффективных программ невозможно.

**Успехов!**