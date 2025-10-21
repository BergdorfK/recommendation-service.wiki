Welcome to the recommendation-service wiki!
1. Общая информация

Название проекта: Recommendation Service

Назначение: Сервис для генерации рекомендаций финансовых продуктов пользователям на основе их транзакций и динамических правил.

Технологии:

Java 17

Spring Boot 3.5.3

Spring Data JPA

Spring Data JDBC

PostgreSQL (основная БД)

H2 (встраиваемая БД для пользователей бота)

Liquibase (миграции БД)

Caffeine (кеширование)

TelegramBots API

Maven

2. Архитектура

2.1. Структура проекта

com.starbank.recommendation_service: Корневой пакет.

bot.TelegramBot: Реализация телеграм-бота (TelegramLongPollingBot).

config.DataSourceConfig: Настройка rulesDataSource, rulesLiquibase, rulesEntityManagerFactory, rulesTransactionManager для PostgreSQL.

config.H2Config: Настройка h2DataSource, h2EntityManagerFactory, h2TransactionManager для H2.

controller / management: Контроллеры для /management эндпоинтов.

dynamic: Пакет, связанный с динамическими правилами.

model.DynamicRule, DynamicRuleStat: JPA-сущности для PostgreSQL.

repository.DynamicRuleRepository, RuleStatsRepository: JPA-репозитории для PostgreSQL.

service.DynamicRuleService, RuleStatsService: Сервисы для работы с правилами и статистикой.

eval.RuleEvaluator: Класс для оценки правил.

controller.RuleStatsController: Контроллер для /rule/stats.

dto: Классы данных (DTO).

knowledge: Пакет для доступа к данным транзакций/продуктов.

KnowledgeRepository: Интерфейс.

KnowledgeRepositoryImpl: Реализация через Spring Data JDBC.

KnowledgeRepositoryCached: Кеширующий декоратор через Caffeine.

model.UserH2: JPA-сущность для H2.

repository.UserH2Repository: JPA-репозиторий для H2.

service.RecommendationService: Основной сервис, генерирующий рекомендации.

RecommendationServiceApplication: Класс запуска приложения.

2.2. Настройка DataSource и JPA

PostgreSQL (правила, транзакции, статистика):

Используется rules.datasource.* из application.properties.

DataSourceConfig.java:

rulesDataSource (аннотирован @Primary).

rulesLiquibase (использует rulesDataSource, changeLog = "classpath:/db/changelog/changelog-master.xml")
.
rulesEntityManagerFactory (аннотирован @Primary, использует rulesDataSource, сканирует com.starbank.recommendation_service.dynamic.model).

rulesTransactionManager (аннотирован @Primary).

@EnableJpaRepositories(basePackages = "com.starbank.recommendation_service.dynamic.repository", ...) указывает на rulesEntityManagerFactory.

H2 (пользователи бота):

Используется h2.datasource.* из application.properties.

H2Config.java:

h2DataSource (НЕ @Primary).

h2EntityManagerFactory (НЕ @Primary, использует h2DataSource, сканирует com.starbank.recommendation_service.model).

h2TransactionManager (НЕ @Primary).

@EnableJpaRepositories(basePackages = "com.starbank.recommendation_service.repository", ...) указывает на h2EntityManagerFactory.

2.3. Liquibase

Цель: Управление схемой БД PostgreSQL.

Файл миграций: src/main/resources/db/changelog/changelog-master.xml.

Подключение: Через rulesLiquibase в DataSourceConfig.java к rulesDataSource.

Пример содержимого миграции (из логов):

Создание таблиц dynamic_rule, dynamic_rule_stats.

Добавление внешнего ключа fk_rule_stats_rule (таблица dynamic_rule_stats -> dynamic_rule).

2.4. Кеширование (Caffeine)

Цель: Ускорить доступ к данным из KnowledgeRepository.

Реализация: KnowledgeRepositoryCached оборачивает KnowledgeRepositoryImpl.

Кеши:

userOfCache: Кеширует результаты userOf(UUID userId, String productType).

sumCache: Кеширует результаты sumByProductAndTxnKind(UUID userId, String productType, String txnKind).

(Возможны другие кеши, если были добавлены позже).

