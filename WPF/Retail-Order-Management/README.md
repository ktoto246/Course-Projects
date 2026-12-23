# Управление розничной торговлей

Административная система учета ассортимента и заказов.

## Возможности

- Категории и товары.
- Покупатели и сотрудники.
- Заказы и их позиции.
- Аналитика.
- Сохранение изменений в базе, добавление и удаление записей.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveChartsCore.SkiaSharpView.WPF 2.0.2`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`, `Microsoft.EntityFrameworkCore.Tools 9.0.10`, `SkiaSharp 3.119.2`, `SkiaSharp.NativeAssets.Win32 3.119.2`.

## База данных

Имена баз в скриптах: `RetailDB`.
Таблицы схемы: `Categories`, `Customers`, `Employees`, `OrderItems`, `Orders`, `Products`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [AnalyticsPage.xaml](<WpfApp1/WpfApp1/Pages/AnalyticsPage.xaml>)
- [CategoriesPage.xaml](<WpfApp1/WpfApp1/Pages/CategoriesPage.xaml>)
- [CustomersPage.xaml](<WpfApp1/WpfApp1/Pages/CustomersPage.xaml>)
- [EmployeesPage.xaml](<WpfApp1/WpfApp1/Pages/EmployeesPage.xaml>)
- [OrderItemsPage.xaml](<WpfApp1/WpfApp1/Pages/OrderItemsPage.xaml>)
- [OrdersPage.xaml](<WpfApp1/WpfApp1/Pages/OrdersPage.xaml>)
- [ProductsPage.xaml](<WpfApp1/WpfApp1/Pages/ProductsPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
