# Чудо Обувь · демонстрационный экзамен 2027

Тренировочный проект по открытому образцу **КИМ 09.02.07-2-2027**. Стек: **Visual Studio 2022, C# 10, .NET 6, Avalonia Desktop, Microsoft SQL Server**. Подключение из программы через `Microsoft.Data.SqlClient`. SQLite в этой версии не используется.

## Скачать и открыть проект

[Скачать ZIP через браузер](https://raw.githubusercontent.com/noiseship/chudo-obuv-2027/main/ChudoObuv2027-VS2022.zip) или вставьте в обычный Windows CMD из папки, куда можно писать. Git, вход в GitHub и права администратора для скачивания не нужны.

```bat
curl.exe -fL "https://raw.githubusercontent.com/noiseship/chudo-obuv-2027/main/ChudoObuv2027-VS2022.zip" -o "ChudoObuv2027.zip" && tar.exe -xf "ChudoObuv2027.zip"
```

Откройте `ChudoObuv2027\ChudoObuv.sln` в Visual Studio 2022. Нужен **.NET SDK 6**; при первом открытии дождитесь восстановления NuGet-пакетов. Если решение спрашивает, что запускать, назначьте **ChudoObuv** запускаемым проектом. Перед F5 настройте базу.

## 1. Создать таблицы в SQL Server

1. В SSMS подключитесь к доступному экземпляру SQL Server под своей учётной записью.
2. Выберите отдельную **пустую учебную базу**, в которой вам разрешено создание таблиц. Например, `ChudoObuv2027`. Не запускайте скрипт в `master`, `model`, `msdb` или `tempdb`.
3. Откройте и выполните [**полный T-SQL со схемой и данными**](ChudoObuv.sql). Он создаёт девять таблиц в одной транзакции. При повторном запуске он останавливается, не удаляя существующие таблицы. Базу, серверные логины и разрешения скрипт не создаёт.
4. Итоговый SELECT должен вернуть **31 модель, 92 товарные позиции, 20 пользователей, 10 заказов, 30 строк и выручку 341 770 ₽**.

[Открыть ER-диаграмму в PDF](ER_Diagram.pdf) · [Руководство со скриншотами](User_Guide.pdf)


<details>
<summary>Показать SQL-код всех девяти таблиц, ключей и индексов</summary>

```sql
CREATE TABLE dbo.Roles (
    Id int NOT NULL CONSTRAINT PK_Roles PRIMARY KEY,
    Title nvarchar(80) NOT NULL CONSTRAINT UQ_Roles_Title UNIQUE
);

CREATE TABLE dbo.Users (
    Id int NOT NULL CONSTRAINT PK_Users PRIMARY KEY,
    RoleId int NOT NULL CONSTRAINT FK_Users_Roles REFERENCES dbo.Roles(Id),
    Login nvarchar(100) COLLATE Cyrillic_General_100_CI_AS NOT NULL CONSTRAINT UQ_Users_Login UNIQUE,
    LastName nvarchar(100) NOT NULL,
    FirstName nvarchar(100) NOT NULL,
    MiddleName nvarchar(100) NOT NULL
);

CREATE TABLE dbo.Categories (
    Id int NOT NULL CONSTRAINT PK_Categories PRIMARY KEY,
    Title nvarchar(120) NOT NULL CONSTRAINT UQ_Categories_Title UNIQUE
);

CREATE TABLE dbo.Subcategories (
    Id int NOT NULL CONSTRAINT PK_Subcategories PRIMARY KEY,
    CategoryId int NOT NULL CONSTRAINT FK_Subcategories_Categories REFERENCES dbo.Categories(Id),
    Title nvarchar(120) NOT NULL,
    CONSTRAINT UQ_Subcategories_Category_Title UNIQUE (CategoryId, Title)
);

CREATE TABLE dbo.Products (
    Id int NOT NULL CONSTRAINT PK_Products PRIMARY KEY,
    SubcategoryId int NOT NULL CONSTRAINT FK_Products_Subcategories REFERENCES dbo.Subcategories(Id),
    Name nvarchar(260) NOT NULL,
    Manufacturer nvarchar(120) NOT NULL,
    Description nvarchar(2000) NOT NULL,
    Composition nvarchar(2000) NOT NULL,
    ImageFile nvarchar(260) NULL,
    Price bigint NOT NULL CONSTRAINT CK_Products_Price CHECK (Price >= 0),
    CONSTRAINT UQ_Products_Name_Manufacturer UNIQUE (Name, Manufacturer)
);

CREATE TABLE dbo.Sizes (
    Id int NOT NULL CONSTRAINT PK_Sizes PRIMARY KEY,
    Label nvarchar(20) NOT NULL CONSTRAINT UQ_Sizes_Label UNIQUE
);

CREATE TABLE dbo.Stock (
    Id int NOT NULL CONSTRAINT PK_Stock PRIMARY KEY,
    ProductId int NOT NULL CONSTRAINT FK_Stock_Products REFERENCES dbo.Products(Id),
    SizeId int NOT NULL CONSTRAINT FK_Stock_Sizes REFERENCES dbo.Sizes(Id),
    Quantity int NOT NULL CONSTRAINT CK_Stock_Quantity CHECK (Quantity >= 0),
    CONSTRAINT UQ_Stock_Product_Size UNIQUE (ProductId, SizeId)
);

CREATE TABLE dbo.Orders (
    Id int IDENTITY(1,1) NOT NULL CONSTRAINT PK_Orders PRIMARY KEY,
    UserId int NOT NULL CONSTRAINT FK_Orders_Users REFERENCES dbo.Users(Id),
    OrderDate date NOT NULL
);

CREATE TABLE dbo.OrderLines (
    OrderId int NOT NULL CONSTRAINT FK_OrderLines_Orders REFERENCES dbo.Orders(Id) ON DELETE CASCADE,
    StockId int NOT NULL CONSTRAINT FK_OrderLines_Stock REFERENCES dbo.Stock(Id),
    Quantity int NOT NULL CONSTRAINT CK_OrderLines_Quantity CHECK (Quantity > 0),
    UnitPrice bigint NOT NULL CONSTRAINT CK_OrderLines_UnitPrice CHECK (UnitPrice >= 0),
    CONSTRAINT PK_OrderLines PRIMARY KEY (OrderId, StockId)
);

CREATE INDEX IX_Orders_OrderDate ON dbo.Orders(OrderDate);
CREATE INDEX IX_OrderLines_StockId ON dbo.OrderLines(StockId);
```

</details>


<details>
<summary>Показать SQL-код всех девяти таблиц, ключей и индексов</summary>

```sql
CREATE TABLE dbo.Roles (
    Id int NOT NULL CONSTRAINT PK_Roles PRIMARY KEY,
    Title nvarchar(80) NOT NULL CONSTRAINT UQ_Roles_Title UNIQUE
);

CREATE TABLE dbo.Users (
    Id int NOT NULL CONSTRAINT PK_Users PRIMARY KEY,
    RoleId int NOT NULL CONSTRAINT FK_Users_Roles REFERENCES dbo.Roles(Id),
    Login nvarchar(100) COLLATE Cyrillic_General_100_CI_AS NOT NULL CONSTRAINT UQ_Users_Login UNIQUE,
    LastName nvarchar(100) NOT NULL,
    FirstName nvarchar(100) NOT NULL,
    MiddleName nvarchar(100) NOT NULL
);

CREATE TABLE dbo.Categories (
    Id int NOT NULL CONSTRAINT PK_Categories PRIMARY KEY,
    Title nvarchar(120) NOT NULL CONSTRAINT UQ_Categories_Title UNIQUE
);

CREATE TABLE dbo.Subcategories (
    Id int NOT NULL CONSTRAINT PK_Subcategories PRIMARY KEY,
    CategoryId int NOT NULL CONSTRAINT FK_Subcategories_Categories REFERENCES dbo.Categories(Id),
    Title nvarchar(120) NOT NULL,
    CONSTRAINT UQ_Subcategories_Category_Title UNIQUE (CategoryId, Title)
);

CREATE TABLE dbo.Products (
    Id int NOT NULL CONSTRAINT PK_Products PRIMARY KEY,
    SubcategoryId int NOT NULL CONSTRAINT FK_Products_Subcategories REFERENCES dbo.Subcategories(Id),
    Name nvarchar(260) NOT NULL,
    Manufacturer nvarchar(120) NOT NULL,
    Description nvarchar(2000) NOT NULL,
    Composition nvarchar(2000) NOT NULL,
    ImageFile nvarchar(260) NULL,
    Price bigint NOT NULL CONSTRAINT CK_Products_Price CHECK (Price >= 0),
    CONSTRAINT UQ_Products_Name_Manufacturer UNIQUE (Name, Manufacturer)
);

CREATE TABLE dbo.Sizes (
    Id int NOT NULL CONSTRAINT PK_Sizes PRIMARY KEY,
    Label nvarchar(20) NOT NULL CONSTRAINT UQ_Sizes_Label UNIQUE
);

CREATE TABLE dbo.Stock (
    Id int NOT NULL CONSTRAINT PK_Stock PRIMARY KEY,
    ProductId int NOT NULL CONSTRAINT FK_Stock_Products REFERENCES dbo.Products(Id),
    SizeId int NOT NULL CONSTRAINT FK_Stock_Sizes REFERENCES dbo.Sizes(Id),
    Quantity int NOT NULL CONSTRAINT CK_Stock_Quantity CHECK (Quantity >= 0),
    CONSTRAINT UQ_Stock_Product_Size UNIQUE (ProductId, SizeId)
);

CREATE TABLE dbo.Orders (
    Id int IDENTITY(1,1) NOT NULL CONSTRAINT PK_Orders PRIMARY KEY,
    UserId int NOT NULL CONSTRAINT FK_Orders_Users REFERENCES dbo.Users(Id),
    OrderDate date NOT NULL
);

CREATE TABLE dbo.OrderLines (
    OrderId int NOT NULL CONSTRAINT FK_OrderLines_Orders REFERENCES dbo.Orders(Id) ON DELETE CASCADE,
    StockId int NOT NULL CONSTRAINT FK_OrderLines_Stock REFERENCES dbo.Stock(Id),
    Quantity int NOT NULL CONSTRAINT CK_OrderLines_Quantity CHECK (Quantity > 0),
    UnitPrice bigint NOT NULL CONSTRAINT CK_OrderLines_UnitPrice CHECK (UnitPrice >= 0),
    CONSTRAINT PK_OrderLines PRIMARY KEY (OrderId, StockId)
);

CREATE INDEX IX_Orders_OrderDate ON dbo.Orders(OrderDate);
CREATE INDEX IX_OrderLines_StockId ON dbo.OrderLines(StockId);
```

</details>

## 2. Указать строку подключения

Создайте файл `%LOCALAPPDATA%\ChudoObuv2027\connection.txt`. В нём должна быть одна строка. Пример для локального **SQL Server Express** и входа Windows:

```text
Server=localhost\SQLEXPRESS;Database=ChudoObuv2027;Integrated Security=True;Encrypt=True;TrustServerCertificate=False;Connect Timeout=8
```

Если SQL Server у тебя в колледже, подставь точные **имя сервера** (или `имя\экземпляр`, как в SSMS) и **имя базы**, к которым у твоей учётной записи есть доступ. Если сервер использует порт, формат SQL Server: `tcp:ИМЯ_СЕРВЕРА,ПОРТ`. В GitHub выкладывайте только `connection.example.txt`, без действующей строки входа и пароля. Эквивалент для сценария запуска: переменная окружения `CHUDOOBUV_SQLSERVER` имеет приоритет над файлом.

Если подключение ругается на недоверенный сертификат, сначала проверьте имя сервера и попросите у администратора сертификат или параметры подключения. `TrustServerCertificate=True` годится только для **своего локального тестового экземпляра** с самоподписанным сертификатом, не для непроверенного общего сервера.

## 3. Запустить и проверить

Нажмите **F5**. Внутренние учебные логины приложения без пароля: `asidorova` (клиент), `papetrov` (менеджер), `isivanov` (администратор). Это не учётные записи SQL Server и не замена входу Windows.

- **Каталог:** фото, поиск, сортировка, категории, остатки в разрезе размеров и скидка 25%, если за предыдущий календарный месяц модель не заказывали.
- **Заказы:** корзина и подтверждение, списание и возврат остатков в транзакции. Администратор может изменить дату и удалить позицию. Учёт количества и цены защищён проверками и параметризованными запросами.
- **Статистика:** количество, выручка, средняя, максимальная и минимальная стоимость.

## Почему схема в 3НФ

Роли, категории, подкатегории и размеры хранятся отдельно. Остаток зависит от пары **модель + размер**; эту пару запрещено дублировать. В строке заказа ключ **номер заказа + товарная позиция**, а цена фиксируется на момент покупки, поэтому не зависит от последующего изменения цены модели. ФИО не дублируется в заказе, категория не дублируется в модели, общий итог вычисляется из строк. Внешние ключи не позволяют создать заказ без пользователя или строку без товарной позиции.

Иллюстрации и Excel взяты из [открытых приложений к учебному примеру](https://github.com/EdenwolfErdane/demo-exam2027/tree/main/downloads). [Методические рекомендации ИРПО](https://bom.firpo.ru/file/public/168035/Метод_рекомендации_СПО_09.02.07-2-2027.pdf).

### Проверки разработчика

`dotnet run --project Checks/Checks.csproj` без настройки проверяет чистый код. Для интеграционных проверок задайте `CHUDOOBUV_TEST_SQLSERVER` c доступом к отдельной, только что заполненной базе, имя которой оканчивается на `_Test`. Тесты создают и удаляют учебные заказы. Для снимков добавьте `-- screenshots` после опций запуска.
