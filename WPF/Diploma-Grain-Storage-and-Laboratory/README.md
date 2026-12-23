# Дипломный проект — хлебная база

Система автоматизации приемки и хранения зерна, лабораторного контроля и оказания услуг.

## Возможности

- Авторизация и рабочие панели по ролям.
- Клиенты и сотрудники.
- Культуры, партии и хранилища.
- Лабораторные исследования.
- Услуги и их оказание.
- Сохранение изменений в базе, добавление и удаление записей.
- Отображение статистических графиков через LiveCharts.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `EPPlus 8.5.4`, `LiveCharts 0.9.7`, `LiveCharts.Wpf 0.9.7`, `Microsoft.EntityFrameworkCore.Design 9.0.10`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`, `Microsoft.EntityFrameworkCore.Tools 9.0.10`.

## База данных

Имена баз в скриптах: `BalashovBreadBaseDB`.
Таблицы схемы: `Клиенты`, `Лабораторные_Анализы`, `Оказанные_Услуги`, `Партии_Зерна`, `Склады`, `Сотрудники`, `Справочник_Культур`, `Услуги`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [LoginWindow.xaml](<WpfApp1/WpfApp1/LoginWindow.xaml>)
- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [AdminDashboardPage.xaml](<WpfApp1/WpfApp1/Pages/AdminDashboardPage.xaml>)
- [BatchesPage.xaml](<WpfApp1/WpfApp1/Pages/BatchesPage.xaml>)
- [ClientsPage.xaml](<WpfApp1/WpfApp1/Pages/ClientsPage.xaml>)
- [CropsPage.xaml](<WpfApp1/WpfApp1/Pages/CropsPage.xaml>)
- [EmployeesPage.xaml](<WpfApp1/WpfApp1/Pages/EmployeesPage.xaml>)
- [LabDashboardPage.xaml](<WpfApp1/WpfApp1/Pages/LabDashboardPage.xaml>)
- [LabTestsPage.xaml](<WpfApp1/WpfApp1/Pages/LabTestsPage.xaml>)
- [ManagerDashboardPage.xaml](<WpfApp1/WpfApp1/Pages/ManagerDashboardPage.xaml>)
- [RenderedServicesPage.xaml](<WpfApp1/WpfApp1/Pages/RenderedServicesPage.xaml>)
- [ServicesPage.xaml](<WpfApp1/WpfApp1/Pages/ServicesPage.xaml>)
- [StoragesPage.xaml](<WpfApp1/WpfApp1/Pages/StoragesPage.xaml>)
- [WeigherDashboardPage.xaml](<WpfApp1/WpfApp1/Pages/WeigherDashboardPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
