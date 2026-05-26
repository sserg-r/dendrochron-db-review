# Замечания по структуре БД

Дата проверки: 2026-05-26  
Инструмент: PostgreSQL / psql  
Схема: `public`  

---

## 1. Отсутствуют первичные и внешние ключи

**Серьёзность:** высокая

Ни в одной из таблиц (`title`, `series`, `crn`) нет объявленных ограничений — ни `PRIMARY KEY`, ни `FOREIGN KEY`, ни `UNIQUE`. Связь между таблицами держится только на текстовом поле `n_probnoy_ploshchadi` без каких-либо гарантий целостности.

**Следствия:**
- возможны дублирующиеся `id` и `n_probnoy_ploshchadi`;
- записи в `series` / `crn` могут ссылаться на несуществующие площади;
- аналитические инструменты не видят связей между таблицами.

**Исправление:**

```sql
-- Первичные ключи
ALTER TABLE title  ADD PRIMARY KEY (id);
ALTER TABLE series ADD PRIMARY KEY (id);
ALTER TABLE crn    ADD PRIMARY KEY (id);

-- Уникальность кода площади
ALTER TABLE title ADD UNIQUE (n_probnoy_ploshchadi);

-- Внешние ключи
ALTER TABLE series ADD CONSTRAINT fk_series_title
  FOREIGN KEY (n_probnoy_ploshchadi) REFERENCES title (n_probnoy_ploshchadi);

ALTER TABLE crn ADD CONSTRAINT fk_crn_title
  FOREIGN KEY (n_probnoy_ploshchadi) REFERENCES title (n_probnoy_ploshchadi);
```

---

## 2. Отсутствуют индексы

**Серьёзность:** высокая

На всех трёх таблицах нет ни одного индекса. При 726 749 строках в `series` любой JOIN или выборка по площади / году выполняется полным сканом таблицы.

**Исправление:**

```sql
CREATE INDEX idx_series_plot_year ON series (n_probnoy_ploshchadi, year);
CREATE INDEX idx_crn_plot_year    ON crn    (n_probnoy_ploshchadi, year);
CREATE INDEX idx_title_geom       ON title  USING GIST (geom);
```

---

## 3. Текстовые поля вместо числовых

**Серьёзность:** высокая

Поля `polnota`, `srednyaya_vysota_m` объявлены как `text`, хотя содержат числа. Это исключает числовые операции (сравнение, агрегацию, фильтрацию по диапазону) без явного приведения типов и приводит к некорректной сортировке.

**Проверка текущего содержимого:**

```sql
SELECT DISTINCT polnota       FROM title ORDER BY 1;
SELECT DISTINCT srednyaya_vysota_m FROM title ORDER BY 1;
```

**Исправление** (после проверки, что значений вне числового формата нет):

```sql
ALTER TABLE title
  ALTER COLUMN polnota            TYPE numeric USING polnota::numeric,
  ALTER COLUMN srednyaya_vysota_m TYPE numeric USING srednyaya_vysota_m::numeric;
```

> **Примечание по `vozrast`:** поле также `text`, но может содержать диапазоны вида `"80-100"`. Необходимо определить правило нормализации (брать среднее, нижнюю границу и т. д.) и затем перевести в `numeric` или `int4range`.

---

## 4. Несогласованные значения в `geobotanichesk*`

**Серьёзность:** средняя

Одна и та же зона записана разными способами, так же присутствуют null:

**Пример:**
| Значение в БД | Кол-во записей |
|---|---|
| `Евразиатская таежная` | 241 |
| `Евроазиатская таёжная` | 21 |
| `Еўраазіяцкая таёжная` (белорусская транслитерация) | 10 |
| `Евразиатская таёжная` | 1 |

**Исправление:**

```sql
UPDATE title
SET geobotanicheskaya_zona = 'Евразиатская таёжная'
WHERE geobotanicheskaya_zona IN (
  'Евразиатская таежная',
  'Евроазиатская таёжная',
  'Еўраазіяцкая таёжная'
);
```
**!Аналогично и для других полей**

