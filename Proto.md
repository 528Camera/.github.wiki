# Работа с файлами .proto

## Определение типа сообщения

Допустим, вы хотите определить формат сообщения поискового запроса, в котором каждый поисковый запрос имеет строку запроса, конкретную страницу результатов, которые вас интересуют, и количество результатов на странице. Вот .proto файл, который вы используете для определения типа сообщения.
 ```proto
syntax = "proto3";

message SearchRequest {
  string query = 1;
  int32 page_number = 2;
  int32 result_per_page = 3;
}
```

## Назначение номеров полей

Как видите, каждое поле в определении сообщения имеет уникальный номер . Эти номера полей используются для идентификации ваших полей в [двоичном формате сообщения](https://developers.google.com/protocol-buffers/docs/encoding) и не должны изменяться после того, как ваш тип сообщения используется. Обратите внимание, что номера полей в диапазоне от 1 до 15 занимают один байт для кодирования, включая номер поля и тип поля (вы можете узнать больше об этом в разделе [Кодирование буфера протокола](https://developers.google.com/protocol-buffers/docs/encoding#structure) ). Номера полей в диапазоне от 16 до 2047 занимают два байта. Таким образом, вы должны зарезервировать номера от 1 до 15 для очень часто встречающихся элементов сообщения. Не забудьте оставить место для часто встречающихся элементов, которые могут быть добавлены в будущем.

## Основные типы скалярных значений

|.proto type| C++ type  | Java Type |Python Type|  Go Type  | Ruby Type | C# Type   | PHP Type  | Dart Type |
|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|
|double     |double     |double     |float      |float64    |Float      |double     |float      |double     |
|float      |float      |float      |float      |float32    |Float      |float      |float      |double     |
|int32      |int32      |int        |int        |int32      |Fixnum     |int        |integer    |int        |
|string     |string     |String     |str/unicode|string     |String     |string     |string     |String     |
|bytes      |string     |ByteString |str(py2), bytes(py3)|[]byte     |ByteString     |ByteString |string     |List       |

## Генерация кода
Чтобы сгенерировать код Java, Kotlin, Python, C++, Go, Ruby, Objective-C или C#, который вам нужен для работы с типами сообщений, определенными в файле, вам нужно запустить компилятор буфера протокола .proto на protoc платформе. сли вы не установили компилятор, [загрузите пакет](https://developers.google.com/protocol-buffers/docs/downloads) и следуйте инструкциям в файле README. Для Go также необходимо установить специальный плагин генератора кода для компилятора: его и инструкции по установке можно найти в репозитории [golang/protobuf](https://github.com/golang/protobuf/) на GitHub.

Компилятор протокола вызывается следующим образом:

```shell
protoc --proto_path=IMPORT_PATH --cpp_out=DST_DIR --java_out=DST_DIR --python_out=DST_DIR --go_out=DST_DIR --ruby_out=DST_DIR --objc_out=DST_DIR --csharp_out=DST_DIR path/to/file.proto
```
* IMPORT_PATH указывает каталог, в котором следует искать .protoфайлы при разрешении import директив. Если опущено, используется текущий каталог. Можно указать несколько каталогов импорта, передав --proto_path параметр несколько раз; они будут искать по порядку. -I=_IMPORT_PATH_ может использоваться как краткая форма --proto_path.

* Вы можете указать одну или несколько выходных директив:

>  cpp_out генерирует код C++ в формате DST_DIR. Дополнительную информацию см. в [справочнике по сгенерированному коду C++ .](https://developers.google.com/protocol-buffers/docs/reference/cpp-generated)

> java_out генерирует код Java в формате DST_DIR. Дополнительную информацию см. в [справочнике по сгенерированному коду Java .](https://developers.google.com/protocol-buffers/docs/reference/java-generated)

> kotlin_out генерирует дополнительный код Kotlin в DST_DIR. Дополнительные сведения см. в [справочнике по коду, сгенерированному Kotlin .](https://developers.google.com/protocol-buffers/docs/reference/kotlin-generated)

> python_out генерирует код Python в формате DST_DIR. Дополнительную информацию см. в [справочнике по сгенерированному коду Python .](https://developers.google.com/protocol-buffers/docs/reference/python-generated)

> go_out генерирует код Go в формате DST_DIR. Дополнительные сведения см. в [справочнике по сгенерированному коду Go .](https://developers.google.com/protocol-buffers/docs/reference/go-generated)

> ruby_out генерирует код Ruby в формате DST_DIR. Дополнительную информацию см. в [справочнике по сгенерированному коду Ruby .](https://developers.google.com/protocol-buffers/docs/reference/ruby-generated)

> objc_out генерирует код Objective-C в формате DST_DIR. Дополнительную информацию см. в [справочнике по коду, сгенерированному в Objective-C .](https://developers.google.com/protocol-buffers/docs/reference/objective-c-generated)

> csharp_out генерирует код C# в формате DST_DIR. Дополнительную информацию см. в [справочнике по сгенерированному коду C# .](https://developers.google.com/protocol-buffers/docs/reference/csharp-generated)

> php_out генерирует PHP-код в формате DST_DIR. Дополнительные сведения см. в [справочнике по сгенерированному коду PHP .](https://developers.google.com/protocol-buffers/docs/reference/php-generated)

Вы должны предоставить один или несколько .proto файлов в качестве входных данных. Можно указать несколько .proto файлов одновременно. Хотя имена файлов относятся к текущему каталогу, каждый файл должен находиться в одном из s, IMPORT_PATH чтобы компилятор мог определить его каноническое имя.
