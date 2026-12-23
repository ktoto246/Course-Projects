# Магнит Семейный — товарный учет

Система учета товаров и поставок розничного магазина.

## Возможности

- Категории и товары.
- Поставщики и сотрудники.
- Поставки.
- Диаграммы.
- Сохранение изменений в базе, добавление и удаление записей.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveChartsCore.SkiaSharpView.WPF 2.0.5`, `Microsoft.EntityFrameworkCore 9.0.10`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`.

## База данных

Имена баз в скриптах: `MagnitDeliveryDB`.
Таблицы схемы: `Categories`, `Deliveries`, `Employees`, `Products`, `Suppliers`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [CategoriesPage.xaml](<WpfApp1/WpfApp1/CategoriesPage.xaml>)
- [ChartsPage.xaml](<WpfApp1/WpfApp1/ChartsPage.xaml>)
- [DeliveriesPage.xaml](<WpfApp1/WpfApp1/DeliveriesPage.xaml>)
- [EmployeesPage.xaml](<WpfApp1/WpfApp1/EmployeesPage.xaml>)
- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [ProductsPage.xaml](<WpfApp1/WpfApp1/ProductsPage.xaml>)
- [SuppliersPage.xaml](<WpfApp1/WpfApp1/SuppliersPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
