# Cowindow

Оконная библиотека для Convulsions — порт [NimWindow](../../NimWindow) не
один-в-один, а с адаптацией под язык.

NimWindow — тонкий слой над Win32: окно, ввод, курсор, буфер обмена и
системные диалоги; кадр рисует внешний рендерер. У Convulsions другой
модели памяти и ошибок, поэтому порт:

- **без глобальных переменных.** Состояние окна лежит в куче и привязано к
  `HWND` через `GWLP_USERDATA`. Несколько окон не мешают друг другу;
- **с `!T` вместо молчаливых отказов.** Создание окна, строки и диалоги
  возвращают ошибку, а не пустоту;
- **с GDI-слоем.** В NimWindow рисование отдано рендереру; здесь добавлены
  заливка, линия, рамка и текст — иначе пример нечего показать;
- **с двойной буферизацией.** `beginFrame`/`endFrame` рисуют в
  совместимый DC, `WM_PAINT` показывает готовый кадр — окно не мигает.

## Состав

| Файл | Что внутри |
|---|---|
| `cowindow.conv` | фасад: `import cowindow` |
| `types.conv` | `Color`, `Point`, `Rect`, `MouseCursor`, `FileFilter` |
| `window.conv` | окно, цикл сообщений, ввод, кадр, шапка, перетаскивание |
| `draw.conv` | GDI: заливка, рамка, линия, текст, шрифт |
| `clipboard.conv` | текст в буфере обмена (UTF-16 ↔ UTF-8) |
| `dialog.conv` | «Открыть» и «Сохранить как» (comdlg32) |
| `wide.conv` | мост к `core/wstring`: указатель на code units и обёртка буферов Win32 |
| `win32.conv` | объявления Win32 (`dynlib`, без `-luser32`) |

## Сборка

Библиотека подключается именованным корнем; линковать `user32`, `gdi32` и
`comdlg32` не нужно — они грузятся через `{.dynlib.}`.

```console
cd Langs/Convulsions
bin/cvn build ../../Graphics/Cowindow/examples/demo.conv \
    --library=cowindow=../../Graphics/Cowindow \
    -o build/cowindow-demo.exe
build/cowindow-demo.exe
```

Быстрая проверка без ручного закрытия окна — `examples/smoke.conv`: окно
живёт 700 мс, рисует кадры и закрывается само, печатая `smoke-ok`.

`--library` можно не писать, если положить каталог в путь `--path`, но имя
корня надёжнее: внутренние импорты библиотеки канонизируются как
`cowindow/*`.

## Минимальное окно

```conv
import cowindow

proc main(): !void {.propagate.} =
  var win = newBorderlessWindow("Привет", 640, 400)
  defer: win.closeWindow()
  win.centerWindow()

  while waitEvents(win, 16):
    let dc = beginFrame(win)
    if not isNull(dc):
      fillRect(dc, 0, 0, win.clientWidth(), win.clientHeight(), rgb(24, 26, 32))
      text(dc, 24, 20, "Привет, Convulsions", rgb(235, 238, 245))
      endFrame(win)
```

## Цикл и ввод

`waitEvents(win, ms)` ждёт сообщение или таймаут и разбирает очередь;
возвращает `false`, когда окно закрыли. Состояние ввода живёт один кадр:

```conv
if keyPressed(win, 0x1B):        # Esc
  win.requestClose()
let x = mouseX(win)
let y = mouseY(win)
if mouseDown(win, 0):            # 0 — левая, 1 — правая, 2 — средняя
  discard
let typed = try typedText(a, win)   # символы за кадр, строка ваша
```

Клавиши — виртуальные коды Win32 (`VK_ESCAPE = 0x1B`, `VK_SPACE = 0x20`,
`VK_F1 = 0x70` и т. д.); их удобно объявить константами в приложении.

## Кадр

```conv
let dc = beginFrame(win)      # DC заднего буфера или nullPointer
if not isNull(dc):
  fill(dc, rect(0, 0, 320, 200), rgb(20, 20, 24))
  line(dc, 0, 0, 320, 200, rgb(90, 160, 255))
  text(dc, 16, 16, "кадр", rgb(255, 255, 255))
  endFrame(win)               # BitBlt в окно
```

`WM_PAINT` показывает последний готовый кадр, поэтому перекрытие окна и
изменение размера не оставляют пустых полос.

## Шапка, перетаскивание, края

У окна без системной шапки клиентская область занимает всё окно, но края
и углы по-прежнему тянутся: `WM_NCHITTEST` отдаёт системе коды `HTLEFT` …
`HTBOTTOMRIGHT`. Перетаскивание за свою шапку начинает приложение:

```conv
if mousePressed(win, 0) and mouseY(win) < 40:
  win.beginDrag()
```

`setTitleBarVisible(win, true/false)` переключает системную шапку на живом
окне; `toggleMaximize`, `minimize`, `isMaximized` — обычные операции.

## Буфер обмена и файлы

```conv
let t = getClipboardText(cAllocator())   # строка ваша: t.destroy()
discard setClipboardText("текст")

let path = openFileDialog(win, "Открыть", "Текст", "*.txt", "txt")
if path.len > 0:
  defer: path.destroy()
```

## Ограничения

- Только Windows x64: `{.stdcall.}` в языке нет, но на x64 соглашение
  вызова одно.
- Рисование — GDI, без GPU. Тяжёлая графика подключается снаружи через
  `win.hwnd`.
- VFS и мониторы из NimWindow не портированы: это не оконный слой.
- `text`/`createFont` выделяют память под UTF-16 на каждый вызов; для
  сотен строк в кадре это заметно, для интерфейса — нет.
- `waitEvents` не крутит отдельный поток: приложение обязано само вызывать
  его в цикле.
