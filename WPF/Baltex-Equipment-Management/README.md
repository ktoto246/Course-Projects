# БАЛТЕКС — учет оборудования

Система ведения производственного оборудования текстильного предприятия.

## Возможности

- Оборудование и производственные участки.
- Типы оборудования, статусы и производители.
- Сотрудники.
- Техническое обслуживание.
- Списание.
- Диаграммы.
- Сохранение изменений в базе, добавление и удаление записей.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveChartsCore.SkiaSharpView.WPF 2.0.4`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`, `Microsoft.EntityFrameworkCore.Tools 9.0.10`.

## База данных

Имена баз в скриптах: `BaltexEquipmentDB`.
Таблицы схемы: `Employees`, `Equipment`, `EquipmentStatuses`, `EquipmentTypes`, `MaintenanceRecords`, `Manufacturers`, `ProductionUnits`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [ChartsPage.xaml](<WpfApp1/WpfApp1/Pages/ChartsPage.xaml>)
- [EmployeesPage.xaml](<WpfApp1/WpfApp1/Pages/EmployeesPage.xaml>)
- [EquipmentPage.xaml](<WpfApp1/WpfApp1/Pages/EquipmentPage.xaml>)
- [EquipmentStatusesPage.xaml](<WpfApp1/WpfApp1/Pages/EquipmentStatusesPage.xaml>)
- [EquipmentTypesPage.xaml](<WpfApp1/WpfApp1/Pages/EquipmentTypesPage.xaml>)
- [MaintenancePage.xaml](<WpfApp1/WpfApp1/Pages/MaintenancePage.xaml>)
- [ManufacturersPage.xaml](<WpfApp1/WpfApp1/Pages/ManufacturersPage.xaml>)
- [ProductionUnitsPage.xaml](<WpfApp1/WpfApp1/Pages/ProductionUnitsPage.xaml>)
- [WriteOffPage.xaml](<WpfApp1/WpfApp1/Pages/WriteOffPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
