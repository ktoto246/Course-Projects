# Дипломный проект — учет технических средств

Информационная система управления оборудованием, его состоянием и эксплуатацией.

## Возможности

- Вход в систему.
- Оборудование, категории и статусы.
- История перемещений и ремонтов.
- Аналитика затрат, состояния, загрузки и сроков.
- Сохранение изменений в базе, добавление и удаление записей.
- Формирование файлов Excel через ClosedXML.
- Отображение статистических графиков через LiveCharts.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `ClosedXML 0.105.0`, `LiveCharts.Wpf 0.9.7`, `LiveChartsCore.SkiaSharpView.WPF 2.0.2`, `Microsoft.EntityFrameworkCore.Design 9.0.10`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`, `Microsoft.EntityFrameworkCore.Tools 9.0.10`, `SkiaSharp.Views.WPF 3.119.2`.

## База данных

Имена баз в скриптах: `EquipmentAccountingDb`.
Таблицы схемы: `Cabinets`, `Categories`, `Departments`, `Employees`, `Equipments`, `MovementHistories`, `Positions`, `RepairHistories`, `Statuses`, `Users`.
SQL-файлы:

- [CreateDatabase.sql](<CreateDatabase.sql>)

## Структура приложения

- [LoginWindow.xaml](<WpfApp1/WpfApp1/LoginWindow.xaml>)
- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [AdminDashboardPage.xaml](<WpfApp1/WpfApp1/Pages/AdminDashboardPage.xaml>)
- [BatchesPage.xaml](<WpfApp1/WpfApp1/Pages/BatchesPage.xaml>)
- [CategoriesPage.xaml](<WpfApp1/WpfApp1/Pages/CategoriesPage.xaml>)
- [CategoryAnalyticsPage.xaml](<WpfApp1/WpfApp1/Pages/CategoryAnalyticsPage.xaml>)
- [ClientsPage.xaml](<WpfApp1/WpfApp1/Pages/ClientsPage.xaml>)
- [CropsPage.xaml](<WpfApp1/WpfApp1/Pages/CropsPage.xaml>)
- [DeadlinesAnalyticsPage.xaml](<WpfApp1/WpfApp1/Pages/DeadlinesAnalyticsPage.xaml>)
- [DictionariesPage.xaml](<WpfApp1/WpfApp1/Pages/DictionariesPage.xaml>)
- [EmployeesPage.xaml](<WpfApp1/WpfApp1/Pages/EmployeesPage.xaml>)
- [EquipmentsPage.xaml](<WpfApp1/WpfApp1/Pages/EquipmentsPage.xaml>)
- [FinancialAnalyticsPage.xaml](<WpfApp1/WpfApp1/Pages/FinancialAnalyticsPage.xaml>)
- [LabDashboardPage.xaml](<WpfApp1/WpfApp1/Pages/LabDashboardPage.xaml>)
- [LabTestsPage.xaml](<WpfApp1/WpfApp1/Pages/LabTestsPage.xaml>)
- [ManagerDashboardPage.xaml](<WpfApp1/WpfApp1/Pages/ManagerDashboardPage.xaml>)
- [MovementHistoryPage.xaml](<WpfApp1/WpfApp1/Pages/MovementHistoryPage.xaml>)
- [RenderedServicesPage.xaml](<WpfApp1/WpfApp1/Pages/RenderedServicesPage.xaml>)
- [RepairCostsAnalyticsPage.xaml](<WpfApp1/WpfApp1/Pages/RepairCostsAnalyticsPage.xaml>)
- [RepairHistoryPage.xaml](<WpfApp1/WpfApp1/Pages/RepairHistoryPage.xaml>)
- [ServicesPage.xaml](<WpfApp1/WpfApp1/Pages/ServicesPage.xaml>)
- [StatusAnalyticsPage.xaml](<WpfApp1/WpfApp1/Pages/StatusAnalyticsPage.xaml>)
- [StatusesPage.xaml](<WpfApp1/WpfApp1/Pages/StatusesPage.xaml>)
- [StoragesPage.xaml](<WpfApp1/WpfApp1/Pages/StoragesPage.xaml>)
- [WeigherDashboardPage.xaml](<WpfApp1/WpfApp1/Pages/WeigherDashboardPage.xaml>)
- [WorkloadAnalyticsPage.xaml](<WpfApp1/WpfApp1/Pages/WorkloadAnalyticsPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
