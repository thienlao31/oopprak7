# Rust from Scratch — Lesson 7: модули и собственные ошибки

Учебный проект `student_notes`: библиотека заметок с собственным типом ошибки и бинарный клиент,
который её использует. Работа показывает, как делить код на модули, управлять видимостью через `pub`,
описывать ошибки через `enum` и передавать их вверх оператором `?`.

## Что демонстрирует проект

| Тема | Где применяется |
|---|---|
| package / crate / module | один пакет: библиотека (`lib.rs`) + бинарник (`main.rs`) + модуль `notes` |
| `mod notes;` | подключает файл `src/notes.rs` к библиотеке |
| `pub` и приватные поля | `NoteBook` публична, но поле `notes` приватно (инкапсуляция) |
| `pub use` | короткий путь `student_notes::NoteBook` вместо `student_notes::notes::NoteBook` |
| `enum NoteError` | причины сбоя: `EmptyText`, `NotFound(usize)` |
| `impl fmt::Display` | читаемые сообщения об ошибках |
| `impl std::error::Error` | позволяет использовать `Box<dyn std::error::Error>` |
| Оператор `?` | ранний возврат ошибки без ручного `match` |

## Структура проекта

```
student_notes/
├── Cargo.toml
└── src/
    ├── lib.rs       # корень библиотеки: mod notes; pub use notes::{NoteBook, NoteError};
    ├── notes.rs     # NoteError, NoteBook, тесты
    └── main.rs      # клиент: использует библиотеку и печатает результат
```

Проект создан командой `cargo new student_notes --lib`, файлы `notes.rs` и `main.rs` добавлены вручную.

## Тип ошибки

```rust
pub enum NoteError {
    EmptyText,        // "note cannot be empty"
    NotFound(usize),  // "note #<index> not found"
}
```

`NotFound(usize)` несёт данные: сообщение содержит конкретный индекс, который искали.

## Публичный API `NoteBook`

| Метод | Результат |
|---|---|
| `add(text)` | `Result<(), NoteError>`: `EmptyText`, если текст пустой или состоит из пробелов |
| `get(index)` | `Result<&str, NoteError>`: `NotFound(index)`, если заметки нет |
| `len()` | количество заметок |
| `is_empty()` | `true`, если заметок нет |
| `remove(index)` | удаляет заметку; для неверного индекса возвращает `NotFound(index)` |

## Принцип разделения ответственности

Библиотека (`lib.rs`, `notes.rs`) **не печатает** ошибки: она только возвращает `Result`.
Решение, что делать с ошибкой (напечатать, повторить, остановить программу), принимает вызывающий
код, то есть `main`. Благодаря этому библиотеку можно использовать в разных ситуациях.

## Требования

- [Rust](https://www.rust-lang.org/tools/install) (stable) и Cargo. Проверка: `rustc --version`, `cargo --version`.

## Запуск

```powershell
cd student_notes
cargo fmt      # форматирование кода
cargo test     # тесты
cargo run      # запуск программы
```

### Ожидаемый вывод `cargo run`

```
First note: Review ownership
Total: 2
Removed: Review ownership, remaining: 1
```

### Ожидаемый вывод `cargo test`

```
Running unittests src\lib.rs

running 2 tests
test notes::tests::errors_are_reported ... ok
test notes::tests::remove_deletes_note_or_reports_missing_index ... ok

test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

Для `main.rs` и doc-тестов выводится `running 0 tests`, это нормально.

## Что покрывают тесты

1. `errors_are_reported`: пустой текст даёт `EmptyText`, неверный индекс даёт `NotFound`.
2. `remove_deletes_note_or_reports_missing_index`: удаление существующей заметки и ошибка для несуществующей.

## Выполненные практические задания

- [x] методы `len` и `is_empty`
- [x] удаление заметки с ошибкой для неверного индекса
- [x] unit-тест внутри `notes.rs`
- [x] документационный комментарий (`///`) у метода `add`

## Шпаргалка по терминам

| Термин | Что это |
|---|---|
| **package** | папка проекта с `Cargo.toml` |
| **crate** | единица компиляции: бинарная (`main.rs`) или библиотечная (`lib.rs`) |
| **module** (`mod`) | именованное пространство имён внутри крейта, обычно один файл |

## Заметки

- Файл `src/notes.rs` сам по себе не входит в программу: нужна строка `mod notes;` в `lib.rs`.
- Всё приватно по умолчанию; `pub` ставится только на то, что действительно нужно снаружи.
- `?` — не скрытое исключение, а сокращённая запись `match` для `Result`: `Ok(v)` даёт значение, `Err(e)` немедленно возвращается из функции. Использовать `?` можно только в функции, которая сама возвращает `Result`.
