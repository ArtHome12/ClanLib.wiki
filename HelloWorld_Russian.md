#HelloWorld
**ClanLib\Examples\UI\HelloWorld\**

Пример демонстрирует базовые действия, необходимые для отображения окна программы на экране, а также основные элементы управления графического пользовательского интерфейса.
![Screenshot](http://i.imgur.com/aSnqX4A.png)

Пример состоит из трёх исполняемых модулей:
* helloworld.cpp
* precomp.cpp
* theme.cpp

Назначение precomp.cpp техническое, для ускорения общей компиляции. Он включает в себя только одну строку `#include "precomp.h"`

Модуль theme.cpp на самом деле является частью библиотеки, а не текущего примера, и предназначен для облегчения инициализации элементов пользовательского интерфейса путём задания свойств по умолчанию.

## helloworld.cpp
Основной файл программы, который делает следующее:
* сообщает библиотеке ClanLib, что он является основным исполняемым модулем;
* выбирает конечную графическую платформу (Direct3D или OpenGL);
* содержит собственно текст примера кода.

Файл заголовка модуля содержит декларацию класса, произведённого от clan::Application.
```c++
#pragma once

class HelloWorld : public clan::Application
{
public:
	HelloWorld();

	clan::UIThread ui_thread;
	std::shared_ptr<clan::TopLevelWindow> window;
	std::shared_ptr<clan::LabelView> label;
	clan::WindowManager window_manager;
	clan::SlotContainer slots;
};
```

Файл исполняемого кода начинается с объявления и инициализации глобальной переменной - экземпляра класса.
```c++
#include "precomp.h"
#include "helloworld.h"
#include "../../../ThemeAero/Sources/theme.h"

using namespace clan;

clan::ApplicationInstance<HelloWorld> clanapp;
```
При инициализации переменной `clanapp` в конструкторе родительского класса будет сохранена ссылка на данный объект как на основной, которому надо передать управление из функции `main()` операционной системы. Собственно говоря, выполнение программы, написанной с ClanLib, начинается в библиотеке App, где в модуле clanapp.cpp и объявлена для платформы Windows `int WINAPI WinMain()`. Для того, чтобы функция `WinMain()` знала адрес главного класса прикладной программы, и требуется `clan::ApplicationInstance<HelloWorld> clanapp`. Для платформ UNIX и MacOS существуют свои аналогичные версии clanapp.cpp.


```c++
HelloWorld::HelloWorld()
{
	clan::Application::use_timeout_timing(std::numeric_limits<int>::max());	// The update() loop is not required for this application
```

В самой первой строке конструктора вызывается функция `use_timeout_timing()`, которой в качестве аргумента передаётся максимально большая константа, что означает, что данный таймаут наступит очень не скоро. Здесь следует пояснить, как устроен жизненный цикл программы.
После завершения работы конструктора библиотека запустит цикл ожидания действий пользователя и обработки событий операционной системы `RunLoop::run()`, из которого будет каждый раз вызываться функция, объявленная в родительском классе как `virtual bool update() { return true; }`. Если `update()` возвратит ложь, программа завершится. В данной функции и должен содержаться пользовательский код для отрисовки состояния программы. Ещё один способ завершить выполнение программы это вызвать `RunLoop::exit()` - она установит флаг выхода и программа завершится, даже если `update()` возвратит истину.
В нашем примере элементы пользовательского интерфейса отрабатывают изменение своего состояния самостоятельно, мы не изменяем внешний вид программы с течением времени, и следовательно нас вполне устраивает унаследованная пустая `update()`. А для того, чтобы она не вызывалась постоянно и не грузила процессор, мы и задаём максимально большой интервал времени.


```c++
	//clan::D3DTarget::set_current();
	clan::OpenGLTarget::set_current();
```

Итак, в самом начале конструктора строка `clan::D3DTarget::enable()` предназначена для инициализации Direct3D API, а `clan::OpenGLTarget::enable()` для OpenGL API. Собственно назначение ClanLib в том и состоит, чтобы позволить конечному пользователю писать единый код, абстрагировавшись от графического API.

Представление о различии между графическими API можно получить из этой статьи http://habrahabr.ru/post/123194/ 
А вкратце - если вы пишите игру для MS Windows, то ориентируйтесь на D3D, иначе на OpenGL. В ClanLib версии 3 поддерживался также программный рендинг графики без задействования возможности графических видеокарт, но в 2015 году от него отказались из-за ненадобности.

В вышеприведённом примере можно раскомментировать обе строки и ошибки не будет, как будто бы инициализируются оба API. На самом деле использоваться будет только один по усмотрению библиотеки. Результаты инициализации сохраняются в недрах библиотеки Core. В других примерах для явного использования D3D под Windows используются директивы препроцессора.

### Алгоритм старта программы
1. На этапе инициализации программного кода сразу после (частичной) загрузки создаётся объект `clan::ApplicationInstance<HelloWorld> clanapp` и его родительский конструктор запоминает его как главный объект.
2. Конструктор `HelloWorld::HelloWorld()` инициализирует один из графических API, предоставляемых операционной системой и видеокартой, а также прикладные объекты.
3. Операционная система передаёт управление программе, вызывая функцию `main()` (или `WinMain()`), объявленную в ClanLib.
3. Функция `main()` библиотеки ClanLib в цикле опрашивает события операционной системы, а также регулярно вызывает функцию `HelloWorld::update()`. Если эта функция вернёт ложь, программа завершится. Забегая вперёд - обычно программа завершается в ответ на какие-то действия пользователя и при этом может использоваться другой механизм.

### Подготовительные действия
```c++
	// Create a source for our resources
	FileResourceDocument doc(FileSystem("../../ThemeAero"));
	ResourceManager resources = FileResourceManager::create(doc);

	// Mark this thread as the UI thread
	ui_thread = UIThread(resources);
```
После инициализации графической платформы идёт указание на местоположение темы, в которой в подкаталоге Resources содержатся картинки с внешним видом элементов управления, и создаётся менеджер ресурсов пользовательского интерфейса. Далее создаётся специальный поток, в который данный менеджер ресурсов и передаётся.

Далее создаётся главное окно программы:
```c++
	// Create a window:
	DisplayWindowDescription desc;
	desc.set_title("UICore: Hello World");
	desc.set_allow_resize(true);
	desc.set_size(Sizef(640, 600), false);
	window = std::make_shared<TopLevelWindow>(desc);
```
* Сначала создаётся структура, предназначенная для передачи информации о будущем окне.
* Задаётся заголовок окна.
* Указывается, что у окна разблокирована кнопка "Развернуть на весь экран/Восстановить оконный вид", а также можно менять его размеры при помощи мышки, таская за границы окна.
* Задаётся размер окна в пикселях. Размер задаётся для всего окна, при этом со стороны операционной системы есть ограничения на минимальные размеры.
* Создаётся экземпляр класса TopLevelWindow и ему передаётся вышеуказанная информация, указатель сохраняем в window.

Далее следует хитрая конструкция, приводящая к тому, что программа закрывается при нажатии на кнопку закрытия окна, либо по команде операционной системы (через Alt+F4, через панель задач и т.д.). Соответственно если закомментировать данную строку, то программа закрывается только принудительно.
```c++
	// Exit run loop when close is clicked.
	// We have to store the return Slot because if it is destroyed the lambda function is disconnected from the signal.
	slots.connect(window->root_view()->sig_close(), [&](CloseEvent &e) { RunLoop::exit(); });
```
В этой строке связывается событие закрытия главного окна `window->root_view()->sig_close()` с функцией типа `CloseEvent`, код которой, для лаконичности, задан тут же и состоит из `{ RunLoop::exit(); }` - это так называемые лямбда-функции, недавно введённые в язык.

Далее следует задание стилей для клиентской области, то есть области внутри рамки окна.
```c++
	// Style the root view to use rounded corners and a bit of drop shadow
	window->root_view()->style()->set("padding: 11px");
	window->root_view()->style()->set("background: #efefef");
	window->root_view()->style()->set("flex-direction: column");
```
Первая строка определяет ширину отступа внутри клиентской области до элементов управления. Клиентская область окна это окно за вычетом заголовка окна сверху и рамок слева, справа и снизу.
Вторая строка задаёт серый цвет для окна.
Третья строка задаёт способ автоматического расположения дочерних элементов. В данном случае её значение не используется, так как внутри неё будет только один элемент - subview, аналог панели (TPanel) в Delphi.
Полный список поддерживаемых ресурсов можно найти в библиотеке UI, в файлах каталога Style, включая подкаталог.

### Панель
Далее создаётся панель, предназначенная для размещения на ней других элементов.
```c++
	auto body = std::make_shared<View>();
	body->style()->set("background: white");
	body->style()->set("padding: 11px");
	body->style()->set("border-top: 5px solid #DD3B2A");
	body->style()->set("border-bottom: 5px solid #DD3B2A");
	body->style()->set("flex-direction: column");
	body->style()->set("flex: auto");
	window->root_view()->add_child(body);
```
Для панели определяется, что она будет с белым цветом фона, отступ со всех сторон для внутренних элементов 11 пикселей, сверху и снизу будет красная граница, внутренние элементы будут расположены друг под другом (в столбик), а сама панель будет занимать всё окно - то есть при увеличении размеров окна размер панели будет увеличиваться.

Назначение панелей сначала может быть неочевидно для тех, кто не разрабатывал пользовательские интерфейсы в Delphi, являющемся мощнейшим инструментом для подобных задач. Для диалоговых окон, не изменяющих свои размеры, панели не нужны, ну разве только в оформительских целях.

Для окон, размер которых может меняться, они незаменимы. Например в обозревателе сверху расположена панель инструментов, панель закладок. Они прилипают к верхней границе окна и сами решают, сколько кнопок отображать - их достаточно просто правильно расположить. Панели можно вкладывать друг в друга и создавать сложные интерфейсы, правильно изменяющиеся при изменении размеров окна и при этом не требуется никакого программирования.

### Надпись
Далее в программе создаётся надпись.
```c++
	// Create a label with some text to have some content
	label = std::make_shared<LabelView>();
	label->style()->set("flex: none");
	label->style()->set("font: 20px/40px 'Ravie'");
	label->style()->set("color: #DD3B2A");
	label->set_text("Hello World!");
	body->add_child(label);

	// React to clicking
	label->slots.connect(label->sig_pointer_press(), [&](PointerEvent &e) {
		label->set_text(label->text() + " CLICK!");
	});
```
Обратите внимание, что надпись, как и все последующие элементы, размещается на панели, а не на самом окне. К надписи добавляется обработчик события нажатия ЛКМ, по которому исполняется лямбда-функция с кодом `label->set_text(label->text() + " CLICK!");`
При щелчке на надписи к ней добавляется текст " CLICK!". Если весь текст не помещается, то он обрезается и на конце ставится многоточие.

### Область прокрутки
Под надпись добавляется область прокрутки.
```c++
	auto scrollarea = std::make_shared<ScrollView>();
	scrollarea->style()->set("margin: 5px 0; border: 1px solid black; padding: 5px 5px;");
	scrollarea->scrollbar_x_view()->style()->set("background: rgb(232,232,236); margin-top: 5px");
	scrollarea->scrollbar_x_view()->track()->style()->set("padding: 0 4px");
	scrollarea->scrollbar_x_view()->thumb()->style()->set("background: rgb(208,209,215)");
	scrollarea->scrollbar_y_view()->style()->set("background: rgb(232,232,236); margin-left: 5px");
	scrollarea->scrollbar_y_view()->track()->style()->set("padding: 0 4px");
	scrollarea->scrollbar_y_view()->thumb()->style()->set("background: rgb(208,209,215)");
	scrollarea->content_view()->style()->set("flex-direction: column");
	body->add_child(scrollarea);
```
Не следует путать область прокрутки произвольной прямоугольной формы с полосами прокрутки, являющимися лишь её частями. Если закомментировать оставшийся текст, на экране область прокрутки отобразится в виде рамки. Работу области прокрутки можно увидеть по появляющейся серенькой полосе прокрутки вдоль правого края окна, когда элементы в окно не помещаются.

### Поле ввода
Далее создаётся поле ввода.
```c++
	// Create a text field for our span layout
	std::shared_ptr<TextFieldView> edit = std::make_shared<TextFieldView>();
	edit->style()->set("font: 11px/20px 'Segoe UI'");
	edit->style()->set("margin: 5px");
	edit->style()->set("background: #efefef");
	edit->style()->set("border: 1px solid black");
	edit->style()->set("border-radius: 3px");
	edit->style()->set("padding: 2px 5px 2px 5px");
	edit->style()->set("width: 128px");
	edit->style()->set("box-shadow: 0 0 5px rgba(100,100,200,0.2)");
	edit->set_text("amazing!");
```
Обратите внимание - поле ввода создано и инициализировано, но пока никуда не помещено и на экране не отображается.

### Панель текста (комплексная панель)
Теперь создаётся панель текста с использованием форматирования.
```c++
	// Create a span layout views with some more complex inline formatting
	std::shared_ptr<SpanLayoutView> p1 = std::make_shared<SpanLayoutView>();
	p1->style()->set("font: 13px/25px 'Segoe UI'");
	p1->text_style("bold")->set("font-weight: bold");
	p1->text_style("italic")->set("font-style: italic");
	p1->add_text("This is an example of why Sphair should never ever make fun of my ");
	p1->add_text("BEAUTIFUL", "bold");
	p1->add_text(" green 13.37deg gradients because he will never know what it is replaced with!");
	scrollarea->content_view()->add_child(p1);

```
Отличие панели текста от надписи в том, что она умеет переносить текст по словам, увеличивая свой размер по вертикали. Панель текста вставляется в область прокрутки.

Далее создаётся ещё одна панель текста, при этом демонстрируется её комплексные свойства.
```c++
	std::shared_ptr<SpanLayoutView> p2 = std::make_shared<SpanLayoutView>();
	p2->style()->set("margin: 15px 0 5px 0");
	p2->style()->set("padding: 7px");
	p2->style()->set("border-top: 5px solid #CCE4FB");
	p2->style()->set("border-bottom: 5px solid #CCE4FB");
	p2->style()->set("background: #EDF6FF");
	p2->style()->set("font: 13px/25px 'Segoe UI'");
	p2->text_style("bold")->set("font-weight: bold");
	p2->text_style("italic")->set("font-style: italic");
	p2->add_text("If you also think Sphair made a ");
	p2->add_text("BIG MISTAKE", "bold");
	p2->add_text(" please consider typing ");
	p2->add_text("Yes, yes, yes, yes, yes, yes, yes yes, YES!", "italic");
	p2->add_text(" in the text field: ");
	p2->add_child(edit);
	p2->add_text(" You know you want to!", "bold");
	scrollarea->content_view()->add_child(p2);
```
В отличие от первой панели текста эта покрашена в голубой цвет с синими полосками сверху и снизу и, самое главное, продемонстрирована вставка ранее созданного поля ввода прямо в текст.
По задумке автора примера создаётся ещё одна надпись.
```c++
	std::shared_ptr<SpanLayoutView> p3 = std::make_shared<SpanLayoutView>();
	p3->style()->set("font: 13px/25px 'Segoe UI'");
	p3->text_style("bold")->set("font-weight: bold");
	p3->text_style("italic")->set("font-style: italic");
	p3->add_text("Since we both know you typed ");
	p3->add_text("Yes, yes, yes..", "italic");
	p3->add_text(" into the text field (who wouldn't!?), here's the amazing gradient:");
	scrollarea->content_view()->add_child(p3);
```

### Градиентная заливка
Создаётся панель для демонстрации богатства способов заливки.
```c++
	std::shared_ptr<View> gradient_box = std::make_shared<View>();
	gradient_box->style()->set("margin: 15px auto; width: 120px; height: 75px;");
	gradient_box->style()->set("border: 1px solid #777");
	gradient_box->style()->set("background: linear-gradient(13.37deg, #f0f0f0, rgb(120,240,120) 50%, #f0f0f0)");
	gradient_box->style()->set("box-shadow: 7px 7px 7px rgba(0,0,0,0.2)");
	scrollarea->content_view()->add_child(gradient_box);
```

### Панель списка
Создаётся панель со списком из 8 элементов.
```c++
	auto listbox = std::make_shared<ListBoxView>();
	listbox->style()->set("flex: none; height: 60px; margin: 7px 0; border: 1px solid black; padding: 5px; background: #f0f0f0");
	listbox->set_items<std::string>(
		{ "Item 1", "Item 2", "Item 3", "Item 4", "Item 5", "More items", "Even more items!!", "No more items!!!!!" },
		[](const std::string &s) -> std::shared_ptr<View>
		{
			auto item = std::make_shared<LabelView>();
			item->style()->set("font: 13px/17px 'Segoe UI'; color: black; margin: 1px 0; padding: 0 2px");
			item->style("selected")->set("background: #7777f0; color: white");
			item->style("hot")->set("background: #ccccf0; color: black");

			item->set_text(s);
			return item;
		});
	scrollarea->content_view()->add_child(listbox);
```
На экран помещается только 3 элемента, для доступа к остальным необходимо воспользоваться прокруткой панели списка.

### Полоса прокрутки
Создаётся горизонтальная полоса прокрутки.
```c++
	auto scrollbar = Theme::create_scrollbar();
	//scrollbar->set_disabled();
	scrollbar->set_range(0.0, 1.0);
	scrollbar->set_position(0.5);
	scrollbar->set_page_step(0.1);
	scrollbar->set_line_step(0.01);
	scrollarea->content_view()->add_child(scrollbar);
```
Полоса прокрутки приведена только в качестве примера и никак не взаимодействует с интерфейсом.

### Кнопка
Создаётся кнопка, которая занимает всю доступную по горизонтали область.
```c++
	auto button = Theme::create_button();
	button->label()->set_text("This is a button");
	scrollarea->content_view()->add_child(button);
```

### Ползунок
Демонстрируется ползунок.
```c++
	std::shared_ptr<clan::SliderView> slider = Theme::create_slider();
	//slider->set_disabled();
	slider->set_min_position(0);
	slider->set_max_position(1000);
	slider->set_tick_count(100);
	slider->set_lock_to_ticks(false);
	slider->set_page_step(100);
	slider->set_position(slider->max_position()/2);
	scrollarea->content_view()->add_child(slider);
```

### Чекбокс и радиокнопки (переключатели)
В заключение демонстрируется создание последних всем привычных элементов пользовательского интерфейса.
```c++
	auto checkbox = Theme::create_checkbox();
	//checkbox->set_disabled();
	scrollarea->content_view()->add_subview(checkbox);

	for (int cnt = 0; cnt < 3; cnt++)
	{
		auto radio = Theme::create_radiobutton();
		//radio->set_disabled(true);
		scrollarea->content_view()->add_subview(radio);
	}
```

### Всплывающая подсказка
Для кнопки создаётся всплывающая подсказка, которая должна появляться при наведении курсора мыши на кнопку - событие `button->sig_pointer_enter()`
```c++
	// Create a popup window
	slots.connect(button->sig_pointer_enter(), [=](PointerEvent &e)
	{
		auto popup = std::make_shared<WindowController>();
		popup->root_view()->style()->set("flex-direction: column");
		popup->root_view()->style()->set("background: #FFFFE0");
		popup->root_view()->style()->set("margin: 5px");
		popup->root_view()->style()->set("border: 1px solid black");
		popup->root_view()->style()->set("border-radius: 2px");
		popup->root_view()->style()->set("padding: 2px 5px 2px 5px");
		popup->root_view()->style()->set("box-shadow: 0 0 3px rgba(0,0,0,0.2)");

		auto text = Theme::create_label(true);
		text->style()->set("font: 12px Tahoma; color: black");
		text->set_text("This is an awesome popup");
		popup->root_view()->add_child(text);

		std::weak_ptr<WindowController> popup_weak = popup;
		popup->slots.connect(button->sig_pointer_leave(), [=](PointerEvent &e)
		{
			auto p = popup_weak.lock();
			if (p)
				p->dismiss();
		});

		window_manager.present_popup(button.get(), e.pos(button) + Pointf(10.0f, -10.0f), popup);
	});
```
В текущей версии (на 10.05.2016) окно подсказки появляется нерегулярно, но в ближайшем будущем это будет видимо исправлено.

### Сообщение
Демонстрируется, как создавать простые сообщения, появляющиеся при нажатии на кнопку.
```c++
	// Show a modal dialog
	button->func_clicked() = [=]()
	{
		auto dialog = std::make_shared<WindowController>();
		dialog->set_title("Alarm!!");
		dialog->root_view()->style()->set("flex-direction: column");
		dialog->root_view()->style()->set("background: rgb(240,240,240)");
		dialog->root_view()->style()->set("padding: 11px");
		dialog->root_view()->style()->set("width: 250px");

		auto text = Theme::create_label(true);
		text->style()->set("margin-bottom: 7px");
		text->style()->set("font: 12px Tahoma; color: black");
		text->set_text("This a modal dialog");
		dialog->root_view()->add_child(text);

		auto ok_button = Theme::create_button();
		ok_button->label()->set_text("OK");
		dialog->root_view()->add_child(ok_button);

		std::weak_ptr<WindowController> dialog_weak = dialog;
		ok_button->func_clicked() = [=]()
		{
			auto d = dialog_weak.lock();
			if (d)
				d->dismiss();
		};

		window_manager.present_modal(window->root_view().get(), dialog);
	};
```
Стоит обратить внимание, что окно всплывающей подсказки и модальное окно создаются не так, как главное окно, а по другому механизму. Главное окно создаётся через специализированный класс `class TopLevelWindow : public ViewTree`, а эти два окошка через `class WindowController` с сохранением информации в `clan::WindowManager window_manager`. Соответственно `window_manager` ничего не знает о существовании главного окна и его надо уведомить, чтобы он не закрывал программу после закрытия всех окон.

### Последние штрихи
После завершения создания элементов окна необходимо убедиться, что оно будет видимо. 
```c++
	// Prevent close program when hint or modal windows closes.
	window_manager.set_exit_on_last_close(false);
		
	// Make our window visible
	window->show();
}
```
На этом код конструктора, а с ним и код программы завершён.


**Успехов!**