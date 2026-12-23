# ООО БМТК — АРМ техосмотра

Автоматизированное рабочее место пункта технического осмотра транспортных средств.

## Возможности

- Клиенты и транспортные средства.
- Сотрудники.
- Услуги.
- Регистрация техосмотров.
- Статистика.
- Сохранение изменений в базе, добавление и удаление записей.
- Отображение статистических графиков через LiveCharts.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveCharts.Wpf 0.9.7`, `Microsoft.EntityFrameworkCore 9.0.10`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`.

## База данных

Имена баз в скриптах: `BMTC_DB`.
Таблицы схемы: `Clients`, `Employees`, `Inspections`, `Services`, `Vehicles`.
SQL-файлы:

- [bd.sql](<bd.sql>)

## Структура приложения

- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [ClientsPage.xaml](<WpfApp1/WpfApp1/Pages/ClientsPage.xaml>)
- [EmployeesPage.xaml](<WpfApp1/WpfApp1/Pages/EmployeesPage.xaml>)
- [InspectionsPage.xaml](<WpfApp1/WpfApp1/Pages/InspectionsPage.xaml>)
- [ServicesPage.xaml](<WpfApp1/WpfApp1/Pages/ServicesPage.xaml>)
- [StatsPage.xaml](<WpfApp1/WpfApp1/Pages/StatsPage.xaml>)
- [VehiclesPage.xaml](<WpfApp1/WpfApp1/Pages/VehiclesPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
