#HelloWorld
**ClanLib\Examples\UI\HelloWorld\**
Пример демонстрирует базовые действия, необходимые для отображения окна программы на экране.

Пример состоит из трёх исполняемых модулей:
* precomp.cpp
* program.cpp
* helloworld.cpp

Назначение precomp.cpp техническое, для ускорения общей компиляции. Он включает в себя только одну строку `#include "precomp.h"`

## program.cpp
Данный файл содержит функцию main() и везде в примерах выглядит примерно одинаково. Его назначение в следующем:
* инициализация конечной графической платформы (Direct3D или OpenGL);
* создание объекта приложения и передача ему управления.
Сама функция main вызывается из библиотеки ClanLib.

```c++
int Program::main(const std::vector<std::string> &args)
{
	// We support all display targets, in order listed here
	clan::D3DTarget::enable();
	clan::OpenGLTarget::enable();
	// Start the Application
	HelloWorld app;
	int retval = app.start(args);
	return retval;
}

// Instantiate Application, informing it where the Program is located
clan::Application app(&Program::main);
```

Собственно говоря, выполнение программы, написанной с ClanLib, начинается в библиотеке App, где в модуле clanapp.cpp и объявлена для платформы Windows `int WINAPI WinMain()`. Для того, чтобы указать функции WinMain() адрес главной функции прикладной программы, на этапе инициализации выполняется конструктор `clan::Application app(&Program::main)`. Для платформ UNIX и MacOS существуют свои версии clanapp.cpp.

Итак, в начале нашей главной функции строка `clan::D3DTarget::enable()` предназначена для инициализации Direct3D API, а `clan::OpenGLTarget::enable()` для OpenGL API. Собственно назначение ClanLib в том, чтобы позволить конечному пользователю писать единый код, абстрагировавшись от графического API.

Представление о различии между графическими API можно получить из этой статьи http://habrahabr.ru/post/123194/ А вкратце - если вы пишите игру для MS Windows, то ориентируйтесь на D3D, иначе на OpenGL. В ClanLib версии 3 поддерживался также программный рендинг графики без задействования возможности графических видеокарт, но в 2015 году от него отказались из-за ненадобности.

В вышеприведённом примере может смутить, что инициализируются оба API. На самом деле использоваться будет только первый доступный, то есть на MS Windows это Direct3D. Результаты инициализации сохраняются в библиотеке Core.

### Алгоритм старта программы
1. На этапе инициализации программного кода сразу после (частичной) загрузки создаётся объект clan::Application и его конструктору в качестве аргумента передаётся адрес нашей функции main().
2. Операционная система передаёт управление программе, вызывая функцию `main()` (или `WinMain()`), объявленную в ClanLib.
3. Функция `main()` библиотеки ClanLib вызывает нашу функцию `Program::main()`, по завершении которой программа завершится. В ней выполняется следующее:
3.1. Инициализируется один из графических API, предоставляемых операционной системой и видеокартой.
3.2. Создаётся объект `app` класса `HelloWorld` и передаётся ему управление через вызов `app.start(args)`.
3.3. По завершению `app.start(args)` выходим из `Program::main()` и соответственно программа завершается.

## helloworld.cpp
В данном модуле объявлен класс `HelloWorld`, который собственно и отвечает за внешний вид и поведение программы. В нём только одна функция `start()`, по завершению которой завершается и вся программа.

Далее будет приведён последовательно весь код с пояснениями. Начало файла:
```
#include "precomp.h"
#include "helloworld.h"

using namespace clan;

// The start of the Application
int HelloWorld::start(const std::vector<std::string> &args)
{
	// Create a source for our resources
	ResourceManager resources = FileResourceManager::create();

	// Mark this thread as the UI thread
	UIThread ui_thread(resources);

```

