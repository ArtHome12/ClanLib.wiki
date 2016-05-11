#Thread
**ClanLib\Examples\Display\Thread\**

Пример демонстрирует использование вспомогательного потока для расчёта логики, а также рисование фракталов Мандельброта.
![Screenshot](http://i.imgur.com/3suJaZu.png)

Потоки предназначены для распараллеливания работы компьютерной программы. Подобно тому, как в современных операционных системах одновременно выполняется несколько программ, так и внутри одной программы может быть запущено несколько потоков. Однопоточное приложение будет выполнятся всего на одном ядре даже в многоядерных и многопроцессорных системах, таким образом многопоточность повышает эффективность программы. Ну и кроме того, многопоточность в более-менее крупных программах значительно упрощает логику программирования - в одном потоке сосредоточены расчёты, в другом отрисовка экрана, в третьем потоке ещё какая-то фоновая работа. Потоки вызывают небольшие накладные расходы для операционной системы по организации переключения между ними, поэтому запуск 100500 потоков в одном приложении является плохой идеей - в любом случае одновременно будет выполняться ровно столько потоков, причём включая и другие программы, сколько есть ядер в компьютере.

По умолчанию операционная система запускает один поток программы. Далее в этом главном потоке программа может сообщить операционной системе, что она многопоточная и попросить запустить ещё несколько потоков.

Пример состоит из следующих модулей:
* app.cpp
* framerate_counter.h (с инлайновыми функциями)
* precomp.cpp (технический)

Перед изучением данного примера рекомендуется ознакомиться со следующими примерами:
* [HelloWorld](HelloWorld_Russian)
* [TextureView](TextureView_Russian)


Далее подробно описывается только новая техника, специфичная для текущего примера, но исходный код приведён полностью.

## framerate_counter.h
Модуль состоит из файла деклараций, в котором объявлены инлайновые функции, таким образом, соответствующий файл `.cpp` отсутствует. Данный класс предназначен для подсчёта FPS (кадров в секунду) основного и вспомогательного потоков, то есть сколько раз в секунду они успевают отработать.

```c++
class FramerateCounter
{
public:
	FramerateCounter()
	: current_fps(0), start_time(0), frames(0)
	{
	}

	int get_framerate() const { return current_fps; }

	void frame_shown()
	{
		frames++;
		uint64_t current_time = clan::System::get_time();
		if (start_time == 0)
		{
			start_time = current_time;
		}
		else
		{
			int delta_time = current_time - start_time;
			if (delta_time < 0 || delta_time > 2000)
			{
				if (delta_time > 0)
					current_fps = (frames*1000) / delta_time;
				frames = 0;
				start_time = current_time;
			}
		}
	}

private:
	int current_fps;
	uint64_t start_time;
	int frames;
};
```
Логика работы этого класса заключена в функции `void frame_shown()`, которая должна вызываться каждый раз при получении потоком управления. В ней:
* Увеличиваем на единицу счётчик фреймов
* Получаем текущее время - количество миллисекунд с момента загрузки системы
* Если стартовое время было нулевое, значит это первый проход функции, запоминаем время и выходим
* Определяем временной интервал, прошедший с предыдущего замера. Если компьютер был загружен довольно давно, то временной интервал мог стать отрицательным, корректно проверяем и это условие. Если прошло менее двух секунд (двух тысяч миллисекунд), то ничего не делаем.
* Если прошло более двух секунд, вычисляем FPS путём деления прошедшего времени на количество случившихся проходов, не забывая миллисекунды перевести в секунды. Это вычисление могло бы выглядеть так: `frames / delta_time * 1000`, но при этом возникнут проблемы из-за округления, так как наши переменные целочисленные. Поэтому использована приведённая математически эквивалентная форма.
* Сбрасываем счётчик количества проходов, запоминаем новое стартовое время и всё начинается сначала. Через две секунды будет вычислено и сохранено новое значение FPS.

Результатом работы класса является усреднённое за последние 2 секунды значение FPS - количество прогонов потока в секунду. Для того, чтобы его узнать, вызывающая сторона должна использовать функцию `get_framerate()`, которая и возвращает значение переменной `current_fps`. Таким образом, значение полей (переменных) класса не может быть изменено без ведома самого класса. Подобный доступ к полям, когда они могут быть изменены только при помощи функций (методов) класса, является хорошим тоном и повышает надёжность кода. 

## app.h

```c++
Заголовочный файл главного модуля приложения.
class App : public clan::Application
{
public:
	App();
	~App();
	bool update() override;

	void window_close();

private:
	void render_mandelbrot(float mandelbrot_scale, unsigned char *dest);
	void on_input_up(const clan::InputEvent &key);
	void worker_thread();

	clan::DisplayWindow window;
	clan::InputDevice keyboard;
	clan::Canvas canvas;
	clan::SlotContainer sc;
	clan::Font font;

	bool quit = false;

	static const int texture_size = 256;

	clan::Texture2D texture_buffers[2];
	clan::PixelBuffer pixel_buffers[2];

	int texture_buffers_offset;
	int pixel_buffers_offset;

	clan::PixelBuffer *pixelbuffer_write;	// Pixelbuffer that is written to
	clan::PixelBuffer *pixelbuffer_completed;	// Completed pixelbuffer
	clan::Texture2D *texture_write;	// Texture that is written to
	clan::Texture2D *texture_completed;	// Completed texture

	std::thread thread;

	bool thread_exit_flag = false;
	bool thread_start_flag = false;
	bool thread_complete_flag = false;
	bool thread_crashed_flag = false;
	std::mutex thread_mutex;
	std::condition_variable thread_worker_event;

	// Worker thead variables
	float scale;
	unsigned char *dest_pixels = nullptr;	// Used by the worker thread to contain where to write the pixels to

	FramerateCounter framerate_counter;
	FramerateCounter worker_thread_framerate_counter;
	uint64_t last_time;
	uint64_t last_mandelbrot_time;

	float angle = 0.0f;
	bool texture_write_active = false;

};
```
Из нового тут можно выделить:
* `void render_mandelbrot()` - функция, создающая фрактал
* `void worker_thread()` - рабочий цикл потока
* `clan::Texture2D texture_buffers[2]`, `clan::PixelBuffer pixel_buffers[2]` - массивы по два элемента текстур и точечных буферов, вспомогательные переменные для чередования элементов массива
* `std::thread thread` - переменная, дающая возможность запустить вычисления в параллельном потоке и флаги состояния этого потока
* два экземпляра описанного выше класса `FramerateCounter` для подсчёта скорости основного и параллельного потоков.

## Мьютексы и условные переменные
В заголовочном файле объявлены экземпляры классов `std::mutex thread_mutex` и `std::condition_variable thread_worker_event`. Введение в многопоточность и описание их предназначения выходит за рамки данной статьи и для ознакомления можно использовать [википедию](https://ru.wikipedia.org/wiki/%D0%A3%D1%81%D0%BB%D0%BE%D0%B2%D0%BD%D0%B0%D1%8F_%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D0%B0%D1%8F) или более развёрнутую статью на [хабре](https://habrahabr.ru/post/182626/)

## app.cpp
В начале модуля выделяется память под объект программы и приводится код конструктора.
```c++
clan::ApplicationInstance<App> clanapp;

App::App()
{
#if defined(WIN32) && !defined(__MINGW32__)
	clan::D3DTarget::set_current();
#else
	clan::OpenGLTarget::set_current();
#endif

	clan::DisplayWindowDescription description;
	description.set_title("Thread Example");
	description.set_size(clan::Size(1024, 768), true);

	window = clan::DisplayWindow(description);
	keyboard = window.get_keyboard();
	canvas = clan::Canvas(window);

	sc.connect(window.get_keyboard().sig_key_up(), clan::bind_member(this, &App::on_input_up));
	sc.connect(window.sig_window_close(), clan::bind_member(this, &App::window_close));

	// Load the font
	font = clan::Font("tahoma", 32);

	// Create the initial textures
	texture_buffers[0] = clan::Texture2D(canvas, texture_size, texture_size);
	texture_buffers[1] = clan::Texture2D(canvas, texture_size, texture_size);

	// Create the initial pixelbuffers
	pixel_buffers[0] = clan::PixelBuffer(texture_size, texture_size, clan::tf_rgba8);
	pixel_buffers[1] = clan::PixelBuffer(texture_size, texture_size, clan::tf_rgba8);

	// Initially clear the textures, so they are filled with a "Calculating..." message
	clan::FrameBuffer framebuffer(canvas);
	framebuffer.attach_color(0, texture_buffers[0]);
	clan::Canvas canvas_fb( canvas, framebuffer );
	canvas_fb.clear();
	font.draw_text(canvas_fb, 32, 96, "Calculating...");
	canvas_fb.flush();
	framebuffer.attach_color(0, texture_buffers[1]);
	canvas_fb = clan::Canvas( canvas, framebuffer );
	canvas_fb.clear();
	font.draw_text(canvas_fb, 32, 96, "Calculating...");
	canvas_fb.flush();

	// Setup the initial texture double buffering variables

	texture_buffers_offset = 0;
	pixel_buffers_offset = 0;
	
	texture_write = &texture_buffers[0];
	texture_completed = &texture_buffers[1];
	pixelbuffer_write = &pixel_buffers[0];
	pixelbuffer_completed = &pixel_buffers[1];

	thread = std::thread(&App::worker_thread, this);

	// Main loop
	last_time = clan::System::get_time();
	last_mandelbrot_time = clan::System::get_time();

}
```
Стоит обратить внимание на использование директив препроцессора для выбора графического API и делать аналогично в своих программах. Далее идут стандартные операции для создания главного окна программы, создаются элементы массивов и им придаётся "начальный" вид. Переменные `texture_write` и `texture_completed` и аналогичные для точечного буфера работают так - если `texture_write` указывает на первую текстуру, то `texture_completed` на вторую. При следующем проходе они меняются - `texture_write` начинает указывать уже на вторую текстуру, а `texture_completed` на первую.
В конце конструктора инициализируется и запускается параллельный поток с `App::worker_thread()` в качестве его главной функции, и засекается время. Всё, дальше выполнение продолжится в функциях `App::update()` и `App::worker_thread()` параллельно.


## update()
Код в этой функции выполняется в главном потоке приложения.
```c++
bool App::update()
{
	framerate_counter.frame_shown();

	// Calculate timings
	uint64_t current_time = clan::System::get_time();
	float time_delta_ms = (float) (current_time - last_time);
	last_time = current_time;

	angle += time_delta_ms / 50.0f;
	while(angle > 360.0f)
		angle-=360.0f;

	canvas.clear();
			
```
Сначала вычисляем скорость выполнения основного потока. Далее рассчитываем угол, на который будет повёрнут наш фрактал. Очищаем канву (главного окна программы).

В следующем куске кода активная и закадровая текстуры меняются местами.
```c++
	// If the pixel buffer was uploaded on the last frame, double buffer it
	if (texture_write_active)
	{
		texture_write_active = false;
		if (texture_buffers_offset == 0)
		{
			texture_buffers_offset = 1;
			texture_write = &texture_buffers[1];
			texture_completed = &texture_buffers[0];
		}
		else
		{
			texture_buffers_offset = 0;
			texture_write = &texture_buffers[0];
			texture_completed = &texture_buffers[1];
		}
	}

```
При первом прогоне `texture_write_active` ложна и станет истиной после того, как в точечный буфер будет записана информация. То есть при срабатывании флага `texture_write_active` мы меняем текстуры местами.

Далее проверяем, не готов ли результат работы параллельного потока.
```c++

	// Wait for pixel buffer completion
	std::unique_lock<std::mutex> lock(thread_mutex);
	if (thread_complete_flag == true)
	{
		thread_complete_flag = false;
		pixelbuffer_write->unlock();

		texture_write->set_subimage(canvas, 0, 0, *pixelbuffer_write, pixelbuffer_write->get_size());
		texture_write_active = true;
		// Note the worker thread will start on the other pixelbuffer straight away, in the next "if" statement
	}

```
Если флаг `thread_complete_flag` был выставлен параллельным потоком, то данные из точечного буфера назначаются редактируемой текстуре и поднимается флаг `texture_write_active` о необходимости поменять текстуры местами.

Следующий кусок кода управляет работой параллельного потока.

```c++
	// Start a new transfer when required
	if ((thread_start_flag == false))
	{
		worker_thread_framerate_counter.frame_shown();

		// Swap the pixelbuffer's
		if (pixel_buffers_offset == 0)
		{
			pixel_buffers_offset = 1;
			pixelbuffer_write = &pixel_buffers[1];
			pixelbuffer_completed = &pixel_buffers[0];
		}
		else
		{
			pixel_buffers_offset = 0;
			pixelbuffer_write = &pixel_buffers[0];
			pixelbuffer_completed = &pixel_buffers[1];
		}

		pixelbuffer_write->lock(canvas, clan::access_write_only);
		dest_pixels = (unsigned char *) pixelbuffer_write->get_data();
		thread_start_flag = true;
		thread_complete_flag = false;

		// Adjust the mandelbrot scale
		float mandelbrot_time_delta_ms = (float) (current_time - last_mandelbrot_time);
		last_mandelbrot_time = current_time;
		scale -= scale * mandelbrot_time_delta_ms / 1000.0f;
		if (scale <= 0.001f)
			scale = 4.0f;

		thread_worker_event.notify_all();
	}
```
Когда параллельный поток простаивает, флаг `thread_start_flag` опущен (содержит значение ложь). В этом случае надо его запустить:
* увеличиваем счётчик запусков потока (вычисляем его скорость)
* меняем местами точечные буферы
* в переменную `dest_pixels`, содержащую адрес для записи данных потоком, записываем адрес редактируемого точечного буфера
* сбрасываем флаг наличия готового результата
* поднимаем флаг запуска потока
* изменяем масштаб фрактала
* уведомляем поток об изменении состояния флагов
После этого параллельный поток начнёт вычислять фрактал, а по завершении сбросит `thread_start_flag` и установит `thread_complete_flag`.

Остаток кода функции отрисовывает имеющийся результат
```c++
	pixelbuffer_write->unlock();

	// Draw rotating mandelbrot
	canvas.set_transform(clan::Mat4f::translate(canvas.get_width()/2, canvas.get_height()/2, 0.0f) * clan::Mat4f::rotate(clan::Angle(angle, clan::angle_degrees), 0.0f, 0.0f, 1.0f));
	clan::Image image(*texture_completed, clan::Size(texture_size, texture_size));
	image.draw( canvas, -texture_size/2, -texture_size/2 );

	canvas.set_transform(clan::Mat4f::identity());
		
	// Draw FPS
	std::string fps;
	fps = std::string(clan::string_format("Main Loop %1 fps", framerate_counter.get_framerate()));
	font.draw_text(canvas, 16, canvas.get_height()-16-2, fps, clan::Colorf(1.0f, 1.0f, 0.0f, 1.0f));
	fps = std::string(clan::string_format("Worker Thread %1 fps", worker_thread_framerate_counter.get_framerate()));
	font.draw_text(canvas, 16, canvas.get_height()-64-2, fps, clan::Colorf(1.0f, 1.0f, 0.0f, 1.0f));

	// Draw worker thread crashed message
	if (thread_crashed_flag)
		font.draw_text(canvas, 16, 32, "WORKER THREAD CRASHED");
	
	window.flip(0);

	return !quit;
}
```
Для полотна задаётся угол поворота координат в соответствии с ранее вычисленным значением (в начале функции). Затем создаётся объект `clan::Image image`, ему передаётся завершённая текстура и отрисовывается на полотне. После этого трансформация координат отменяется и выводится текст с информацией о количестве прогонов `App::update()` и вычислений фрактала в `App::worker_thread()`.
Если в параллельном потока произошла ошибка, выводим информацию об этом.
Вызов `window.flip(0);` выводит на экран сделанные изменения (эта буферизация осуществляется на уровне графической подсистемы и не имеет отношения к двум элементам массива в программе), после чего очередной прогон функции завершается.

## Деструктор

```c++
App::~App()
{
	std::unique_lock<std::mutex> lock(thread_mutex);
	thread_exit_flag = true;
	lock.unlock();
	thread_worker_event.notify_all();
	thread.join();
}
```
В деструкторе сообщаем параллельному потоку о необходимости завершения работы после чего ожидаем его фактического завершения.

## Обработчики событий и вычисление фрактала
Данные функции не представляют ничего интересного и приводятся только для документации
```c++
void App::window_close()
{
	quit = true;
}

void App::render_mandelbrot(float mandelbrot_scale, unsigned char *dest)
{
	unsigned char *pptr = dest;

	const int max_iteration = 254;

	for (int ycnt =0; ycnt < texture_size; ycnt++)
	{
		for (int xcnt =0; xcnt < texture_size; xcnt++)
		{
			double x0 = ((double) (xcnt - texture_size/2)) / (double) texture_size;
			double y0 = ((double) (ycnt - texture_size/2)) / (double) texture_size;

			x0 *= mandelbrot_scale;
			y0 *= mandelbrot_scale;

			x0 += -0.639;
			y0 += 0.41;

			double x = 0.0f;
			double y = 0.0f;

			int iteration = 0;
			while ( (x*x + y*y) <= 4.0 )
			{
				double xtemp = x*x - y*y + x0;
				y = 2*x*y + y0;
				x = xtemp;
				++iteration;
				if ((++iteration) == max_iteration)
					break;
			}

			*(pptr++) = iteration;
			*(pptr++) = iteration/2;
			*(pptr++) = iteration/2;
			*(pptr++) = 0xFF;
		}
	}

}

void App::on_input_up(const clan::InputEvent &key)
{
	if(key.id == clan::keycode_escape)
	{
		quit = true;
	}

}
```

## Рабочий цикл параллельного потока
В данном примере основная логика реализована в `App::update()`, поэтому на данную функцию мало осталось.
```c++
void App::worker_thread()
{
	try
	{
		while(true)
		{
		
			std::unique_lock<std::mutex> lock(thread_mutex);
			thread_worker_event.wait(lock, [&]() { return thread_start_flag || thread_exit_flag; });
			if (thread_exit_flag)
				break;
			thread_start_flag = false;
			lock.unlock();

			// Write to texture
			if (dest_pixels)
				render_mandelbrot(scale, dest_pixels);

			//throw clan::Exception("Bang!");	// <--- Use this to test the application handles exceptions in threads

			lock.lock();
			thread_complete_flag = true;
		}
	}
	catch(clan::Exception &)
	{
		std::unique_lock<std::mutex> lock(thread_mutex);
		thread_crashed_flag = true;
	}


}
```
В цикле ждём поднятия флагов о начале работы или о выходе. Если необходимо завершить работу, то выходим из бесконечного цикла `while(true)` через `break;`. Иначе выполняем расчёт фрактала и сигнализируем основному потоку о завершении поднятием флага `thread_complete_flag`. Конструкция `thread_worker_event.wait` нужна для рационального расходования процессорного времени - она сообщает операционной системе о том, что не надо бесполезно тратить процессорное время на `while(true)` до тех пор, пока об этом не будет сообщено дополнительно (из основного потока).

Текущий пример демонстрирует организацию многопоточного приложения, в котором вычислительно-трудоёмкая операция вынесена в отдельный поток, благодаря чему основной поток оперативно реагирует на действия пользователя. Иначе бы он подтормаживал.

**Успехов!**