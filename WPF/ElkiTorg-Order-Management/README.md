# ЁлкиТорг — управление заказами

Система учета ассортимента и заказов торговой организации.

## Возможности

- Клиенты и товары.
- Заказы.
- Позиции заказов.
- Диаграммы.
- Сохранение изменений в базе, добавление и удаление записей.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveChartsCore.SkiaSharpView.WPF 2.0.4`, `Microsoft.EntityFrameworkCore 9.0.10`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`, `SkiaSharp 3.119.4`, `SkiaSharp.NativeAssets.Win32 3.119.4`.

## База данных

Имена баз в скриптах: `ЁлкиТорг`.
Таблицы схемы: `Clients`, `OrderDetails`, `Orders`, `Products`.
SQL-файлы:

- [SQLQuery2.sql](<SQLQuery2.sql>)

## Структура приложения

- [ChartsPage.xaml](<WpfApp1/WpfApp1/ChartsPage.xaml>)
- [ClientsPage.xaml](<WpfApp1/WpfApp1/ClientsPage.xaml>)
- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [OrderDetailsPage.xaml](<WpfApp1/WpfApp1/OrderDetailsPage.xaml>)
- [OrdersPage.xaml](<WpfApp1/WpfApp1/OrdersPage.xaml>)
- [ProductsPage.xaml](<WpfApp1/WpfApp1/ProductsPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
