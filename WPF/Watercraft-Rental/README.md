# Учет проката плавсредств

Система управления прокатом лодочной станции.

## Возможности

- Категории и плавсредства.
- Клиенты и сотрудники.
- Оформление аренды.
- Регистрация повреждений.
- Статистика.
- Сохранение изменений в базе, добавление и удаление записей.
- Формирование файлов Excel через ClosedXML.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `ClosedXML 0.105.0`, `LiveChartsCore.SkiaSharpView.WPF 2.0.1`, `Microsoft.EntityFrameworkCore.Design 9.0.10`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`, `Microsoft.EntityFrameworkCore.Tools 9.0.10`.

## База данных

Таблицы схемы: `Аренда`, `Категории`, `Клиенты`, `Плавсредства`, `Поломки`, `Сотрудники`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [MainWindow.xaml](<WpfApp1/MainWindow.xaml>)
- [CategoriesPage.xaml](<WpfApp1/Pages/CategoriesPage.xaml>)
- [ClientsPage.xaml](<WpfApp1/Pages/ClientsPage.xaml>)
- [DamagesPage.xaml](<WpfApp1/Pages/DamagesPage.xaml>)
- [EmployeesPage.xaml](<WpfApp1/Pages/EmployeesPage.xaml>)
- [RentalsPage.xaml](<WpfApp1/Pages/RentalsPage.xaml>)
- [StatisticsPage.xaml](<WpfApp1/Pages/StatisticsPage.xaml>)
- [WatercraftsPage.xaml](<WpfApp1/Pages/WatercraftsPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
