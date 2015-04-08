#HelloWorld
**ClanLib\Examples\UI\HelloWorld\**

Пример демонстрирует базовые действия, необходимые для отображения окна программы на экране, а также основные элементы управления графического пользовательского интерфейса.
![Screenshot](http://i.imgur.com/aSnqX4A.png)

Пример состоит из трёх исполняемых модулей:
* helloworld.cpp
* precomp.cpp
* theme.cpp

Назначение precomp.cpp техническое, для ускорения общей компиляции. Он включает в себя только одну строку `#include "precomp.h"`

Модуль theme.cpp на самом деле является частью библиотеки, а не текущего примера, и предназначен для облегчения инициализации элементов пользовательского интерфейса путём задания свойств по-умолчанию.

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
	bool update() override;

	clan::UIThread ui_thread;
	std::shared_ptr<clan::WindowView> root;
	std::shared_ptr<clan::LabelView> label;
	clan::Slot slot_close;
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
	// We support all display targets, in order listed here
	//clan::D3DTarget::enable();
	clan::OpenGLTarget::enable();
```


Итак, в самом начале конструктора строка `clan::D3DTarget::enable()` предназначена для инициализации Direct3D API, а `clan::OpenGLTarget::enable()` для OpenGL API. Собственно назначение ClanLib в том и состоит, чтобы позволить конечному пользователю писать единый код, абстрагировавшись от графического API.

Представление о различии между графическими API можно получить из этой статьи http://habrahabr.ru/post/123194/ 
А вкратце - если вы пишите игру для MS Windows, то ориентируйтесь на D3D, иначе на OpenGL. В ClanLib версии 3 поддерживался также программный рендинг графики без задействования возможности графических видеокарт, но в 2015 году от него отказались из-за ненадобности.

В вышеприведённом примере можно раскомментировать обе строки и ошибки не будет, как будто бы инициализируются оба API. На самом деле использоваться будет только первый доступный, то есть на MS Windows это Direct3D. Результаты инициализации сохраняются в недрах библиотеке Core.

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
	DisplayWindowDescription desc;
	desc.set_title("UICore: Hello World");
	desc.set_allow_resize(true);
	desc.set_size(Sizef(640, 600), false);
	root = std::make_shared<WindowView>(desc);
```
* Сначала создаётся структура, предназначенная для заполнения полей с информацией о будущем окне.
* Задаётся заголовок окна.
* Указывается, что у окна разблокирована кнопка "Развернуть на весь экран/Восстановить оконный вид", а также можно менять его размеры при помощи мышки, таская за границы окна.
* Задаётся размер окна в пикселях. Размер задаётся для всего окна, при этом со стороны операционной системы есть ограничения на минимальные размеры.
* Создаётся объект root и ему передаётся вышеуказанная информация.

Далее следует хитрая конструкция, приводящая к тому, что программа закрывается при нажатии на кнопку закрытия окна, либо по команде операционной системы (через Alt+F4, через панель задач и т.д.). Соответственно если закомментировать данную строку, то программа закрывается только принудительно.
```c++
	// Exit run loop when close is clicked.
	// We have to store the return Slot because if it is destroyed the lambda function is disconnected from the signal.
	Slot slot_close = root->sig_close().connect([&](CloseEvent &e) { RunLoop::exit(); });
```
В этой строке создаётся обработчик события `Slot slot_close` путём связывания события закрытия главного окна `root->sig_close()` с функцией типа `CloseEvent`, код которой, для лаконичности, задан тут же и состоит из `{ RunLoop::exit(); }` - это так называемые лямбда-функции, недавно введённые в язык. Как указано в комментарии, при срабатывании деструктора обработчика события он отсоединяется от источника события. Смысл вызова `RunLoop::exit()` в том, что в цикле, в котором в будущем крутиться программа, установить флаг для прерывания этого цикла.

Далее следует задание стилей для клиентской области, то есть области внутри рамки окна.
```c++
	// Style the root view to use rounded corners and a bit of drop shadow
	root->style()->set("padding: 11px");
	root->style()->set("background: #efefef");
	root->style()->set("flex-direction: column");
```
Первая строка определяет ширину отступа внутри клиентской области до элементов управления. Клиентская область окна это окно за вычетом заголовка окна сверху и рамок слева, справа и снизу.
Вторая строка задаёт серый цвет для окна.
Третья строка задаёт способ автоматического расположения дочерних элементов. В данном случае её значение не используется, так как внутри неё будет только один элемент - subview, аналог панели (TPanel) в делфи.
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
	root->add_subview(body);
```
Для панели определяется, что она будет с белым цветом фона, отступ со всех сторон для внутренних элементов 11 пикселей, сверху и снизу будет красная граница, внутренние элементы будут расположены друг под другом (в столбик), а сама панель будет занимать всё окно - то есть при увеличении размеров окна размер панели будет увеличиваться.

Назначение панелей сначала может быть неочевидно для тех, кто не разрабатывал пользовательские интерфейсы в делфи, являющемся мощнейшим инструментом для подобных задач. Для диалоговых окон, не изменяющих свои размеры, панели не нужны, ну разве только в оформительских целях.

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
	body->add_subview(label);

	// React to clicking
	label->slots.connect(label->sig_pointer_press(), [&](PointerEvent &e) {
		label->set_text(label->text() + " CLICK!");
	});
```
Обратите внимание, что надпись, как и все последущие элементы, размещается на панели, а не на самом окне. К надписи добавляется обработчик события нажатия ЛКМ, по которому исполняется лямбда-функция с кодом `label->set_text(label->text() + " CLICK!");`
При щелчке на надписи к ней добавляется текст " CLICK!". Если весь текст не помещается, то он обрезается и на конце ставится многоточие.

### Область прокрутки
Под надпись добавляется область прокрутки.
```c++
	auto scrollarea = std::make_shared<ScrollView>();
	scrollarea->style()->set("margin: 5px 0; border: 1px solid black; padding: 5px 5px;");
	scrollarea->content_view()->style()->set("flex-direction: column");
	body->add_subview(scrollarea);
```
Не следует путать область прокрутки произвольной прямоугольной формы с полосами прокрутки, являющимися лишь её частями. Если закомментировать отсавшийся текст, на экране область прокрутки отобразится в виде рамки. Забегая вперёд отметим, что на текущий момент в примере функциональность области прокрутки не реализована.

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

### Стили
Затем создаётся три разных стиля.
```c++
	// Create some text styles for the text we will write
	std::shared_ptr<Style> normal = std::make_shared<Style>();
	std::shared_ptr<Style> bold = std::make_shared<Style>();
	std::shared_ptr<Style> italic = std::make_shared<Style>();
	normal->set("font: 13px/25px 'Segoe UI'");
	bold->set("font: 13px/25px 'Segoe UI'; font-weight: bold");
	italic->set("font: 13px/25px 'Segoe UI'; font-style: italic");
```
Созданные стили будут использованы позднее.

### Панель текста (комплексная панель)
Теперь создаётся панель текста с использованием ранее созданных стилей для форматирования текста.
```c++
	// Create a span layout views with some more complex inline formatting
	std::shared_ptr<SpanLayoutView> p1 = std::make_shared<SpanLayoutView>();
	p1->add_text("This is an example of why Sphair should never ever make fun of my ", normal);
	p1->add_text("BEAUTIFUL", bold);
	p1->add_text(" green 13.37deg gradients because he will never know what it is replaced with!", normal);
	scrollarea->content_view()->add_subview(p1);
```
Отличие панели текста от надписи в том, что она умеет переносить текст по словам, увеличивая свой размер по вертикали. Панель текста вставляется в област прокрутки.

Далее создаётся ещё одна панель текста, при этом демонстрируется её комплексные свойства.
```c++
	std::shared_ptr<SpanLayoutView> p2 = std::make_shared<SpanLayoutView>();
	p2->style()->set("margin: 15px 0 5px 0");
	p2->style()->set("padding: 7px");
	p2->style()->set("border-top: 5px solid #CCE4FB");
	p2->style()->set("border-bottom: 5px solid #CCE4FB");
	p2->style()->set("background: #EDF6FF");
	p2->add_text("If you also think Sphair made a ", normal);
	p2->add_text("BIG MISTAKE", bold);
	p2->add_text(" please consider typing ", normal);
	p2->add_text("Yes, yes, yes, yes, yes, yes, yes yes, YES!", italic);
	p2->add_text(" in the text field: ", normal);
	p2->add_subview(edit);
	p2->add_text(" You know you want to!", bold);
	scrollarea->content_view()->add_subview(p2);
```
В отличие от первой панели текста в этой задано оформление и, самое главное, продемонстрирована вставка ранее созданного поля ввода прямо в текст. Панель текста ведёт себя аналогично более простым панелям.

По задумке автора примера содаётся ещё одна надпись.
```c++
	std::shared_ptr<SpanLayoutView> p3 = std::make_shared<SpanLayoutView>();
	p3->add_text("Since we both know you typed ", normal);
	p3->add_text("Yes, yes, yes..", italic);
	p3->add_text(" into the text field (who wouldn't!?), here's the amazing gradient:", normal);
	scrollarea->content_view()->add_subview(p3);
```

### Градиентная заливка
Создаётся панель для демонстрации богатства способов заливки.
```c++
	std::shared_ptr<View> gradient_box = std::make_shared<View>();
	gradient_box->style()->set("margin: 15px auto; width: 120px; height: 75px;");
	gradient_box->style()->set("border: 1px solid #777");
	gradient_box->style()->set("background: linear-gradient(13.37deg, #f0f0f0, rgb(120,240,120) 50%, #f0f0f0)");
	gradient_box->style()->set("box-shadow: 7px 7px 7px rgba(0,0,0,0.2)");
	scrollarea->content_view()->add_subview(gradient_box);
```

### Полоса прокрутки
Создаётся горизонтальная полоса прокрутки.
```c++
	auto scrollbar = Theme::create_scrollbar();
	//scrollbar->set_disabled();
	scrollbar->set_range(0.0, 1.0);
	scrollbar->set_position(0.5);
	scrollbar->set_page_step(0.1);
	scrollbar->set_line_step(0.01);
	scrollarea->content_view()->add_subview(scrollbar);
```
На момент написания данной статьи полоса прокрутки никак не взаимодействует с интерфейсом.

### Кнопка
Создаётся кнопка, которая занимает всю доступную по горизонтали область.
```c++
	auto button = Theme::create_button();
	button->label()->set_text("This is a button");
	scrollarea->content_view()->add_subview(button);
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
	scrollarea->content_view()->add_subview(slider);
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

### Последние штрихи
После завершения создания элементов окна необходимо убедиться, что оно будет видимо. 
```c++
	// Make our window visible
	root->show();
}
```
На этом код конструктора завершён.

Библиотека запустит цикл ожидания действий пользователя и обработки событий операционной системы `RunLoop::run()`, который будет прерван при выполнении описанной ранее `RunLoop::exit()`. При этом также будет каждый раз вызываться 
```c++
bool HelloWorld::update()
{
	return true;
}
```
По замыслу она предназначена для обновления состояния пользовательской программы. Если она возвратит ложь, программа завершится.

Текущий пример грузит процессор всегда по-максимуму, хотя не выполняет никакой работы, а лишь ожидает событий от пользователя. Надеюсь, в своих реальных программах вы учтёте и устраните данный недостаток.

**Успехов!**