1. **Проверка входа пользователя:** Разработайте функцию `Future<bool> login(String user, String pass)`, которая через 1.5 секунды возвращает `true`, если пароль равен `"1234"`, и выбрасывает `AuthException` в противном случае.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b01fc483-f94b-4f4e-8e90-d7aab5a33b1a" />

```dart
import 'dart:async';

class AuthException implements Exception {
  final String message;
  AuthException(this.message);
  @override
  String toString() => 'AuthException: $message';
}

Future<bool> login(String user, String pass) async {
  await Future.delayed(const Duration(milliseconds: 1500));
  if (pass == "1234") {
    return true;
  } else {
    throw AuthException("Неверный пароль");
  }
}

void main() async {
  try {
    final result = await login("admin", "1234");
    print("Успешный вход: $result");
  } catch (e) {
    print(e);
  }

  try {
    final result = await login("admin", "wrong");
    print("Успешный вход: $result");
  } catch (e) {
    print(e);
  }
}
```

2. **Одновременная загрузка настроек:** Настройте запуск параллельно три вызова `Future` с разным временем задержки с помощью `Future.wait()` и объедините их результаты в одну карту.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a07e188d-4e4d-44c2-af7f-7a940f154ce6" />

```dart
import 'dart:async';

class AuthException implements Exception {
  final String message;
  AuthException(this.message);
  @override
  String toString() => 'AuthException: $message';
}

Future<Map<String, String>> readConfig(String fileName, int delayMs) async {
  await Future.delayed(Duration(milliseconds: delayMs));
  return {fileName: "Данные из $fileName"};
}

void main() async {
  final results = await Future.wait([
    readConfig("config1.json", 1000),
    readConfig("config2.yaml", 1500),
    readConfig("config3.xml", 500),
  ]);

  final Map<String, String> combinedConfig = {};
  for (final map in results) {
    combinedConfig.addAll(map);
  }

  print(combinedConfig);
}
```

3. **Выбор самого быстрого ответа через Future.any:** Настройте запуск запрос к двум зеркалам одного сервера (задержка 800 мс и 1200 мс) и получите ответ от самого быстрого с помощью `Future.any()`.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/413f0b80-ea28-4066-be7e-170c964cb831" />

```dart
import 'dart:async';

class AuthException implements Exception {
  final String message;
  AuthException(this.message);
  @override
  String toString() => 'AuthException: $message';
}

Future<String> fetchServer(String mirror, int delayMs) async {
  await Future.delayed(Duration(milliseconds: delayMs));
  return "Ответ от $mirror";
}

void main() async {
  final result = await Future.any([
    fetchServer("Зеркало 1", 800),
    fetchServer("Зеркало 2", 1200),
  ]);
  print(result);
}

```

4. **Повтор операции после сбоя:** Разработайте функцию `retry(Future Function() task, int maxAttempts)`, которая при падении задачи повторяет вызов до 3 раз с паузой в 1 секунду.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ab0ca645-d962-47ec-9df1-463337dd9caa" />

```dart
import 'dart:async';

class AuthException implements Exception {
  final String message;
  AuthException(this.message);
  @override
  String toString() => 'AuthException: $message';
}

Future<T> retry<T>(Future<T> Function() task, int maxAttempts) async {
  int attempts = 0;
  while (true) {
    try {
      attempts++;
      return await task();
    } catch (e) {
      if (attempts >= maxAttempts) {
        rethrow;
      }
      await Future.delayed(const Duration(seconds: 1));
    }
  }
}

void main() async {
  int attemptCount = 0;
  Future<String> unstableTask() async {
    attemptCount++;
    if (attemptCount < 3) {
      print("Попытка $attemptCount провалилась");
      throw Exception("Ошибка сети");
    }
    return "Успех с попытки $attemptCount";
  }

  try {
    final result = await retry(unstableTask, 3);
    print(result);
  } catch (e) {
    print("Задача окончательно провалена: $e");
  }
}

```

5. **Обработка результата цепочкой Future-методов:** Разработайте аналогичную логику авторизации без использования ключевых слов `async/await`, используя только методы `.then()`, `.catchError()` и `.whenComplete()`.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1af2cdc6-e6b6-4c2e-8646-9188d5effbae" />

