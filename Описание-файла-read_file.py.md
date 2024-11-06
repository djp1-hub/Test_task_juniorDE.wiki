# Обработка данных продаж в Excel-файле

## Описание кода

Этот скрипт выполняет следующие операции для обработки данных из Excel-файла `random_sales_data_with_tables_and_styles.xlsx`:

1. **Загрузка данных из Excel**:
   - Код загружает все листы из файла Excel в словарь `DataFrames`, где каждый ключ словаря соответствует названию листа, а значение — это `DataFrame` с данными из этого листа.

2. **Объединение данных из всех листов**:
   - Все `DataFrame` из словаря объединяются в один общий `DataFrame` (`united_df`), который содержит данные со всех листов файла Excel.

3. **Группировка данных и расчет итоговых значений**:
   - После объединения данных выполняется группировка по столбцу `Дата продажи`, и для каждого дня вычисляется суммарное значение по столбцу `Количество`.

4. **Замер времени выполнения**:
   - Код измеряет общее время выполнения, начиная с момента чтения Excel-файла и заканчивая вычислением итоговых данных.

## Код

```python
import pandas as pd
from datetime import datetime

file_path = 'random_sales_data_with_tables_and_styles.xlsx'
start_time = datetime.now()

# Чтение всех листов в один словарь DataFrames
excel_sheets = pd.read_excel(file_path, sheet_name=None)

# Основное объединение всех листов
united_df = pd.concat([df for df in excel_sheets.values()])

# Группировка по дате продажи и суммирование количества
grouped_df = united_df.groupby("Дата продажи")["Количество"].sum()

# Общий расчет времени выполнения
print(grouped_df)
duration = datetime.now() - start_time
print(f'Total Duration: {duration.total_seconds()} seconds')
print(f'Number of rows in united DataFrame: {len(united_df)}')
```

## Пример вывода

Запуск кода выводит суммарное количество продаж по каждой дате, общее время выполнения кода и количество строк в объединённом `DataFrame`. Вот пример вывода:

```
Дата продажи
2023-01-01    150
2023-01-02    320
2023-01-03    450
2023-01-04    210
2023-01-05    130
...
Name: Количество, dtype: int64

Total Duration: 1.63 seconds
Number of rows in united DataFrame: 10500
```

## Пояснения к использованным методам

- **`pd.read_excel(..., sheet_name=None)`** — загружает все листы Excel-файла в виде словаря `DataFrames`.
- **`pd.concat([...])`** — объединяет все `DataFrame` в один.
- **`groupby("Дата продажи")["Количество"].sum()`** — группирует данные по дате и суммирует значения в колонке `Количество`.


`Total Duration: 1.795252 seconds`
