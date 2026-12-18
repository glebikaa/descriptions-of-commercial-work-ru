# 💼 Опыт работы

## 🏢 ( ### компания *** (nda) ###  ) 
**Frontend-разработчик (React / TypeScript)**

## 📌 Проект
**Система управления городской трамвайной сетью и подвижным составом**  
Крупное SPA с интерактивной картой для управления инфраструктурой, парком техники и администрированием в едином приложении:

- **Интерактивная карта** — общая карта сети с отображением транспорта, линий, маршрутов и инфраструктуры в реальном времени; взаимодействие с элементами и получение детализированной информации о состоянии системы и её элементов
- **Мониторинг и нотификация** — информация в реальном времени через WebSocket, история событий, отчёт о действиях в системе и детализация взаимодействий пользователей с системой
- **Инфраструктура и маршруты** — участки, петли, депо, стрелки и тупики, остановки, линии и маршруты: создание, редактирование, просмотр и управление связями между элементами системы
- **Подвижной состав и НСИ** — депо, трамваи, вагоны, справочники (модели вагонов), назначение водителей/операторов на трамваи
- **Расписание** — создание, редактирование, просмотр, настройка и управление системой согласно расписанию
- **Администрирование и аудит** — пользователи, роли, гибкий RBAC с разграничением по депо, журнал аудита и история изменений сущностей

---

## 🚀 Ключевой вклад

### Карта как архитектурный слой

- Спроектировал и изолировал адаптер поверх OpenLayers (`shared/lib/map`) с декларативным React API — вся работа с `ol` инкапсулирована в `shared` и не протекает в `features/widgets`
- Реализовал переиспользуемые примитивы карты: базовые, точечные и линейные слои, стилевые токены, автофокус на объектах, закреплённые и hover-тултипы, отображение координат курсора и индикацию загрузки тайлов
- Разработал интерактивные сценарии редактирования на карте: перетаскивание точек с динамическим обновлением связанных линий, постановку точек и синхронизацию карты с формами станций, линий, участков пути, маршрутов, стрелок, тупиков, депо и других сущностей — с учётом особенностей каждой сущности

### FSD, контракты и доменная логика

- Реализовал полноценные FSD-срезы (`entities` / `features` / `widgets` / `pages`) для станций, линий, участков пути, маршрутов, депо, трамваев, вагонов, справочников НСИ, пользователей и ролей
- Настроил Zod-контракты API, хуки TanStack Query и доменную бизнес-логику: правила для типов маршрутов и последовательности станций, ограничение выбора трамваев и операторов в рамках депо
- Настроил WebSocket-канал для мониторинга и нотификаций в реальном времени: подписка на события системы, обновление состояния элементов карты и уведомления пользователя
- Покрыл permissions все разделы; внедрил гранулярную проверку прав на уровне роутов (TanStack Router), режимов просмотра/редактирования и действий в таблицах, включая скоуп по депо

### UI-кит, таблицы и формы

- Развил внутренний UI-кит поверх Mantine (`UIDataTable`, контролируемые обёртки полей форм, шаблоны карточек/модалок, витрина `/uikit`)
- Реализовал продвинутые таблицы на TanStack Table: сохранение настроек колонок, сортировка, фильтрация, пагинация, выбор строк и массовое удаление (batch-операции)
- Унифицировал работу с формами через собственный хук `useAppForm` (React Hook Form + Zod) и подтверждение при несохранённых изменениях; синхронизировал фильтры, поиск и режимы редактирования с URL

### RBAC, аудит и история изменений

- Внедрил управление пользователями (создание, редактирование, блокировка/разблокировка) и групповое управление правами ролей
- Разработал журнал аудита и просмотр истории сущностей с таблицей изменённых полей

---

## 🎯 Ключевая направленность

> Enterprise GIS SPA · Feature-Sliced Design · Архитектура адаптера карт · RBAC и аудит  
> Продуктовая логика, где точность пространственных данных и границы прав доступа напрямую влияют на конфигурацию транспортной сети и работу парка

---