Аналогично проверить поля `geobotanicheskaya_podzona`, `geobotanicheskij_okrug`, `geobotanicheskij_rajon` на подобные расхождения.

**Долгосрочное решение:** вынести зоны в отдельную справочную таблицу и хранить в `title` только внешний ключ.

---

## 5. Отсутствует справочник древесных пород

**Серьёзность:** средняя

Поле `glavnaya_poroda` содержит аббревиатуры (`С`, `Д`, `Е`, `Олч`, `ДК`, `Пб` и др.) без расшифровки. Кроме того, встречаются варианты в разном регистре (`ОС` и `Ос`, `Олч` и `ОЛЧ`).

**Исправление:** создать таблицу-справочник и нормализовать данные.

```sql
CREATE TABLE species (
  code     VARCHAR(10) PRIMARY KEY,
  name_ru  VARCHAR     NOT NULL,
  name_lat VARCHAR
);

INSERT INTO species (code, name_ru, name_lat) VALUES
  ('С',   'Сосна обыкновенная',  'Pinus sylvestris'),
  ('Д',   'Дуб черешчатый',      'Quercus robur'),
  ('Е',   'Ель обыкновенная',    'Picea abies'),
  ('Олч', 'Ольха чёрная',        'Alnus glutinosa'),
  ('Олс', 'Ольха серая',         'Alnus incana'),
  ('ОС',  'Осина',               'Populus tremula'),
  ('ДК',  'Дуб крупнопыльниковый','Quercus petraea'),
  ('Пб',  'Пихта белая',         'Abies alba'),
  ('Г',   'Граб обыкновенный',   'Carpinus betulus'),
  ('Пс',  'Псевдотсуга',         'Pseudotsuga menziesii'),
  ('Т',   'Тополь',              'Populus sp.');

-- Нормализовать регистр перед добавлением FK
UPDATE title SET glavnaya_poroda = 'ОС'  WHERE glavnaya_poroda = 'Ос';
UPDATE title SET glavnaya_poroda = 'Олч' WHERE glavnaya_poroda = 'ОЛЧ';
UPDATE title SET drevesnaya_poroda = glavnaya_poroda WHERE drevesnaya_poroda IS NULL;

ALTER TABLE title ADD CONSTRAINT fk_title_species
  FOREIGN KEY (glavnaya_poroda) REFERENCES species (code);
```

---

## 6. Записи в `title` без данных хронологий

**Серьёзность:** низкая

| Таблица | Уникальных площадей |
|---|---|
| `title` | 357 |
| `crn` | 356 |
| `series` | 331 |

26 площадей присутствуют в `title`, но не имеют ни одной записи в `series`. 1 площадь отсутствует в `crn`. Необходимо определить: это ожидаемое состояние (данные ещё не загружены) или ошибка импорта.

**Проверочные запросы:**

```sql
-- Площади без сырых серий
SELECT t.n_probnoy_ploshchadi, t.glavnaya_poroda, t.posledniy_god
FROM title t
LEFT JOIN series s ON t.n_probnoy_ploshchadi = s.n_probnoy_ploshchadi
WHERE s.n_probnoy_ploshchadi IS NULL;

-- Площади без средней хронологии
SELECT t.n_probnoy_ploshchadi, t.glavnaya_poroda
FROM title t
LEFT JOIN crn c ON t.n_probnoy_ploshchadi = c.n_probnoy_ploshchadi
WHERE c.n_probnoy_ploshchadi IS NULL;
```

---

## 7. Высокий процент NULL в ключевых таксационных полях

**Серьёзность:** информационно (не структурная проблема, но важно для использования данных)

| Поле | NULL, шт. | NULL, % |
|---|---|---|
| `pochva` | 316 | 89% |
| `zapas_kub_m` | 194 | 54% |
| `polnota` | 156 | 44% |
| `srednij_diametr_sm` | 159 | 45% |
| `bonitet` | 129 | 36% |

Если данные существуют — рекомендуется дозаполнение.