```dart
class AuthException implements Exception {
  final String message;
  AuthException(this.message);
  
  @override
  String toString() => 'AuthException: $message';
}

// Функция авторизации (реализована без async/await для чистоты эксперимента)
Future<bool> login(String user, String pass) {
  return Future.delayed(const Duration(milliseconds: 1500), () {
    if (pass == "1234") {
      return true;
    } else {
      throw AuthException("Неверный пароль для пользователя $user");
    }
  });
}

void main() {
  print("Начало авторизации...");

  // Цепочка промисов
  login("admin", "1234") // Попробуйте поменять пароль на неправильный, чтобы проверить catchError
      .then((bool isSuccess) {
        // Блок выполняется при успешном завершении Future
        if (isSuccess) {
          print("Успех: Пользователь авторизован.");
        }
      })
      .catchError((Object error) {
        // Блок выполняется при возникновении ошибки (исключения)
        if (error is AuthException) {
          print("Ошибка авторизации: ${error.message}");
        } else {
          print("Произошла неизвестная ошибка: $error");
        }
      })
      .whenComplete(() {
        // Блок выполняется в любом случае (и при успехе, и при ошибке)
        print("Завершение процесса авторизации (скрытие лоадера и т.д.).");
      });
}

Тема 2
1. **Секундомер на основе Stream:** Разработайте функцию `Stream<int> stopWatch() async*`, непрерывно генерирующую инкрементный счетчик каждую секунду.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bcec5386-9ba5-4d17-9e88-4d3ad3622383" />

```dart
Stream<int> stopwatch() async* {
  int counter = 0;
  while (true) {
    await Future.delayed(const Duration(seconds: 1));
    yield counter++;
  }
}

void main() async {
  final sub = stopwatch().listen((tick) {
    print('Тик: $tick');
  });
  await Future.delayed(const Duration(seconds: 5));
  await sub.cancel();
}
```

2. **Генерация тестовых координат:** Организуйте генерацию поток кортежей `(double lat, double lon)`, слегка изменяющих координаты каждые 500 мс.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b020d62c-3913-461d-86d9-97c7fccb4ce0" />

```dart
Stream<(double, double)> gpsStream() async* {
  double lat = 55.7558;
  double lon = 37.6173;
  while (true) {
    await Future.delayed(const Duration(milliseconds: 500));
    lat += 0.0001;
    lon += 0.0001;
    yield (lat, lon);
  }
}

void main() async {
  final sub = gpsStream().listen((coords) {
    print('GPS: (${coords.$1}, ${coords.$2})');
  });
  await Future.delayed(const Duration(seconds: 2));
  await sub.cancel();
}

```

3. **Один поток данных для нескольких подписчиков:** Разработайте однократный поток цен, преобразуйте его в Broadcast через `.asBroadcastStream()` и подключите двух разных слушателей: UI-виджет и логгер аналитики.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fdf9b717-9934-4798-b6a7-85118a03ac31" />

```dart
void main() async {
  final singleStream = Stream.fromIterable([100.0, 105.5, 102.3, 110.0]);
  final broadcastStream = singleStream.asBroadcastStream();

  broadcastStream.listen((price) {
    print('UI-виджет: Обновление цены - $price');
  });

  broadcastStream.listen((price) {
    print('Логгер аналитики: Зафиксирована цена - $price');
  });

  await Future.delayed(const Duration(milliseconds: 100));
}
```

4. **Агрегация потока (fold/reduce):** Посчитайте сумму чисел, поступающих из потока из 10 элементов, с помощью метода `stream.fold()`.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/21a43283-822e-4812-b7a9-de5b586e5d14" />

```dart
void main() async {
  final stream = Stream.fromIterable(List.generate(10, (index) => index + 1));
  final sum = await stream.fold(0, (previous, element) => previous + element);
  print('Сумма элементов потока: $sum');
}
```

5. **Делегирование генератора через yield\*:** Разработайте функцию, которая объединяет два потока последовательно с помощью синтаксиса `yield* subStream`.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6afd49b9-e501-4dc0-8de3-6c0f19614c2f" />

```dart
Stream<int> subStream1() async* {
  yield 1;
  yield 2;
  yield 3;
}

