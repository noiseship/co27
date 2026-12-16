# Чудо Обувь · демонстрационный экзамен 2027

Тренировочное решение по открытому образцу **КИМ 09.02.07-2-2027**, специальность 09.02.07 «Информационные системы и программирование», квалификация «Программист». Задания 1–4 и демонстрационный вариант задания 5. Конкретный вариант и рабочее окружение экзамена определяет колледж; комплект не выдаётся за закрытый экзаменационный вариант.

## Скачать

- [Исходники для Visual Studio 2022 (ZIP)](ChudoObuv2027-VS2022.zip)
- [SQL со структурой и данными](ChudoObuv.sql) · [ER-диаграмма](ER_Diagram.pdf) · [Руководство](User_Guide.pdf)

Команда для Windows CMD (скачивает и распаковывает проект в текущую папку):

```bat
curl.exe -fL "https://raw.githubusercontent.com/noiseship/chudo-obuv-2027/main/ChudoObuv2027-VS2022.zip" -o "ChudoObuv2027.zip" && tar.exe -xf "ChudoObuv2027.zip"
```

После распаковки откройте `ChudoObuv2027\ChudoObuv.sln`.

## Как запустить

**Исходники:** распакуйте ZIP полностью, откройте `ChudoObuv.sln` в Visual Studio 2022. Нужен **.NET SDK 6**, а в Visual Studio Installer подойдёт нагрузка «Разработка классических приложений .NET». При первом открытии дождитесь восстановления NuGet-пакетов, назначьте **ChudoObuv** запускаемым проектом и нажмите **F5**. Проект не требует устанавливать расширение Avalonia: разметка построена на C#. Консольная альтернатива: `dotnet run --project ChudoObuv/ChudoObuv.csproj`.

**Готовая сборка для Windows x64:** распакуйте отдельный архив Win-x64 и запустите `ChudoObuv.exe`. Не переносите EXE отдельно от папки Assets и соседних DLL. Сборка содержит .NET 6, устанавливать среду выполнения, отдельный сервер базы или выдавать права администратора не нужно. Если Windows SmartScreen покажет предупреждение о неизвестном издателе, не отключайте защиту: сборка учебная и не подписана. На учебном ПК с запретом запуска сторонних EXE используйте разрешённую установку Visual Studio.

База **SQLite** автоматически создаётся в `%LOCALAPPDATA%\ChudoObuv2027\shop.sqlite` из SQL-скрипта при первом запуске. Чтобы начать с исходных данных, закройте приложение и **переименуйте** свой файл базы, сохранив резервную копию. Вход без пароля реализован по образцу задания, не предназначен для эксплуатации с реальными клиентами.

| Кому | Как войти | Доступ |
| --- | --- | --- |
| Гость | «Каталог без входа» | Только просмотр |
| Клиент | `asidorova` | Каталог с фильтрами, карточки моделей и заказ на себя |
| Менеджер | `papetrov` | Список, состав, добавление и удаление заказов; выбор клиента и отчёт |
| Администратор | `isivanov` | Права менеджера + изменение даты и удаление строк заказа |

## SQL: создание базы SQLite

Приложение создаёт базу само. Если хочешь создать отдельную базу вручную, запусти [полный SQL со структурой и учебными данными](ChudoObuv.sql) **один раз на пустой базе SQLite**. В Visual Studio база подключается через `Microsoft.Data.Sqlite`. Этот SQL не предназначен для запуска в SSMS / SQL Server.

При наличии `sqlite3` в PATH, команда CMD из папки проекта:

```bat
sqlite3 ChudoObuv.sqlite < ChudoObuv.sql
```

<details>
<summary>Показать SQL-код создания таблиц, ключей и индексов</summary>

```sql
PRAGMA foreign_keys = ON;
BEGIN;
CREATE TABLE Roles(Id INTEGER PRIMARY KEY, Title TEXT NOT NULL UNIQUE);
CREATE TABLE Users(Id INTEGER PRIMARY KEY, RoleId INTEGER NOT NULL REFERENCES Roles(Id), Login TEXT NOT NULL COLLATE NOCASE UNIQUE, LastName TEXT NOT NULL, FirstName TEXT NOT NULL, MiddleName TEXT NOT NULL);
CREATE TABLE Categories(Id INTEGER PRIMARY KEY, Title TEXT NOT NULL UNIQUE);
CREATE TABLE Subcategories(Id INTEGER PRIMARY KEY, CategoryId INTEGER NOT NULL REFERENCES Categories(Id), Title TEXT NOT NULL, UNIQUE(CategoryId,Title));
CREATE TABLE Products(Id INTEGER PRIMARY KEY, SubcategoryId INTEGER NOT NULL REFERENCES Subcategories(Id), Name TEXT NOT NULL, Manufacturer TEXT NOT NULL, Description TEXT NOT NULL, Composition TEXT NOT NULL, ImageFile TEXT, Price INTEGER NOT NULL CHECK(Price>=0), UNIQUE(Name,Manufacturer));
CREATE TABLE Sizes(Id INTEGER PRIMARY KEY, Label TEXT NOT NULL UNIQUE);
CREATE TABLE Stock(Id INTEGER PRIMARY KEY, ProductId INTEGER NOT NULL REFERENCES Products(Id), SizeId INTEGER NOT NULL REFERENCES Sizes(Id), Quantity INTEGER NOT NULL CHECK(Quantity>=0), UNIQUE(ProductId,SizeId));
CREATE TABLE Orders(Id INTEGER PRIMARY KEY AUTOINCREMENT, UserId INTEGER NOT NULL REFERENCES Users(Id), OrderDate TEXT NOT NULL CHECK(length(OrderDate)=10 AND date(OrderDate) IS NOT NULL));
CREATE TABLE OrderLines(OrderId INTEGER NOT NULL REFERENCES Orders(Id) ON DELETE CASCADE, StockId INTEGER NOT NULL REFERENCES Stock(Id), Quantity INTEGER NOT NULL CHECK(Quantity>0), UnitPrice INTEGER NOT NULL CHECK(UnitPrice>=0), PRIMARY KEY(OrderId,StockId));
CREATE INDEX IX_Orders_OrderDate ON Orders(OrderDate);
CREATE INDEX IX_OrderLines_StockId ON OrderLines(StockId);
COMMIT;
```