Далее создаётся главное окно программы
```
	// Create root view and window:
	DisplayWindowDescription desc;
	desc.set_title("UICore: Hello World");
	desc.set_allow_resize(true);
	desc.set_type(WindowType::custom);
	desc.set_extend_frame(16, 40, 16, 16);
	std::shared_ptr<WindowView> root = std::make_shared<WindowView>(desc);
```
* Для создания окна сначала создаётся структура, предназначенная для заполнения полей с информацией о будущем окне.
* Задаётся заголовок окна. Это название ассоциируется с программой и отображается, например, в диспетчере задач (task manager). Для вывода текста в верхней строке программы необходимо предпринять дополнительные действия.
* Указывается, что у окна разблокирована кнопка "Развернуть на весь экран/Восстановить оконный вид".
* Задаётся внешний вид и поведение рамки окна по классификации операционной системы. Доступные варианты normal, popup, tool, custom. Например для окна типа tool невозможно изменить размер, а также предполагается узкий заголовок, как в плавающих окнах с кнопками команд в различных редакторах.
* Задаётся ширина рамки окна соответственно слева, сверху (побольше для места под кнопки), справа и снизу. При изменении значений результат будет нагляднее, если закомментировать текст с созданием других элементов управления, иначе они будут перекрывать рамку.
* Создаётся объект root и ему передаётся вышеуказанная информация.

Далее следует хитрая конструкция, приводящая к тому, что программа закрывается при нажатии на кнопку закрытия окна, либо по команде операционной системы (через Alt+F4, через панель задач и т.д.). Соответственно если закомментировать данную строку, то программа закрывается только принудительно.
```
	// Exit run loop when close is clicked.
	// We have to store the return Slot because if it is destroyed the lambda function is disconnected from the signal.
	Slot slot_close = root->sig_close().connect([&](CloseEvent &e) { RunLoop::exit(); });
```
В этой строке создаётся обработчик события `Slot slot_close` путём связывания события закрытия главного окна `root->sig_close()` с функцией типа `CloseEvent`, код которой, для лаконичности, задан тут же и состоит из `{ RunLoop::exit(); }`. Как указано в комментарии, при срабатывании деструктора обработчика события он отсоединяется от источника события. Смысл вызова `RunLoop::exit()` в том, что в цикле, в котором в будущем крутиться программа, установить флаг для прерывания этого цикла.

Далее следует задание стилей для клиентской области, то есть области внутри рамки окна.
```
	// Style the root view to use rounded corners and a bit of drop shadow
	root->style()->set("background: linear-gradient(13.37deg, #f0f0f0, rgb(120,240,120) 50%, #f0f0f0)");
	root->style()->set("padding: 11px");
	root->style()->set("border: 1px solid black");
	root->style()->set("border-radius: 15px");
	root->style()->set("margin: 35px 10px 10px 10px");
	root->style()->set("box-shadow: 0 0 20px rgba(0,0,0,0.2)");
	root->style()->set("flex-direction: column");
```
Полный список поддерживаемых ресурсов можно найти в библиотеке UI, в файлах каталога Style, включая подкаталог.

Далее создаётся надпись "Hello World!"
```
	// Create a label with some text to have some content
	std::shared_ptr<LabelView> label = std::make_shared<LabelView>();
	label->style()->set("font: 20px/40px 'Ravie'");
	label->set_text("Hello World!");
	root->add_subview(label);

	// React to clicking
	label->slots.connect(label->sig_pointer_press(), [&](PointerEvent &e) {
		label->set_text(label->text() + " CLICK!");
	});
```
При щелчке на надписи к ней добавляется текст " CLICK!".

Создание остальных элементов управления должно быть самоочевидно и нет смысла дублировать код тут.
В заключение важно упомянуть о ключевых моментах в самом конце функции:
```
	// Make our window visible
	root->show();

	// Process messages until user exits
	RunLoop::run();

	return 0;
}
```
После завершения создания окна необходимо убедиться, что оно будет видимо. Ну и запустить цикл ожидания действий пользователя и обработки событий операционной системы `RunLoop::run()`, который будет прерван при выполнении описанной ранее `RunLoop::exit()`.

В этом примере приведён код, исключая элементы управления пользовательского интерфейса, который так или иначе будет в каждом приложении, написанном с использованием ClanLib. И это хорошая точка для написания вашего собственного приложения.

**Успехов!**