Stream<int> subStream2() async* {
  yield 4;
  yield 5;
  yield 6;
}

Stream<int> combinedStream() async* {
  yield* subStream1();
  yield* subStream2();
}

void main() async {
  await for (final value in combinedStream()) {
    print('Значение: $value');
  }
}
```

Тема 3

1. **Кастомный StreamTransformer:** Разработайте трансформер строк через `StreamTransformer.fromHandlers()`, переводящий все входящие сообщения в верхний регистр.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fbc25b1a-6dd7-4689-a1f4-7ad368bee6da" />

```dart
import 'dart:async';

void main() async {
  final transformer = StreamTransformer<String, String>.fromHandlers(
    handleData: (data, sink) {
      sink.add(data.toUpperCase());
    },
  );

  final stream = Stream.fromIterable(['hello', 'dart', 'streams']);
  
  await for (final value in stream.transform(transformer)) {
    print(value);
  }
}
```

2. **Контроллер поискового ввода:** Разработайте класс `SearchControllerWrapper`, принимающий посимвольный ввод пользователя в Sink и отдающий очищенную строку в Stream.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5ddf2895-aff9-4820-af94-29c2bde25954" />

```dart
import 'dart:async';

class SearchControllerWrapper {
  final _controller = StreamController<String>();
  
  Sink<String> get sink => _controller.sink;
  
  Stream<String> get stream => _controller.stream.transform(
    StreamTransformer.fromHandlers(
      handleData: (data, sink) {
        sink.add(data.trim().toLowerCase());
      },
    ),
  );
  
  void dispose() {
    _controller.close();
  }
}

void main() {
  final wrapper = SearchControllerWrapper();
  
  wrapper.stream.listen((cleaned) {
    print('Очищенная строка: "$cleaned"');
  });
  
  wrapper.sink.add(' ПриВет МиР ');
  wrapper.sink.add(' FlUtTeR DaRt ');
}
```

3. **Обработка ошибок в контроллере:** Отправьте ошибку в контроллер с помощью `sink.addError(Exception("Сбой датчика"))` и перехватите её в секции `onError` слушателя.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cd944263-8b61-474f-9ac4-6ffecd4c5362" />

```dart
import 'dart:async';

void main() {
  final controller = StreamController<String>();
  
  controller.stream.listen(
    (data) {
      print('Данные: $data');
    },
    onError: (error) {
      print('Перехвачена ошибка: $error');
    },
  );
  
  controller.sink.add('Нормальное значение');
  controller.sink.addError(Exception("Сбой датчика"));
  controller.sink.add('Следующее значение');
  
  controller.close();
}
```

4. **Контроль состояния закрытия:** Напишите метод, проверяющий свойство `controller.isClosed` перед попыткой добавить новое событие, предотвращая падение с ошибкой.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cbca7afc-d375-4dc7-968c-962617c01f41" />

```dart
import 'dart:async';

void safeAddEvent(StreamController controller, dynamic data) {
  if (!controller.isClosed) {
    controller.add(data);
    print('Событие "$data" успешно добавлено');
  } else {
    print('Ошибка: Невозможно добавить "$data", контроллер закрыт');
  }
}

void main() {
  final controller = StreamController<String>();
  
  safeAddEvent(controller, 'Событие 1');
  
  controller.close();
  
  safeAddEvent(controller, 'Событие 2');
}
```

5. **Счетчик активных подписчиков:** Сконфигурируйте `StreamController(onListen: ..., onCancel: ...)` для отслеживания момента появления и ухода подписчиков.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/933fc0df-4a7b-4505-bfd7-36f5f7680852" />

```dart
import 'dart:async';

