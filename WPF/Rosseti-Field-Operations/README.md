# Россети Волга — учет эксплуатационных работ

Система учета работ Прихоперского производственного отделения Саратовских распределительных сетей.

## Возможности

- Районы и бригады.
- Оборудование и справочники.
- Инциденты.
- Журналы работ.
- Сводная панель и отчеты.
- Сохранение изменений в базе, добавление и удаление записей.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveChartsCore.SkiaSharpView.WPF 2.0.4`, `Microsoft.EntityFrameworkCore.Design 9.0.10`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`.

## База данных

Имена баз в скриптах: `prikhoperskoe_po`.
Таблицы схемы: `brigades`, `districts`, `equipment_types`, `incidents`, `work_logs`, `workers`.
SQL-файлы:

- [SQLQuery2.sql](<SQLQuery2.sql>)

## Структура приложения

- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [BrigadesPage.xaml](<WpfApp1/WpfApp1/Pages/BrigadesPage.xaml>)
- [DashboardPage.xaml](<WpfApp1/WpfApp1/Pages/DashboardPage.xaml>)
- [DirectoriesPage.xaml](<WpfApp1/WpfApp1/Pages/DirectoriesPage.xaml>)
- [DistrictsPage.xaml](<WpfApp1/WpfApp1/Pages/DistrictsPage.xaml>)
- [EquipmentPage.xaml](<WpfApp1/WpfApp1/Pages/EquipmentPage.xaml>)
- [IncidentsPage.xaml](<WpfApp1/WpfApp1/Pages/IncidentsPage.xaml>)
- [ReportsPage.xaml](<WpfApp1/WpfApp1/Pages/ReportsPage.xaml>)
- [WorkLogsPage.xaml](<WpfApp1/WpfApp1/Pages/WorkLogsPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
