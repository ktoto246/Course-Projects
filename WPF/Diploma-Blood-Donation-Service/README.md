# Дипломный проект — служба крови

Информационная система центра донорства и заготовки компонентов крови.

## Возможности

- Авторизация и учет сотрудников.
- Доноры и медицинские осмотры.
- Донации и компоненты крови.
- Лабораторные исследования.
- Карантин плазмы.
- Реципиенты, выдача компонентов и отчеты.
- Сохранение изменений в базе, добавление и удаление записей.
- Формирование файлов Excel через ClosedXML.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `ClosedXML 0.105.0`, `LiveChartsCore.SkiaSharpView.WPF 2.0.4`, `Microsoft.EntityFrameworkCore.Design 9.0.10`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`, `Microsoft.EntityFrameworkCore.Tools 9.0.10`, `SkiaSharp 3.119.4`, `SkiaSharp.NativeAssets.Win32 3.119.4`, `SkiaSharp.Views.WPF 3.119.4`.

## База данных

Имена баз в скриптах: `BloodBank`.
Таблицы схемы: `AuditLog`, `BloodComponents`, `ComponentIssues`, `Donations`, `Donors`, `Employees`, `LaboratoryTests`, `MedicalExams`, `PlasmaQuarantine`, `Recipients`.
SQL-файлы:

- [bd.sql](<bd.sql>)

## Структура приложения

- [LoginWindow.xaml](<WpfApp1/WpfApp1/LoginWindow.xaml>)
- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [BloodComponentsPage.xaml](<WpfApp1/WpfApp1/Pages/BloodComponentsPage.xaml>)
- [ComponentIssuesPage.xaml](<WpfApp1/WpfApp1/Pages/ComponentIssuesPage.xaml>)
- [DonationsPage.xaml](<WpfApp1/WpfApp1/Pages/DonationsPage.xaml>)
- [DonorsPage.xaml](<WpfApp1/WpfApp1/Pages/DonorsPage.xaml>)
- [EmployeesPage.xaml](<WpfApp1/WpfApp1/Pages/EmployeesPage.xaml>)
- [LaboratoryTestsPage.xaml](<WpfApp1/WpfApp1/Pages/LaboratoryTestsPage.xaml>)
- [MedicalExamsPage.xaml](<WpfApp1/WpfApp1/Pages/MedicalExamsPage.xaml>)
- [PlasmaQuarantinePage.xaml](<WpfApp1/WpfApp1/Pages/PlasmaQuarantinePage.xaml>)
- [RecipientsPage.xaml](<WpfApp1/WpfApp1/Pages/RecipientsPage.xaml>)
- [ReportsPage.xaml](<WpfApp1/WpfApp1/Pages/ReportsPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
