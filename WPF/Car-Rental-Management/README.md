# Учет проката автомобилей

Автоматизация учета автомобильного проката.

## Возможности

- Автомобили и клиенты.
- Регистрация аренды.
- Учет происшествий.
- Статистика.
- Сохранение изменений в базе, добавление и удаление записей.
- Отображение статистических графиков через LiveCharts.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveCharts.Wpf 0.9.7`, `Microsoft.EntityFrameworkCore.Design 9.0.10`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`, `Microsoft.EntityFrameworkCore.Tools 9.0.10`.

## База данных

Имена баз в скриптах: `ПрокатАвтомобилей`.
Таблицы схемы: `Автомобили`, `Аренда`, `ДТП`, `Клиенты`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [CarsPage.xaml](<WpfApp1/WpfApp1/Pages/CarsPage.xaml>)
- [ClientsPage.xaml](<WpfApp1/WpfApp1/Pages/ClientsPage.xaml>)
- [CrashPage.xaml](<WpfApp1/WpfApp1/Pages/CrashPage.xaml>)
- [RentPage.xaml](<WpfApp1/WpfApp1/Pages/RentPage.xaml>)
- [StatisticsPage.xaml](<WpfApp1/WpfApp1/Pages/StatisticsPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
