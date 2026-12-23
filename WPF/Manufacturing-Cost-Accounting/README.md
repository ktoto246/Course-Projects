# Учет себестоимости продукции

Расчетно-учетная система для анализа производственных затрат.

## Возможности

- Материалы.
- Продукция.
- Состав продукции.
- Трудозатраты.
- Сводная панель себестоимости.
- Сохранение изменений в базе, добавление и удаление записей.
- Отображение статистических графиков через LiveCharts.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveCharts.Wpf 0.9.7`, `Microsoft.EntityFrameworkCore.SqlServer 8.0.13`, `Microsoft.EntityFrameworkCore.Tools 8.0.13`.

## База данных

Таблицы схемы: `Материалы`, `Продукция`, `Состав_Продукции`, `Трудозатраты`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [CompositionPage.xaml](<WpfApp1/WpfApp1/Pages/CompositionPage.xaml>)
- [DashboardPage.xaml](<WpfApp1/WpfApp1/Pages/DashboardPage.xaml>)
- [LaborPage.xaml](<WpfApp1/WpfApp1/Pages/LaborPage.xaml>)
- [MaterialsPage.xaml](<WpfApp1/WpfApp1/Pages/MaterialsPage.xaml>)
- [ProductsPage.xaml](<WpfApp1/WpfApp1/Pages/ProductsPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
