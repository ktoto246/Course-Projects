# Алфавит — управление услугами и заказами

Информационная система учета клиентов, услуг и заказов организации.

## Возможности

- Клиенты и сотрудники.
- Каталог услуг.
- Оформление заказов и их позиций.
- Статистика.
- Сохранение изменений в базе, добавление и удаление записей.
- Отображение статистических графиков через LiveCharts.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveCharts.Wpf 0.9.7`, `Microsoft.EntityFrameworkCore 9.0.10`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`.

## База данных

Имена баз в скриптах: `Алфавит`.
Таблицы схемы: `Clients`, `Employees`, `Order_Details`, `Orders`, `Services`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [ClientWindow.xaml](<WpfApp1/WpfApp1/ClientWindow.xaml>)
- [ClientsPage.xaml](<WpfApp1/WpfApp1/ClientsPage.xaml>)
- [EmployeeWindow.xaml](<WpfApp1/WpfApp1/EmployeeWindow.xaml>)
- [EmployeesPage.xaml](<WpfApp1/WpfApp1/EmployeesPage.xaml>)
- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [OrderDetailWindow.xaml](<WpfApp1/WpfApp1/OrderDetailWindow.xaml>)
- [OrderWindow.xaml](<WpfApp1/WpfApp1/OrderWindow.xaml>)
- [OrdersPage.xaml](<WpfApp1/WpfApp1/OrdersPage.xaml>)
- [ServiceWindow.xaml](<WpfApp1/WpfApp1/ServiceWindow.xaml>)
- [ServicesPage.xaml](<WpfApp1/WpfApp1/ServicesPage.xaml>)
- [StatsPage.xaml](<WpfApp1/WpfApp1/StatsPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