---

## 8. Проблемы экспорта дампа (`postgres_dendroBase_full.sql`)

**Серьёзность:** высокая

Дамп создан **кастомным скриптом** (вероятно, Python + `information_schema`), а не стандартной утилитой `pg_dump`. Это привело к ряду проблем.

### 8.1 Тип `geometry` экспортирован как `USER-DEFINED`

`information_schema.columns` не знает о PostGIS и отображает тип `geometry` как `USER-DEFINED`. При импорте `psql` не может создать таблицу:

```
psql:postgres_dendroBase_full.sql:74: ОШИБКА: ошибка синтаксиса (примерное положение: "USER")
СТРОКА 64:     geom USER-DEFINED
```

Пришлось применять `sed`-замену перед импортом. Правильное решение — использовать `pg_dump`.

### 8.2 Отсутствует `CREATE EXTENSION postgis`

Даже после замены `USER-DEFINED` → `geometry` импорт упадёт на сервере без PostGIS, потому что тип `geometry` не существует без расширения. В дампе нет строки:

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
```

### 8.3 Таблица `spatial_ref_sys` экспортирована с данными (8500 строк)

`spatial_ref_sys` — системная таблица PostGIS, заполняемая автоматически при `CREATE EXTENSION postgis`. Её экспорт в дамп избыточен: увеличивает размер файла и замедляет импорт. При повторном импорте возможны конфликты дублирующихся `srid`.

### 8.4 Каждая строка — отдельный `INSERT`

Дамп содержит **769 000+ строк вида** `INSERT INTO ... VALUES (...)` (по одной на каждую запись). Это в 10–50 раз медленнее по сравнению с форматом `COPY` или многострочными `INSERT`.

### 8.5 Нет обёртки в транзакцию

В дампе отсутствуют `BEGIN` / `COMMIT`. При ошибке в середине импорта часть данных окажется в БД, часть — нет, и состояние будет неопределённым.

### 8.6 Нет определений последовательностей (`SEQUENCE`)

Поля `id` объявлены как `integer NOT NULL` без `SERIAL` / `GENERATED ALWAYS AS IDENTITY`. После импорта автоинкремент работать не будет — новые записи придётся вставлять с явным указанием `id`.

---

### Рекомендуемая команда для экспорта

Заменить кастомный скрипт на стандартный `pg_dump`:

```bash
PGPASSWORD="pass" pg_dump \
  -U postgres \
  -h localhost \
  -p 5432 \
  -d dendrochron \
  --no-owner \
  --no-acl \
  -F p \
  -f dendrochron_backup_$(date +%Y%m%d).sql
```

`pg_dump` автоматически:
- корректно экспортирует тип `geometry` (с зависимостью от расширения);
- включает `CREATE EXTENSION postgis` (через `--no-owner` сохраняются зависимости);
- использует формат `COPY` вместо `INSERT` (в десятки раз быстрее);
- оборачивает данные в транзакцию;
- сохраняет последовательности (`SEQUENCE`) и их текущие значения;
- исключает `spatial_ref_sys` из дампа данных (только DDL).

Для импорта полученного файла:

```bash
PGPASSWORD="pass" psql -U postgres -h localhost -p 5432 -d dendrochron -f dendrochron_backup_YYYYMMDD.sql
```

## Сводная таблица приоритетов

| № | Замечание | Приоритет | Трудоёмкость |
|---|---|---|---|
| 1 | Добавить PK / FK / UNIQUE | Высокий | Низкая |
| 2 | Создать индексы | Высокий | Низкая |
| 3 | Привести типы полей к числовым | Высокий | Средняя |
| 4 | Нормализовать геоботанические зоны | Средний | Низкая |
| 5 | Создать справочник пород | Средний | Средняя |
| 6 | Разобраться с «пустыми» площадями | Низкий | Низкая |
| 7 | Дозаполнить таксационные данные | Информационно | Высокая |
| 8 | Исправить процедуру экспорта дампа | Высокий | Низкая |

---