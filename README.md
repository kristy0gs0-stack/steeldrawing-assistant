# SteelDrawing Assistant

Created by Kristine Gerke Savicka

[English](#english) · [Русский](#русский) · [Screenshots / Скриншоты](#screenshots--скриншоты)

> **DRAFT — NOT FOR FABRICATION**

## English

SteelDrawing Assistant is a desktop prototype for structural steel detailers, design engineers, and CAD technicians. It turns parametric plate geometry into draft detail sheets with coordinated views, dimensions, and hole coordinates.

The editor works locally on Apple silicon Macs. The plate workflow runs without a cloud account or Tekla Structures, and project files and exports stay in the folders you choose.

### Available in the prototype

- Generate orthographic views and nominal dimensions for rectangular plates with round through-holes. Group equal diameters and read hole centers from a shared datum.
- Lay out landscape A4 or A3 sheets at a fixed 1:2 print scale. The A3 example below fits 64 holes and two 32-row coordinate tables.
- Find an opening by ID and follow the selection between its position on the drawing and its coordinate row.
- Move annotations with Undo and Redo, and save and reopen local `.steelproj` projects.
- Export vector PDF and SVG together. The editor flags layout conflicts and blocks export until they are resolved.

### Status and roadmap

This is an early prototype tested on macOS with synthetic examples. Sheet capacity depends on plate geometry, hole spacing, and available room for annotations. Use the sheets for review and validate the geometry, dimensions, and layout before any production use.

Planned work includes editing plate parameters directly in the editor, piloting IFC/STEP import with approved examples, and validating a Windows build and an English interface.

Engineers and detailers are welcome to share workflow feedback, suggestions, and synthetic examples through [GitHub Issues](https://github.com/kristy0gs0-stack/steeldrawing-assistant/issues). If you are reporting a drawing issue, include the output you expected and a short description of the geometry.

## Русский

SteelDrawing Assistant — настольный прототип для инженеров КМД, проектировщиков металлоконструкций и специалистов САПР. Он строит черновые листы деталей по параметрической геометрии пластин с согласованными видами, размерами и координатами отверстий.

Редактор работает локально на Mac с Apple silicon. Для работы с пластинами достаточно приложения и выбранных папок. Облачная учётная запись и Tekla Structures не требуются.

### Уже реализовано

- Ортогональные виды и номинальные размеры прямоугольных пластин с круглыми сквозными отверстиями. Одинаковые диаметры группируются, а координаты центров отсчитываются от общей базы.
- Горизонтальные листы A4 и A3 с фиксированным масштабом печати 1:2. В показанном примере A3 размещены 64 отверстия и две таблицы по 32 строки.
- Поиск отверстия по ID и связанная подсветка на чертеже и в строке координат.
- Перемещение надписей с отменой и повтором, сохранение и повторное открытие локальных проектов `.steelproj`.
- Экспорт пары векторных файлов PDF и SVG. При наложениях редактор показывает причину и блокирует выпуск до исправления.

### Статус и планы

Это ранний прототип, проверенный на macOS с синтетическими примерами. Вместимость листа зависит от геометрии пластины, расстояний между отверстиями и места для обозначений. Листы предназначены для проверки. Перед производственным применением требуется инженерная проверка геометрии, размеров и компоновки.

В планах — редактирование параметров пластины в интерфейсе, экспериментальный импорт IFC/STEP на разрешённых примерах, проверка сборки Windows и английский интерфейс.

Инженеры могут оставлять отзывы о рабочем процессе, предложения и синтетические примеры в [GitHub Issues](https://github.com/kristy0gs0-stack/steeldrawing-assistant/issues). Если речь об ошибке чертежа, опишите геометрию и ожидаемый результат.

## Screenshots / Скриншоты

All examples use synthetic geometry. / Все примеры построены на синтетической геометрии.

### A3 editor / Редактор A3

![A3 editor with a 64-hole plate and its coordinate panel](images/a3-editor.png)

The full sheet and hole panel stay visible side by side. / Лист целиком и панель отверстий видны одновременно.

### H58 selection / Выбор H58

![Hole H58 highlighted on the drawing and in the second coordinate table](images/h58-selection.png)

Selecting H58 reveals its center and coordinate row. / Выбор H58 показывает центр отверстия и строку его координат.

### A4 example / Пример A4

![A4 sheet with two views, dimensions, and the hole annotation](images/a4-example.png)

A compact single-hole detail at 1:2. / Лист пластины с одним отверстием в масштабе 1:2.

### A3 export / Готовый лист A3

![Exported A3 drawing with two coordinate tables, H01–H32 and H33–H64](images/a3-two-tables.png)

The exported sheet carries both table ranges and the draft mark. / На готовом листе видны обе координатные таблицы и отметка черновика.

### About / О программе

![SteelDrawing Editor About window showing the release version and creator credit](images/about.png)

The macOS About dialog shows the release version and the creator credit. / Окно «О программе» показывает версию выпуска и подпись автора.

Copyright © 2026 Kristine Gerke Savicka

All Rights Reserved.