</details>

## Задания и файлы

1. **База:** `Database/ChudoObuv.sql` — структура и данные; `Docs/ER_Diagram.pdf` — таблицы, ключи и связи; `Database/Import/` — 5 файлов XLSX открытого образца. В таблицах 31 модель, 92 товарные позиции, 20 пользователей, 10 заказов и 30 строк. В импортёре явно сопоставлено сокращённое название модели «Черные туфли в классическом стиле» с полной карточкой производителя «Барбари». Исходные XLSX не изменены. В ценах хранятся целые копейки. Сумма заказа вычисляется из строк. Внешние ключи включены. Инструмент повторения импорта: Python 3.9+ и openpyxl, затем `python Database/ImportExcel.py`. Для запуска программы Python не нужен.
2. **Каталог:** модель, категория, производство, состав, фото или предусмотренная заданием заглушка, стоимость и наличие. «Много» — больше пяти пар всех размеров; подсветка `#FF8080` — до трёх включительно. Отсутствие хотя бы одной строки заказа за предыдущий **календарный** месяц даёт 25% скидки. Например, на 12.06.2026 вычисление смотрит только на май с 01.05 включительно по 01.06 исключительно.
3. **Заказ клиента:** вход по логину, ФИО, совместные поиск/фильтр/сортировка, актуальный выбор размера, корзина, проверка и подтверждение. Программа повторно проверяет цену и остаток перед записью. Шапка, строки и списание сохраняются одной транзакцией: если пары не хватает, ничего не списывается.
4. **Работа с заказами:** менеджер и администратор создают и удаляют заказы и видят состав; администратор может менять дату и удалять строки. Пары возвращаются в остаток при удалении.
5. **Статистика и руководство:** число заказов, выручка, средняя, максимальная и минимальная стоимость; `Docs/User_Guide.pdf` — 2 страницы и 4 снимка работающего интерфейса. Снимки получены прямо из представлений приложения с тестовой датой 12.06.2026. Приложение на ПК использует текущую системную дату, поэтому набор скидок при тех же учебных заказах может отличаться.

Стек: C# 10, .NET 6, Avalonia Desktop, Microsoft.Data.Sqlite. Это не WinForms и не SQL Server; образец допускает выбор СУБД. Версия .NET 6 сохранена для заданной конфигурации, хотя для новых производственных приложений она уже не поддерживается.

### Проверка

Выполнены сборка .NET SDK 6.0.428, проверки импорта и связности, ролей, суммы заказов, скидок и транзакций, а также тесты отрисованного интерфейса: гостевой режим, авторизация, поиск, фото, карточка/корзина, подтверждение, состав и статистика. Воспроизведение: `dotnet run --project Checks/Checks.csproj -- screenshots`. Без параметра проверяется только база и логика. EXE собран под Windows x64; нативный запуск на Windows в этом окружении не проверен. `Docs/Verification.txt` содержит результаты проверок.

Для тренировки при сдаче разложите исходники, SQL, PDF и содержимое готовой сборки (например, в `Bin/`) в предоставленном репозитории. Сам архив здесь только для передачи. Не публикуйте отдельную базу, если добавили туда реальные данные.

### Источники учебных материалов

- Методические рекомендации ИРПО по КИМ 09.02.07-2-2027: https://bom.firpo.ru/file/public/168035/Метод_рекомендации_СПО_09.02.07-2-2027.pdf
- Публичное зеркало приложений к образцу, включая XLSX и изображения: https://github.com/EdenwolfErdane/demo-exam2027/tree/main/downloads
- Файлы Excel, товарные изображения, логотип, иконка и заглушка использованы как ресурсы тренировочного задания. Код решения написан отдельно, без переноса чужого исходного проекта.
