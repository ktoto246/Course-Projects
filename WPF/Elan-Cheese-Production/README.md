# Еланский сыродельный комбинат

Учет производства, хранения и контроля качества сыра.

## Возможности

- Сорта сыра и партии продукции.
- Камеры хранения.
- Сотрудники.
- Проверки качества.
- Отчеты.
- Сохранение изменений в базе, добавление и удаление записей.
- Отображение статистических графиков через LiveCharts.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveCharts.Wpf 0.9.7`, `Microsoft.EntityFrameworkCore 8.0.6`, `Microsoft.EntityFrameworkCore.SqlServer 8.0.6`, `Microsoft.EntityFrameworkCore.Tools 8.0.6`.

## База данных

Имена баз в скриптах: `ElanCheeseDB`.
Таблицы схемы: `CheeseBatches`, `CheeseVarieties`, `Employees`, `QualityInspections`, `StorageChambers`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [MainWindow.xaml](<ElanCheese/MainWindow.xaml>)
- [CheeseBatchesPage.xaml](<ElanCheese/Pages/CheeseBatchesPage.xaml>)
- [CheeseVarietiesPage.xaml](<ElanCheese/Pages/CheeseVarietiesPage.xaml>)
- [EmployeesPage.xaml](<ElanCheese/Pages/EmployeesPage.xaml>)
- [QualityInspectionsPage.xaml](<ElanCheese/Pages/QualityInspectionsPage.xaml>)
- [ReportsPage.xaml](<ElanCheese/Pages/ReportsPage.xaml>)
- [StorageChambersPage.xaml](<ElanCheese/Pages/StorageChambersPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте файл проекта .csproj в Visual Studio.
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
