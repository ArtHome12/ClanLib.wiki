**ClanLib\Examples\UI\TextureView\**

Пример демонстрирует, в дополнение к [HelloWorld](HelloWorld_Russian), организацию правильной структуры программы.

![TextureView_Example](http://i.imgur.com/7UlPfUu.png)

Структура примера аналогична [HelloWorld](HelloWorld_Russian), собственно код примера содержится в модуле gui.

# GUI.h
В декларации класса появились объекты новых типов - `clan::Canvas`, `clan::Font`, `clan::GameTime`, `clan::SlotContainer`, `clan::Image`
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
	std::shared_ptr<clan::TextureView> root;
	clan::SlotContainer sc;
	clan::Image gui_image;
	std::shared_ptr<clan::LabelView> label;

};
```
`clan::Canvas` - полотно, оно же канва, предназначено для рисования на нём. Если в [HelloWorld](HelloWorld_Russian) в окне размещались готовые объекты и библиотека сама заботилась об их отрисовке, то в данном примере демонстрируется более гибкий подход. Полотно можно рассматривать как лист бумаги, к которому будут последовательно применятся разные инструменты - карандаши и кисти.

# GUI.cpp
Часть кода конструктора, направленная на инициализацию программы, идентична [HelloWorld](HelloWorld_Russian) и, во-избежание загромождения текста, сконцентрируемся только на новой технике.
```c++
	window = clan::DisplayWindow(desc);
	canvas = clan::Canvas(window);

	// Connect the Window close event
	sc.connect(window.sig_window_close(), [&](){quit = true; });

	// Connect a keyboard handler to on_key_up()
	sc.connect(window.get_ic().get_keyboard().sig_key_up(), clan::bind_member(this, &GUI::on_input_up));
```
В предыдущем примере было достаточно кода `root = std::make_shared<WindowView>(desc);`. Здесь используется более комплексный подход - сначала создаётся окно, затем создаётся полотно для этого окна.

В предыдущем примере ссылка на обработчик события сохранялась в отдельной переменной `Slot slot_close = root->sig_close().connect([&](CloseEvent &e) { RunLoop::exit(); });` и это может быть неудобно, когда событий очень много. В данном примере для централизованного управления обработчиками используется специальный класс `clan::SlotContainer sc`.

Уже известный нам обработчик события на завершение работы программы устанавливает флаг `quit = true;`, значение которого будет опрашиваться в цикле.

## События от клавиатуры
Последняя строка демонстрирует, как получить событие от клавиатуры. Сначала у окна получаем ссылку на контекст ввода, в котором перечислены все доступные устройства ввода, имеющиеся в распоряжении операционной системы - клавиатуры, мыши, сенсорные экраны, джойстики. Далее от контекста ввода получаем ссылку на клавиатуру по-умолчанию и для неё назначаем обработчик события на отпускание клавиши.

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
	clan::Texture2D gui_texture = clan::Texture2D(canvas, 512, 512);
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

В последней строке на основе полотна окна и фреймбуфера с текстурой создаётся новое полотно, полотно пользовательского интерфейса. Напомним, что пользовательский интерфейс расположен на скриншоте в левом верхнем углу.

Далее следует аналогичный примеру [HelloWorld](HelloWorld_Russian) код загрузки ресурсов темы и создания потока 
```c++
	// Mark this thread as the UI thread
	clan::FileResourceDocument doc(clan::FileSystem("../../ThemeAero"));
	clan::ResourceManager resources = clan::FileResourceManager::create(doc);
	ui_thread = clan::UIThread(resources);

	root = std::make_shared<clan::TextureView>(gui_canvas);

	root->set_event_window(window);
	root->set_cursor_window(window);

	root->set_rect(clan::Rect(0, 0, clan::Size(256, 256)));
```
В примере HelloWorld переменная `root` была определена так `root = std::make_shared<WindowView>(desc);`. В текущем примере она объявлена не как `WindowView`, а как `TextureView` и инициализирована полотном пользовательского интерфейса. Базовый класс у этих видов един `class WindowView : public View`, `class TextureView : public View`.

Далее следуют два оператора, указывающие, что `root` будет обрабатывать сообщения операционной системы и задаются размеры.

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

	//root->set_needs_layout();
	//root->set_needs_render();
	root->update();
	gui_canvas.flush();

	gui_image.draw(canvas, 0, 0);

	std::string fps = clan::string_format("%1 fps", clan::StringHelp::float_to_text(game_time.get_updates_per_second(), 1));
	font.draw_text(canvas, canvas.get_width() - 200, 30, fps);

	window.flip(0);

	return !quit;
}
```
В ней обновляются счётчики, очищается полотно путём заливки зелёным цветом, обновляется визуальное состояние элементов пользовательского интерфейса и в левом верхнем углу отрисовывается картинка с текстурой.

Далее на полотне окна выводится надпись с текущей скоростью обновления экрана.

В заключение переключение закадрового и отображаемого буферов [Вики Двойная буферизация](https://ru.wikipedia.org/wiki/%D0%94%D0%B2%D0%BE%D0%B9%D0%BD%D0%B0%D1%8F_%D0%B1%D1%83%D1%84%D0%B5%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)

Если в другом потоке был установлен флаг выхода из программы, то функция возвращает ложь и завершается.

## Заключение
Внешний эффект, полученный в данном примере, легко был достижим с помощью техники, описанной в [HelloWorld](HelloWorld_Russian). Ценность данного примера - в демонстрации структур и подходов, без которых написание реальных эффективных программ невозможно.

**Успехов!**