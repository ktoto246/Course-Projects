# Учет IT-активов

Управление оборудованием, программным обеспечением и рабочими местами организации.

## Возможности

- Подразделения и рабочие места.
- Аппаратное обеспечение.
- Программное обеспечение.
- Учет установок.
- Сводная панель.
- Сохранение изменений в базе, добавление и удаление записей.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveChartsCore.SkiaSharpView 2.0.2`, `LiveChartsCore.SkiaSharpView.WPF 2.0.2`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`, `Microsoft.EntityFrameworkCore.Tools 9.0.10`, `SkiaSharp 3.119.2`, `SkiaSharp.Views.WPF 3.119.2`.

## База данных

Имена баз в скриптах: `AssetDB`.
Таблицы схемы: `АппаратноеОбеспечение`, `Отделы`, `ПрограммноеОбеспечение`, `РабочиеМеста`, `УстановкиПО`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [MainWindow.xaml](<WpfApp2/WpfApp2/MainWindow.xaml>)
- [DashboardPage.xaml](<WpfApp2/WpfApp2/Pages/DashboardPage.xaml>)
- [DepartmentsPage.xaml](<WpfApp2/WpfApp2/Pages/DepartmentsPage.xaml>)
- [HardwarePage.xaml](<WpfApp2/WpfApp2/Pages/HardwarePage.xaml>)
- [InstallationsPage.xaml](<WpfApp2/WpfApp2/Pages/InstallationsPage.xaml>)
- [SoftwarePage.xaml](<WpfApp2/WpfApp2/Pages/SoftwarePage.xaml>)
- [WorkplacesPage.xaml](<WpfApp2/WpfApp2/Pages/WorkplacesPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp2.sln](<WpfApp2/WpfApp2.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
