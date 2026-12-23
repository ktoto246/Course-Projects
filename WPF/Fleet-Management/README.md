# Учет автотранспорта

Система учета использования и обслуживания автопарка.

## Возможности

- Справочник транспортных средств.
- Регистрация поездок.
- Учет ремонтов.
- Статистика.
- Сохранение изменений в базе, добавление и удаление записей.
- Отображение статистических графиков через LiveCharts.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveCharts 0.9.7`, `LiveCharts.Wpf 0.9.7`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`, `Microsoft.EntityFrameworkCore.Tools 9.0.10`.

## База данных

Имена баз в скриптах: `УчетАвтотранспорта`.
Таблицы схемы: `Автомобили`, `Автопробег`, `Плановые_Ремонты`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [RepairsPage.xaml](<WpfApp1/WpfApp1/Pages/RepairsPage.xaml>)
- [StatisticsPage.xaml](<WpfApp1/WpfApp1/Pages/StatisticsPage.xaml>)
- [TripsPage.xaml](<WpfApp1/WpfApp1/Pages/TripsPage.xaml>)
- [VehiclesPage.xaml](<WpfApp1/WpfApp1/Pages/VehiclesPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
