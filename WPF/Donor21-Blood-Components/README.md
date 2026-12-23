# Донор 21 — учет компонентов крови

Учет заготовки и состояния компонентов крови в донорском центре.

## Возможности

- Добавление донаций.
- Фильтрация компонентов и поиск по параметрам.
- Изменение статуса и обновление статусов компонентов крови.
- Поиск совместимых эритроцитов и плазмы по группе крови.
- Экспорт всех или отфильтрованных записей в CSV.

## Технологии

- C#, WPF, XAML, v4.7.2.
- Доступ к SQL Server через ADO.NET.
- Microsoft SQL Server.

## База данных

Таблицы схемы: `[Compatibility_Erythrocytes]`, `[Compatibility_Plasma]`, `[Edinica]`, `[Status]`.
SQL-файлы:

- [бд.sql](<бд.sql>)
- [зополнение.sql](<зополнение.sql>)
- [процедура.sql](<процедура.sql>)

## Структура приложения

- [AddDonationWindow.xaml](<WpfApp1/WpfApp1/AddDonationWindow.xaml>)
- [EditStatusWindow.xaml](<WpfApp1/WpfApp1/EditStatusWindow.xaml>)
- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [SearchWindow.xaml](<WpfApp1/WpfApp1/SearchWindow.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (v4.7.2).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
