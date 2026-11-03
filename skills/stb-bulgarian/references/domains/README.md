# Пакети по област

**Версия v0.7 (чернова)**

Ядрото на речника (`../01` до `../05`) съдържа общи думи. Областите добавят специфични думи и глаголи. Пакетът се включва с параметър при проверка.

| Пакет | Файл | Параметър `-Domain` |
|---|---|---|
| Механика и монтаж | [mechanics.md](mechanics.md) | `mechanics` |
| Електрика и електроника | [electrical.md](electrical.md) | `electrical` |
| Хидравлика и пневматика | [hydraulics.md](hydraulics.md) | `hydraulics` |
| ИТ, мрежи и софтуер | [it.md](it.md) | `it` |
| Подемна и мобилна техника | [lifting.md](lifting.md) | `lifting` |
| Автоматизация и роботика | [automation.md](automation.md) | `automation` |
| Авиация | [aviation.md](aviation.md) | `aviation` |
| Автомобили | [automotive.md](automotive.md) | `automotive` |
| Железопътна техника | [railway.md](railway.md) | `railway` |
| Мебелно и столарско производство | [furniture.md](furniture.md) | `furniture` |
| CNC машини | [cnc.md](cnc.md) | `cnc` |

Всички пакети: `-Domain all`. Няколко пакета: `-Domain mechanics,electrical`. Пакетите `lifting`, `automation`, `aviation`, `automotive`, `railway`, `furniture` и `cnc` са създадени по анализ на реални документи (вж. [GAPS-v0.1.md](../GAPS-v0.1.md) , [GAPS-aviation-v0.2.md](../GAPS-aviation-v0.2.md) , [GAPS-maintenance-v0.3.md](../GAPS-maintenance-v0.3.md) , [GAPS-furniture-v0.4.md](../GAPS-furniture-v0.4.md) , [GAPS-furniture-v0.5.md](../GAPS-furniture-v0.5.md) , [GAPS-machines-v0.6.md](../GAPS-machines-v0.6.md) и [GAPS-cnc-v0.7.md](../GAPS-cnc-v0.7.md)).

## Правила за пакетите

1. Дума, определена в пакет, е разрешена само когато пакетът е включен.
2. Пакет може да разреши дума, която е неразрешена в ядрото (например „стартирам" в ИТ), със свое определение.
3. Многозначните между области думи са в [conflicts.md](conflicts.md). При два или повече включени пакета те се използват само с уточнение.
4. Нова дума за пакета трябва да има едно значение, пример и „Избягвай".
5. Многословните термини (например „гаечен ключ") са фрази. Отделните им думи не стават разрешени сами.
