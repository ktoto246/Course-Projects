# Балашовский комбинат — лабораторный контроль

Система учета поступающих партий зерна и результатов лабораторных исследований.

## Возможности

- Поставщики и партии сырья.
- Сотрудники лаборатории.
- Показатели качества.
- Регистрация анализов.
- Сводная панель.
- Сохранение изменений в базе, добавление и удаление записей.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveChartsCore.SkiaSharpView.WPF 2.0.4`, `Microsoft.EntityFrameworkCore 9.0.10`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`.

## База данных

Имена баз в скриптах: `BalashovGrainQualityDB`.
Таблицы схемы: `AnalysisLog`, `GrainBatches`, `LaboratoryStaff`, `QualityIndicators`, `Suppliers`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [AnalysisEditWindow.xaml](<WpfApp1/WpfApp1/AnalysisEditWindow.xaml>)
- [AnalysisPage.xaml](<WpfApp1/WpfApp1/AnalysisPage.xaml>)
- [BatchEditWindow.xaml](<WpfApp1/WpfApp1/BatchEditWindow.xaml>)
- [BatchesPage.xaml](<WpfApp1/WpfApp1/BatchesPage.xaml>)
- [DashboardPage.xaml](<WpfApp1/WpfApp1/DashboardPage.xaml>)
- [IndicatorEditWindow.xaml](<WpfApp1/WpfApp1/IndicatorEditWindow.xaml>)
- [IndicatorsPage.xaml](<WpfApp1/WpfApp1/IndicatorsPage.xaml>)
- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [StaffEditWindow.xaml](<WpfApp1/WpfApp1/StaffEditWindow.xaml>)
- [StaffPage.xaml](<WpfApp1/WpfApp1/StaffPage.xaml>)
- [SupplierEditWindow.xaml](<WpfApp1/WpfApp1/SupplierEditWindow.xaml>)
- [SuppliersPage.xaml](<WpfApp1/WpfApp1/SuppliersPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
