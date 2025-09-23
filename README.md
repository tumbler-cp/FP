# Функциональное программирование
## Ходжаев Абдужалол P3408
## Лабораторная работа №0

Для выполнения лабораторных работ я выбрал язык программирования **Elixir**

**Elixir** — функциональный язык общего назначения, работающий на виртуальной машине BEAM. Создан как альтернатива Erlang с улучшенным инструментарием и синтаксисом. Язык сочетает принципы функционального программирования с моделью акторов для построения распределенных отказоустойчивых систем.

## Функциональная парадигма в Elixir

### Иммутабельность и чистота функций
Все структуры данных в Elixir иммутабельны. Любая операция преобразования создает новую структуру, что исключает побочные эффекты в вычислениях. Функции по умолчанию чистые, а для работы с состоянием используются специальные механизмы (агенты, GenServer).

### Pattern matching
Паттерн-матчинг пронизывает весь язык — от присваивания до обработки сообщений между процессами:
- Оператор = используется для сопостовления
  ```elixir
  a = 1
  ```
- Позволяет работать с составными структурами данных
  ```elixir
  {status, code} = {:ok, 200}
  ```
- Гварды - дополнительные условия для сопоставления. Ключевое слово when
  ```elixir
  defmodule SomeModule do
    def check_number(number) when number > 0 do
      "positive"
    end
    
    def check_number(number) when number < 0 do
      "negative"
    end
    
    def check_number(0) do
      "nul"
    end
  end
  ```
```elixir
case result do
  :ok -> "Операция успешна"
  :error -> "Произошла ошибка"
end
```

### Функции высшего порядка и композиция
Elixir предоставляет набор инструментов для функциональной композиции:
```elixir
defprocess_data(data) do
  data
  |> Stream.filter(&is_valid?/1)
  |> Stream.map(&normalize/1)
  |> Enum.group_by(& &1.category)
  |> Map.new(fn {k, v} -> {k, length(v)} end)
end
```
  
## Акторная модель и параллелизм

### Легковесные процессы
Вирутальная машина BEAM управляет миллионами изолированных процессов. Каждый процесс имеет собственный стек и heap, обмен данными происходит исключительно через message passing.

### Супервизоры и отказоустойчивость
Библиотека OTP предоставляет поведение Supervisor для создания деревьев процессов с автоматическим перезапуском

## Инструменты для разработки

- **Сборка**: Mix
- **Форматирование**: Mix: mix format
- **Тестирование**: ExUnit - встроенный фреймворк
- **Среда разработки:** Visual Studio Code

### Лабораторная работа №4: Валидация данных
DSL для оркестровки [Saga Pattern](https://microservices.io/patterns/data/saga.html)

## Материалы для изучения

1. [**Симон Сенлорен - Введение в Elixir**](https://www.ozon.ru/product/vvedenie-v-elixir-vvedenie-v-funktsionalnoe-programmirovanie-senloren-simon-eyzenberg-devid-1205134519/?from_sku=1205134519&oos_search=false&tab=reviews)
2. Официальная документация на [elixir-lang.org](https://elixir-lang.org/docs.html)
3. Style Guide?: [Руководство по стилю Elixir (Community driven)](https://github.com/sofialapteva/elixir_style_guide/blob/russian/README_ru.md#%D0%BF%D1%80%D0%BE%D0%B1%D0%B5%D0%BB%D1%8B)
