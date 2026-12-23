# Балашовский комбинат — учет отгрузки муки

Учет заказов и отгрузки продукции мукомольного предприятия.

## Возможности

- Клиенты и продукция.
- Мельницы.
- Заказы и их позиции.
- Сводная панель.
- Сохранение изменений в базе, добавление и удаление записей.
- Отображение статистических графиков через LiveCharts.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveCharts.Wpf 0.9.7`, `Microsoft.EntityFrameworkCore.SqlServer 8.0.6`, `Microsoft.EntityFrameworkCore.Tools 8.0.6`.

## База данных

Имена баз в скриптах: `BalashovMillDB`.
Таблицы схемы: `Clients`, `Mills`, `OrderDetails`, `Orders`, `Products`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [ClientPage.xaml](<WpfApp1/WpfApp1/Pages/ClientPage.xaml>)
- [DashboardPage.xaml](<WpfApp1/WpfApp1/Pages/DashboardPage.xaml>)
- [MillPage.xaml](<WpfApp1/WpfApp1/Pages/MillPage.xaml>)
- [OrderDetailPage.xaml](<WpfApp1/WpfApp1/Pages/OrderDetailPage.xaml>)
- [OrderPage.xaml](<WpfApp1/WpfApp1/Pages/OrderPage.xaml>)
- [ProductPage.xaml](<WpfApp1/WpfApp1/Pages/ProductPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
