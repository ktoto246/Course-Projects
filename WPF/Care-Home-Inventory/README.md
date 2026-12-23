# Балашовский дом-интернат — учет инвентаря

Приложение учета имущества и его выдачи проживающим и сотрудникам.

## Возможности

- Категории и предметы инвентаря.
- Сотрудники и проживающие.
- Журнал выдачи.
- Аналитика.
- Сохранение изменений в базе, добавление и удаление записей.
- Отображение статистических графиков через LiveCharts.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveCharts.Wpf 0.9.7`, `Microsoft.EntityFrameworkCore 9.0.10`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`.

## База данных

Имена баз в скриптах: `Balashov_BoardingHouse`.
Таблицы схемы: `Categories`, `Employees`, `IssuanceLog`, `Items`, `Residents`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [AnalyticsPage.xaml](<WpfApp1/WpfApp1/AnalyticsPage.xaml>)
- [CategoriesPage.xaml](<WpfApp1/WpfApp1/CategoriesPage.xaml>)
- [EmployeesPage.xaml](<WpfApp1/WpfApp1/EmployeesPage.xaml>)
- [IssuanceLogPage.xaml](<WpfApp1/WpfApp1/IssuanceLogPage.xaml>)
- [ItemsPage.xaml](<WpfApp1/WpfApp1/ItemsPage.xaml>)
- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [ResidentsPage.xaml](<WpfApp1/WpfApp1/ResidentsPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
