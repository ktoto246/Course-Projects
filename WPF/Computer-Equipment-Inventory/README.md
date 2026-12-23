# Учет средств вычислительной техники

Учет инвентаря и состава компьютерной техники организации.

## Возможности

- Справочник типов техники.
- Персонал.
- Учет техники и комплектующих.
- Сводная панель инвентаря.
- Сохранение изменений в базе, добавление и удаление записей.
- Отображение статистических графиков через LiveCharts.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveCharts.Wpf 0.9.7`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`, `Microsoft.EntityFrameworkCore.Tools 9.0.10`.

## База данных

Имена баз в скриптах: `Учет_СВТ_Оптима`.
Таблицы схемы: `Комплектующие`, `Сотрудники`, `Техника`, `Типы_СВТ`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [ComponentsPage.xaml](<WpfApp1/WpfApp1/ComponentsPage.xaml>)
- [DashboardPage.xaml](<WpfApp1/WpfApp1/DashboardPage.xaml>)
- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [StaffPage.xaml](<WpfApp1/WpfApp1/StaffPage.xaml>)
- [TechPage.xaml](<WpfApp1/WpfApp1/TechPage.xaml>)
- [TypesPage.xaml](<WpfApp1/WpfApp1/TypesPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