void main() async {
  int activeListeners = 0;
  
  final controller = StreamController<int>.broadcast(
    onListen: () {
      activeListeners++;
      print('Появился подписчик. Всего активных: $activeListeners');
    },
    onCancel: () {
      activeListeners--;
      print('Подписчик ушел. Всего активных: $activeListeners');
    },
  );
  
  final sub1 = controller.stream.listen((data) => print('Sub1: $data'));
  final sub2 = controller.stream.listen((data) => print('Sub2: $data'));
  
  await Future.delayed(const Duration(milliseconds: 100));
  
  await sub1.cancel();
  
  await Future.delayed(const Duration(milliseconds: 100));
  
  await sub2.cancel();
  
  controller.close();
}
```

Тема 4

1. **Параллельный парсер JSON:** Разработайте функцию, принимающую строку из 10 000 фиктивных записей и десериализующую ее в объекты через `Isolate.run()`.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1c076bbd-82aa-41c6-b928-7281a3202d26" />

```dart
import 'dart:async';
import 'dart:convert';
import 'dart:isolate';

List<dynamic> parseJsonData(String jsonStr) {
  return jsonDecode(jsonStr);
}

void main() async {
  final data = List.generate(10000, (i) => {'id': i, 'name': 'User $i'});
  final jsonString = jsonEncode(data);
  
  print('Начало парсинга...');
  final result = await Isolate.run(() => parseJsonData(jsonString));
  print('Успешно распарсено записей: ${result.length}');
}
```

2. **Поиск простых чисел в фоне:** Настройте запуск вычисление всех простых чисел до 1 000 000 в фоновом изоляте, параллельно выводя в консоль главного потока точки каждую секунду.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/43c66847-7846-469c-8d8a-8b3071e69664" />

```dart
import 'dart:async';
import 'dart:convert';
import 'dart:isolate';

List<int> findPrimes(int max) {
  final primes = <int>[];
  for (int i = 2; i <= max; i++) {
    bool isPrime = true;
    for (int j = 2; j * j <= i; j++) {
      if (i % j == 0) {
        isPrime = false;
        break;
      }
    }
    if (isPrime) primes.add(i);
  }
  return primes;
}

void main() async {
  print('Запуск поиска простых чисел...');
  final timer = Timer.periodic(const Duration(seconds: 1), (_) => print('.'));
  
  final primes = await Isolate.run(() => findPrimes(1000000));
  
  timer.cancel();
  print('\nНайдено простых чисел: ${primes.length}');
}
```

3. **Двусторонний обмен через порты:** Разработайте изолят-калькулятор, который слушает команды по `SendPort`, выполняет операции сложения и отправляет ответ обратно.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b18ea99e-7106-4791-9a10-54c2e9cb3faf" />

```dart
import 'dart:async';
import 'dart:convert';
import 'dart:isolate';

void calculatorIsolate(SendPort mainSendPort) {
  final receivePort = ReceivePort();
  mainSendPort.send(receivePort.sendPort);
  
  receivePort.listen((message) {
    if (message is List && message.length == 2) {
      final a = message[0] as int;
      final b = message[1] as int;
      mainSendPort.send(a + b);
    }
  });
}

void main() async {
  final mainReceivePort = ReceivePort();
  await Isolate.spawn(calculatorIsolate, mainReceivePort.sendPort);
  
  SendPort? childSendPort;
  
  mainReceivePort.listen((message) {
    if (message is SendPort) {
      childSendPort = message;
      print('Порт изолята-калькулятора получен. Отправляем команду: 15 + 25');
      childSendPort!.send([15, 25]);
    } else if (message is int) {
      print('Ответ от изолята: $message');
      mainReceivePort.close();
    }
  });
}

```

4. **Замер падения FPS:** Напишите скрипт, запускающий цикл на 2 млрд итераций сначала синхронно в `main()`, а затем в `Isolate.run()`, сравнив отзывчивость таймеров.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7f5647d7-3448-4606-8b2f-db361cedd9fb" />

```dart
import 'dart:async';
import 'dart:convert';
import 'dart:isolate';

void heavyLoop() {
  int sum = 0;
  for (int i = 0; i < 2000000000; i++) {
    sum += i;
  }
}