## 🛠 Технологический стек

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5.0-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Feature-Sliced](https://img.shields.io/badge/Feature_Sliced-0A1E3F?style=for-the-badge&logo=feature-sliced&logoColor=white)
![OpenLayers](https://img.shields.io/badge/OpenLayers-1F6B75?style=for-the-badge&logo=openlayers&logoColor=white)
![Mantine](https://img.shields.io/badge/Mantine-7.0-339AF0?style=for-the-badge&logo=mantine&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-5.0-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![TanStack Router](https://img.shields.io/badge/TanStack_Router-1.0-FFB443?style=for-the-badge&logo=reactrouter&logoColor=white)
![TanStack Table](https://img.shields.io/badge/TanStack_Table-8.0-FF4154?style=for-the-badge&logo=reacttable&logoColor=white)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-7.0-EC5990?style=for-the-badge&logo=reacthookform&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3.0-3E67B1?style=for-the-badge&logo=zod&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-1.6-5A29E4?style=for-the-badge&logo=axios&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-4.0-764ABC?style=for-the-badge&logo=zustand&logoColor=white)
![Day.js](https://img.shields.io/badge/Day.js-2.0-FF5F00?style=for-the-badge&logo=dayjs&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=for-the-badge&logo=websocket&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-8.0-F69220?style=for-the-badge&logo=pnpm&logoColor=white)

---

---

## 🏢 ( ### компания *** (nda) ###  ) 
**Frontend-разработчик (React / TypeScript)**

### 📌 Проект
**Операционная система для кассовых и ценностных хранилищ**  
Крупномасштабное SPA для ***, объединяющее четыре рабочих пространства в одном приложении:

**Оператор** — склад / касса / столы / кабинка: смены, процессы, поиск, таблицы, визуальный план помещения...
**НСИ** — валюты, номиналы, счета, документы, типы операций, оргструктура, оборудование...
**Администратор** — пользователи, роли, разрешения, аудит, мониторинг системы...
**Отчёты** — параметрическая генерация документов (PDF / Office(docs))

---

### 🚀 Ключевой вклад

- Реализовал полноценные слайсы по архитектуре FSD для типов и групп документов, операций, планов счетов, валют, номиналов, организационных единиц, клиентов и оборудования
- Внедрил контракты API на Zod, хуки React Query и CRUD-формы на React Hook Form с табличными фильтрами и пагинацией
- Настроил каскадные селекты и доменную валидацию для больших справочников
- Разработал динамические формы отчётов, управляемые параметрами бэкенда
- Реализовал каскадную валидацию dependsOn (блокировка / фильтрация зависимых селектов)
- Добавил выбор формата экспорта и нормализацию query-параметров для генерации PDF / DOCX / XLSX
- Создал управление пользователями, ролями и разрешениями с тонкой настройкой RBAC
- Внедрил защиту маршрутов на уровне разрешений через TanStack Router
- Настроил сессионную авторизацию на основе cookie и проверку прав для всех рабочих мест
- Разработал модуль Kubernetes-подов: карточки CPU/RAM, таблицы, графики и опрос состояния
- Отформатировал метрики инфраструктуры в реальном времени и фильтры по времени для операторов
- Реализовал табличные потоки для складских помещений и навигацию по вкладкам / хлебным крошкам между контекстами
- Расширил общую библиотеку компонентов Mantine (базовые и управляемые обёртки для форм, таблицы, лейаут)
- Внедрил управление фильтрами через URL (nuqs) и закрытие модальных окон через кнопку Назад в браузере
- и многое другое...

### 🎯 Ключевая направленность
Корпоративное SPA · Работа с мастер-данными в больших объёмах · RBAC · Дашборды для операционной деятельности  
Продуктовая логика, где ошибка в интерфейсе может повлиять на учёт денежных средств и доступ к операциям с хранилищами

### 🛠 Технологический стек
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5.0-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Feature-Sliced](https://img.shields.io/badge/Feature_Sliced-0A1E3F?style=for-the-badge&logo=feature-sliced&logoColor=white)
![Mantine](https://img.shields.io/badge/Mantine-7.0-339AF0?style=for-the-badge&logo=mantine&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-5.0-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![TanStack Router](https://img.shields.io/badge/TanStack_Router-1.0-FFB443?style=for-the-badge&logo=reactrouter&logoColor=white)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-7.0-EC5990?style=for-the-badge&logo=reacthookform&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3.0-3E67B1?style=for-the-badge&logo=zod&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-1.6-5A29E4?style=for-the-badge&logo=axios&logoColor=white)
![nuqs](https://img.shields.io/badge/nuqs-2.0-6C47FF?style=for-the-badge&logo=nuqs&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-4.0-764ABC?style=for-the-badge&logo=zustand&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-2.0-22B5BF?style=for-the-badge&logo=recharts&logoColor=white)
![Konva](https://img.shields.io/badge/Konva-9.0-0D83CD?style=for-the-badge&logo=konva&logoColor=white)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-8.0-F69220?style=for-the-badge&logo=pnpm&logoColor=white)

---

---

## 🏢 ( ### компания *** (nda) ###  ) 
**Frontend-разработчик (Ext JS / OpenLayers)**  

---

### 📌 Проект
**САПР для технической инвентаризации**  
Десктопное SPA для технического учёта объектов недвижимости, позволяющее интерактивно создавать поэтажные планы и схемы прямо в браузере.

---

### 🚀 Ключевой вклад

**Холст CAD и геометрия**  
- Разработка и расширение функционала полнофункционального CAD-редактора на основе OpenLayers и ol-ext
- Работа с примитивами: линии, дуги, прямоугольники, круги, полигоны, стены, проёмы, лестницы, колонны и оборудование
- Настроил привязку (снаппинг) к вершинам, рёбрам и ортогоналям
- Применил вычислительную геометрию (JSTS) для пересечений, объединений/разностей и проверки контуров
- Автоматизировал поиск помещений по внутренней точке с операциями разрезки, разделения и объединения
- Реализовал функционал вращения выбранных фигур вокруг своей оси и точки выбранной на карте

**Инструменты редактирования**  
- Реализовал редактирование вершин, пропорциональное и непропорциональное масштабирование/поворот
- Добавил множественный выбор, подписи и выноски
- Внедрил отмену действий (undo) и управление через клавиатуру в процессах рисования/редактирования (ctrl+c/ctrl+v/ctrl+z/enter/esc/backspace)

**Помещения и экспликация**  
- Создал дерево помещений с расчётом площадей и классификацией по назначению
- Доработка функционала импорта списков помещений из внешнего реестра недвижимости

**Макет и печать**  
- Доработал управление листами бумаги (формат, масштаб, ориентация)
- Внедрил геопривязку растра с помощью преобразования Хельмерта
- Настроил генерацию многостраничных PDF-экспортов через jsPDF

**Обмен данными**  
- Настроил парсинг DWG через бэкенд
- Доработал импорт/экспорт геометрии между планами и внешним реестром

---

### 🎯 Ключевая направленность

> Веб-САПР · Вычислительная геометрия · ГИС · Десктопоподобное SPA  
> Прецизионное картирование, где точность имеет значение для учёта недвижимости

---

### 🛠 Технологический стек

![Ext JS](https://img.shields.io/badge/Ext_JS-6.5-8B4513?style=for-the-badge&logo=sencha&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![OpenLayers](https://img.shields.io/badge/OpenLayers_4-1F6B75?style=for-the-badge&logo=openlayers&logoColor=white)
![JSTS](https://img.shields.io/badge/JSTS-00A86B?style=for-the-badge&logo=location-based&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=for-the-badge&logo=sass&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=apache&logoColor=white)

---

---

## 🏢 ( ### компания *** (nda) ###  ) 
**Frontend-разработчик (React / TypeScript)**  

---

### 📌 Проект
**Диспетчерская и система телеуправления промышленным автопарком**  
Крупномасштабное SPA для открытых горных работ, объединяющее три рабочих пространства:

- **Администратор** — пользователи, роли, участки карьера, справочники, машины, аудит
- **Диспетчер** — операционная карта, зоны, маршруты, диагностика, статистика поездок
- **Оператор** — карта в реальном времени, телеметрия, бортовые команды (водитель / телеоператор / автономный режим)

---

### 🚀 Ключевой вклад

**ГИС и картография**  
- Разработал интерактивные карты с использованием Leaflet, Geoman и Turf.js
- Реализовал участки карьеров, зоны/подзоны, валидацию геометрии и слои машин/маршрутов

**Маршрутизация и траектории**  
- Создал базовые и расчётные траектории с готовыми назначениями
- Настроил отправку маршрутов на технику

**Данные в реальном времени**  
- Настроил WebSocket-соединения для позиций машин, состояний, препятствий и уведомлений
- Реализовал надёжную логику переподключения

**Консоль оператора**  
- Реализовал аварийную остановку, управление двигателем и интерфейсы удалённого управления
- Настроил запись лидар/радарных данных и локальное подключение к клиентскому управлению

**Диагностика**  
- Создал панели для самосвалов и погрузчиков
- Внедрил потоки техобслуживания, мониторинг поездок и аналитику качества дорог

**Панель администратора**  
- Разработал управление пользователями/ролями с тонкой настройкой RBAC
- Построил справочники НСИ (типы/модели/серии машин, комплектующие)
- Реализовал настройки и журнал аудита

---

### 🎯 Ключевая направленность

> Сложные интерфейсы · Карты · Реалтайм · Промышленный интернет вещей  
> Продуктовая логика, где ошибка в UI может повлиять на работу техники

---

### 🛠 Технологический стек

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![RTK Query](https://img.shields.io/badge/RTK_Query-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=react-router&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-007FFF?style=for-the-badge&logo=mui&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?style=for-the-badge&logo=reacthookform&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000?style=for-the-badge&logo=three.js&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chart.js&logoColor=white)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

---

---

## 🏢 ( ### компания *** (nda) ###  ) 
**Frontend-разработчик (Next.js)**  

---

### 📌 Проекты
Маркетинговые сайты, лендинги и образовательные онлайн-платформы.

---

### 🚀 Ключевой вклад

- **Пиксель-перфектная вёрстка** — создавал адаптивные, кросc-браузерные лендинги и магазины по макетам Figma/PSD
- **Бизнес-логика и API** — реализовывал логику на фронтенде с бесшовной интеграцией бэкенд-API
- **Интеграция платежей** — обрабатывал транзакции и генерировал кастомизированные email-шаблоны для клиентов
- **Интерактивная графика** — работал с SVG для создания масштабируемых интерактивных элементов
- **Сложные анимации** — создавал сценарии анимации продолжительностью до 15–20 секунд с использованием CSS и JavaScript

---

### 🛠 Технологический стек

![Next.js](https://img.shields.io/badge/Next.js-000?style=for-the-badge&logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?style=for-the-badge&logo=reacthookform&logoColor=white)
![SCSS](https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white)

