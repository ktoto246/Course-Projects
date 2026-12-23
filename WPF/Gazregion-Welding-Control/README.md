# ГАЗРЕГИОН — учет сварочных работ

Система учета сварных соединений и контроля работ на трубопроводах.

## Возможности

- Трубопроводы и сварные стыки.
- Сварщики и сварочное оборудование.
- Регистрация проверок.
- Аналитика.
- Сохранение изменений в базе, добавление и удаление записей.
- Отображение статистических графиков через LiveCharts.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveCharts.Wpf 0.9.7`, `Microsoft.EntityFrameworkCore 8.0.0`, `Microsoft.EntityFrameworkCore.SqlServer 8.0.0`, `Microsoft.EntityFrameworkCore.Tools 8.0.0`.

## База данных

Имена баз в скриптах: `GasRegionDb`.
Таблицы схемы: `Inspections`, `Joints`, `Pipelines`, `Welders`, `WeldingMachines`.
SQL-файлы:

- [bd.sql](<bd.sql>)

## Структура приложения

- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [AnalyticsPage.xaml](<WpfApp1/WpfApp1/Pages/AnalyticsPage.xaml>)
- [InspectionsPage.xaml](<WpfApp1/WpfApp1/Pages/InspectionsPage.xaml>)
- [JointsPage.xaml](<WpfApp1/WpfApp1/Pages/JointsPage.xaml>)
- [PipelinesPage.xaml](<WpfApp1/WpfApp1/Pages/PipelinesPage.xaml>)
- [WeldersPage.xaml](<WpfApp1/WpfApp1/Pages/WeldersPage.xaml>)
- [WeldingMachinesPage.xaml](<WpfApp1/WpfApp1/Pages/WeldingMachinesPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
