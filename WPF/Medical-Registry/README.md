# МЕД-РЕГИСТР — регистратура

Учебная система регистрации медицинских приемов.

## Возможности

- Пациенты.
- Врачи и специализации.
- Запись на прием.
- Статистика.
- Сохранение изменений в базе, добавление и удаление записей.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveChartsCore.SkiaSharpView.WPF 2.0.2`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`, `Microsoft.EntityFrameworkCore.Tools 9.0.10`.

## База данных

Имена баз в скриптах: `Регистратура_БД`.
Таблицы схемы: `Врачи`, `Пациенты`, `Приемы`, `Специальности`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [AppointmentsPage.xaml](<WpfApp1/WpfApp1/Pages/AppointmentsPage.xaml>)
- [DoctorsPage.xaml](<WpfApp1/WpfApp1/Pages/DoctorsPage.xaml>)
- [PatientsPage.xaml](<WpfApp1/WpfApp1/Pages/PatientsPage.xaml>)
- [SpecializationsPage.xaml](<WpfApp1/WpfApp1/Pages/SpecializationsPage.xaml>)
- [StatisticsPage.xaml](<WpfApp1/WpfApp1/Pages/StatisticsPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
