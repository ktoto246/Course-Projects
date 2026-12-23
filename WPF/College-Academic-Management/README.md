# БТМСХ — управление учебным процессом

Учет учебного процесса техникума.

## Возможности

- Группы и кураторы.
- Студенты и зачетные книжки.
- Преподаватели и дисциплины.
- Расписание занятий.
- Журнал посещаемости и оценок.
- Статистика численности и успеваемости.
- Добавление, редактирование и удаление записей в связанных справочниках.
- Графики численности и среднего балла.

## Технологии

- C#, WPF, XAML, net8.0-windows.
- Entity Framework Core для доступа к данным.
- Microsoft SQL Server.
- NuGet-зависимости: `LiveCharts.Wpf 0.9.7`, `Microsoft.EntityFrameworkCore.Design 9.0.10`, `Microsoft.EntityFrameworkCore.SqlServer 9.0.10`, `Microsoft.EntityFrameworkCore.Tools 9.0.10`.

## База данных

Имена баз в скриптах: `CollegeDB`.
Таблицы схемы: `Attendance`, `Groups`, `Schedule`, `Students`, `Subjects`, `Teachers`.
SQL-файлы:

- [SQLQuery1.sql](<SQLQuery1.sql>)

## Структура приложения

- [GroupsPage.xaml](<WpfApp1/WpfApp1/GroupsPage.xaml>)
- [JournalPage.xaml](<WpfApp1/WpfApp1/JournalPage.xaml>)
- [MainWindow.xaml](<WpfApp1/WpfApp1/MainWindow.xaml>)
- [SchedulePage.xaml](<WpfApp1/WpfApp1/SchedulePage.xaml>)
- [StatsPage.xaml](<WpfApp1/WpfApp1/StatsPage.xaml>)
- [StudentsPage.xaml](<WpfApp1/WpfApp1/StudentsPage.xaml>)
- [SubjectsPage.xaml](<WpfApp1/WpfApp1/SubjectsPage.xaml>)
- [TeachersPage.xaml](<WpfApp1/WpfApp1/TeachersPage.xaml>)

## Запуск

1. Установите Visual Studio с рабочей нагрузкой разработки классических приложений .NET и подходящий SDK (net8.0-windows).
2. Подготовьте SQL Server и выполните SQL-файлы проекта в SQL Server Management Studio.
3. Откройте решение Visual Studio: [WpfApp1.sln](<WpfApp1/WpfApp1.sln>).
4. Восстановите NuGet-пакеты, проверьте локальные параметры подключения к базе данных и запустите приложение клавишей F5.

Описание подготовлено по исходному коду, XAML и SQL-схеме. Запуск приложения с локальной базой данных не проверялся.