void main() async {
  print('--- Синхронный запуск (главный поток заблокирован) ---');
  final timer1 = Timer.periodic(const Duration(milliseconds: 100), (_) => print('Тик синхронный'));
  
  heavyLoop();
  
  timer1.cancel();
  print('Синхронный цикл завершен\n');
  
  print('--- Асинхронный запуск (главный поток свободен) ---');
  final timer2 = Timer.periodic(const Duration(milliseconds: 100), (_) => print('Тик асинхронный'));
  
  await Isolate.run(heavyLoop);
  
  timer2.cancel();
  print('Асинхронный цикл завершен');
}
```

5. **Принудительное уничтожение изолята:** Настройте запуск бесконечный фоновый изолят через `Isolate.spawn` и принудительно завершите его работу методом `isolate.kill(priority: Isolate.immediate)`.


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/db8edb0c-3077-4f00-b8d3-92df34f0c5ef" />

```dart
import 'dart:async';
import 'dart:convert';
import 'dart:isolate';

void infiniteBackgroundTask() {
  int counter = 0;
  while (true) {
    if (counter % 50000000 == 0) {
      print('Фоновый изолят активен. Счетчик: $counter');
    }
    counter++;
  }
}

void main() async {
  print('Запуск бесконечного изолята...');
  final isolate = await Isolate.spawn(infiniteBackgroundTask, null);
  
  await Future.delayed(const Duration(seconds: 2));
  
  print('Принудительное уничтожение изолята...');
  isolate.kill(priority: Isolate.immediate);
  print('Изолят успешно уничтожен.');
}
```

50 Смешанный заданий 

блок 1

<img width="1464" height="929" alt="image" src="https://github.com/user-attachments/assets/137439f4-d5a1-494d-8684-aaf57943c105" />

<img width="1457" height="922" alt="image" src="https://github.com/user-attachments/assets/202c3267-1c4e-47b4-9898-ece5fabaa272" />

<img width="1464" height="937" alt="image" src="https://github.com/user-attachments/assets/e4c3a018-4a3f-46cc-a78f-415aebcaef60" />

<img width="1428" height="947" alt="image" src="https://github.com/user-attachments/assets/ba7508da-32e5-4202-a3fe-708f4549ba3d" />

<img width="1460" height="963" alt="image" src="https://github.com/user-attachments/assets/0c091f8c-2a88-411a-85f8-98850ff62348" />

блок 2

<img width="1917" height="960" alt="image" src="https://github.com/user-attachments/assets/97b7b27f-f792-4458-a49f-f334ace25beb" />

<img width="1916" height="936" alt="image" src="https://github.com/user-attachments/assets/4590c3d4-bef7-4783-b257-77d27c51d23e" />

<img width="1917" height="949" alt="image" src="https://github.com/user-attachments/assets/7091ec5a-1f77-45c0-a9cd-8bc6d2b776f7" />

<img width="1900" height="943" alt="image" src="https://github.com/user-attachments/assets/500be9eb-0d38-45f9-aa87-cfef0c9166fa" />

блок 3

<img width="1472" height="962" alt="image" src="https://github.com/user-attachments/assets/9e011ec7-9ca4-4542-bb63-3cc217a90c59" />

<img width="1471" height="955" alt="image" src="https://github.com/user-attachments/assets/db4ab858-ebec-4bee-a78d-2d1fe66dc1fc" />

<img width="1478" height="962" alt="image" src="https://github.com/user-attachments/assets/55da2998-d478-4f51-a2a6-fef7b3b38a29" />

<img width="1451" height="956" alt="image" src="https://github.com/user-attachments/assets/603ec5bd-e9ac-46c0-aa15-dd11d02505bf" />

<img width="1467" height="944" alt="image" src="https://github.com/user-attachments/assets/ab4f5c10-08d1-4155-a49c-fc660144081c" />

<img width="1486" height="956" alt="image" src="https://github.com/user-attachments/assets/cad94270-8b57-42b9-a482-7ccf538e1b31" />

<img width="1466" height="953" alt="image" src="https://github.com/user-attachments/assets/6d2a64ee-600b-45b3-a56f-581273f9dda8" />

<img width="1485" height="956" alt="image" src="https://github.com/user-attachments/assets/885f3b48-b7ca-4049-9d42-3c36b551cb1e" />








```

---