Интервал очистки: 10 минут (Duration.ofMinutes(10)).

Метод очистки: POST /management/clear-caches вызывает KnowledgeRepositoryCached.clear().


Диаграмма вариантов использования:
<img width="1909" height="505" alt="image" src="https://github.com/user-attachments/assets/b31ef686-8093-435a-b582-f470017b93fc" />

Диаграмма компонентов
<img width="1920" height="667" alt="image" src="https://github.com/user-attachments/assets/4ec70675-fb60-4b76-96cc-ab7ec807f1eb" />

Диаграмма деятельности: Выдача рекомендаций

<img width="605" height="914" alt="image" src="https://github.com/user-attachments/assets/5797118e-7c58-4b3a-a885-31e780779b8e" />


**User Stories**
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:\Users\User\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\User\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:204;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{border:.5pt solid windowtext;}
-->

</head>

<body link="#0563C1" vlink="#954F72">


ID | User Story | Актор | Статус
-- | -- | -- | --
US-001 | Как пользователь, я   хочу получать рекомендации по продуктам на основе моей активности, чтобы быть   в курсе подходящих предложений. | Пользователь (через   API / Telegram-бота) | Реализовано
US-002 | Как менеджер, я хочу   иметь возможность создавать, редактировать и удалять динамические правила   рекомендаций, чтобы адаптировать предложения под бизнес-цели. | Менеджер | Реализовано
US-003 | Как менеджер, я хочу   видеть статистику срабатываний динамических правил, чтобы анализировать   эффективность рекомендаций. | Менеджер | Реализовано
US-004 | Как пользователь, я   хочу получать рекомендации через Telegram-бота, чтобы удобно   взаимодействовать с сервисом. | Пользователь   (Telegram-бот) | Реализовано
US-005 | Как администратор   системы, я хочу иметь возможность сбросить кеш рекомендаций, чтобы обеспечить   актуальность данных. | Внешняя система /   Администратор | Реализовано
US-006 | Как администратор   системы, я хочу получать информацию о сервисе (имя, версия), чтобы управлять   им в инфраструктуре. | Внешняя система | Реализовано



</body>

</html>

**Нефункциональные требования**
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:\Users\User\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\User\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:204;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
-->

</head>

<body link="#0563C1" vlink="#954F72">


ID | Требование
-- | --
NFR-001 | Сервис должен быть   способен обрабатывать запросы на рекомендации с задержкой не более 2 секунд   при нормальной нагрузке.
NFR-002 | Сервис должен быть   доступен 99.9% времени в месяц.
NFR-003 | Кеширование данных   транзакций должно уменьшать количество обращений к БД не менее чем на 50%.
NFR-004 | Приложение должно   использовать безопасные методы аутентификации при подключении к БД и Telegram   API.
NFR-005 | Логи приложения   должны содержать достаточно информации для диагностики ошибок и аудита.



</body>

</html>

**Таблица отслеживания статуса реализации требования**
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:\Users\User\AppData\Local\Temp\msohtmlclip1\01\clip.htm">
<link rel=File-List
href="file:///C:\Users\User\AppData\Local\Temp\msohtmlclip1\01\clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:204;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
-->

</head>

<body link="#0563C1" vlink="#954F72">


ID Требования | Issue на GitHub | Merge Request | Ветка | Статус
-- | -- | -- | -- | --
US-001 | #1 | !1 | feature/recommendations-api | Закрыто
US-002 | #2 | !2 | feature/dynamic-rules | Закрыто
US-003 | #3 | !3 | feature/rule-stats | Закрыто
US-004 | #4 | !4 | feature/telegram-bot | Закрыто
US-005 | #5 | !5 | feature/cache-management | Закрыто
US-006 | #6 | !6 | feature/management-info | Закрыто
NFR-001 | #7 | !7 | perf/cache-optimization | Закрыто
NFR-002 | #8 | !8 | ops/monitoring | Закрыто
NFR-003 | #7 (см. выше) | !7 | perf/cache-optimization | Закрыто
NFR-004 | #9 | !9 | sec/auth-config | Закрыто
NFR-005 | #10 | !10 | ops/logging | Закрыто



</body>

</html>

