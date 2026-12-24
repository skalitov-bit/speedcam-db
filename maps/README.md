# Городские карты SpeedCAM

Необязательная офлайн-подложка дорог. Загружается отдельно через «Настройки → Карты городов». База камер, ограничения скорости и предупреждения остаются отдельными данными.

## Москва и Московская область

Единый пакет: 21 576 531 байт (20,58 MiB). Покрытие — Москва, включая Новую Москву и Зеленоград, и вся Московская область. Исходные административные выгрузки: [OpenStreetMap France — Moscow и Moscow Oblast](https://download.openstreetmap.fr/extracts/russia/central_federal_district/), от 21 ноября 2026 года, 00:08:36 и 00:07:34 UTC соответственно. Дубли дорог удалены по OSM way ID; при совпадении используется более свежая выгрузка Москвы. На границе могут присутствовать продолжения дорог в соседние регионы.

Идентификатор `moscow` сохранён: прежняя городская карта обновляется на единый пакет без добавления второго пункта меню. Содержит дороги и названия улиц; не содержит зданий, поиска адресов или маршрутизации. Приложение читает индексированные участки в области экрана, а не всю область.

Пакет требует поддержки регионального индекса до 2 MiB / 50 000 ячеек, как карта Санкт-Петербурга и Ленинградской области. Фактически индекс занимает 1 473 243 байта и содержит 44 482 ячейки. Данные © OpenStreetMap contributors, ODbL 1.0.

`catalog.json` содержит размер, SHA-256, границы и дату подготовки пакета. Дата подготовки не означает дату обновления каждого объекта OSM. Пакеты именуются по содержимому; обновление устанавливается только после проверки размера, SHA-256 и формата. Рабочая карта сохраняется при ошибке скачивания. Для нового города нужен совместимый пакет и запись каталога. Версия приложения для обновления дорожного пакета не меняется.

Данные © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), доступны по [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Пакет дорог — производная база OSM, распространяется по ODbL 1.0. Сведения об источнике и его SHA-256 находятся также в заголовке файла. При показе карты сохраняйте атрибуцию OpenStreetMap.

## Санкт-Петербург и Ленинградская область

Единый пакет: 13 057 960 байт (12,45 MiB). Покрытие — Санкт-Петербург и вся Ленинградская область, включая Кронштадт, Петергоф, Пушкин и Колпино. Данные собраны из двух административных выгрузок [OpenStreetMap France](https://download.openstreetmap.fr/extracts/russia/northwestern_federal_district/), обе на 21 ноября 2026 года, 00:03:34 UTC. Дубли дорог удалены по OSM way ID. На границе могут присутствовать продолжения дорог в соседние регионы.

В каталоге сохранён идентификатор `saint-petersburg`: прежняя городская карта обновляется на этот пакет, второй пункт в меню не создаётся. Москва остаётся отдельной картой. Камеры не входят в дорожный пакет.

Требуется сборка приложения с поддержкой регионального индекса до 2 MiB / 50 000 ячеек (локальная сборка карт от 21 ноября 2026 года). Предыдущая тестовая сборка с пределом 1 MiB / 25 000 ячеек отклонит пакет и сохранит старую установленную карту. Формат SCROAD01 и сетка 0,01° сохранены. Для этого пакета индекс содержит 36 848 ячеек и занимает 1 189 395 байт; сами дорожные ячейки загружаются по области экрана.

Данные © OpenStreetMap contributors, ODbL 1.0. Содержит дороги и названия улиц; без зданий, поиска адресов и маршрутизации.

## Сборка карт

Генератор: `tools/pack_city_roads.py`, Python 3.11+ и `osmium` (проверено с 4.3.2). Пример сборки Москвы и всей области из папки `maps`:

```sh
python tools/pack_city_roads.py moscow.osm.pbf --extra-pbf moscow_oblast.osm.pbf --out . --id moscow --name "Москва и Московская область" --coverage "Москва, включая Новую Москву и Зеленоград, и вся Московская область" --bbox "34,53,42,58" --source "OpenStreetMap / OSM France: Moscow + Moscow Oblast" --source-url "https://download.openstreetmap.fr/extracts/russia/central_federal_district/"
```

Для Санкт-Петербурга и Ленинградской области:

```sh
python tools/pack_city_roads.py saint_petersburg.osm.pbf --extra-pbf leningrad_oblast.osm.pbf --out . --id saint-petersburg --name "Санкт-Петербург и Ленинградская область" --coverage "Санкт-Петербург и вся Ленинградская область, включая Кронштадт, Петергоф, Пушкин и Колпино" --bbox "27.4,58.35,35.8,61.4" --source "OpenStreetMap / OSM France: Saint Petersburg + Leningrad Oblast" --source-url "https://download.openstreetmap.fr/extracts/russia/northwestern_federal_district/"
```

Выбирайте выгрузки с максимально близким временем данных. При совпадении OSM way ID используется первая запись; более свежую выгрузку передавайте первым аргументом. Генератор проверяет пределы размера индекса, блока и пакета до записи каталога.

Генератор заменяет запись выбранного города, сохраняя остальные записи существующего каталога. Загружайте сначала новый файл с неизменяемым именем, затем новый каталог; лучше одним коммитом. Старые версии можно сохранять для клиентов с закешированным каталогом.

## Тверская область

Отдельная карта всей Тверской области: 8 714 635 байт (8,31 MiB), 84 571 дорога OSM, 41 092 индексированных ячейки. Проверены Тверь, Ржев, Торжок, Осташков, Бежецк, Бологое, Весьегонск и Торопец. [Исходная выгрузка OSM France](https://download.openstreetmap.fr/extracts/russia/central_federal_district/tver_oblast.osm.pbf): данные на 21 ноября 2026, 00:07:34 UTC.

## Новгородская область

Отдельная карта всей Новгородской области: 4 015 712 байт (3,83 MiB), 35 710 дорог OSM, 20 661 индексированная ячейка. Проверены Великий Новгород, Боровичи, Старая Русса, Валдай, Хвойная, Пестово, Холм и Чудово. [Исходная выгрузка OSM France](https://download.openstreetmap.fr/extracts/russia/northwestern_federal_district/novgorod_oblast.osm.pbf): данные на 21 ноября 2026, 00:02:28 UTC.

Оба пакета: © OpenStreetMap contributors, ODbL 1.0. На границах сохранены продолжения дорог из административной выгрузки. Прямоугольник в каталоге описывает охват файла и не является административной границей.

### Совместная установка соседних регионов

Для совместной установки соседних регионов используйте [SpeedCAM 0.9.94 или новее](https://github.com/skalitov-bit/bmwcaminfo/releases/tag/aurelm_speed_camera_warning%400.9.94): исправлен выбор карты по фактическому индексу дорог рядом с автомобилем и добавлена прокрутка списка карт. Загруженная карта подключается автоматически при въезде в область покрытия, без ручного включения и перезапуска. В версии 0.9.93 при пересечении прямоугольников мог ошибочно выбираться соседний регион.

```sh
python tools/pack_city_roads.py tver_oblast.osm.pbf --out . --id tver-oblast --name "Тверская область" --coverage "Тверская область целиком, включая Тверь, Ржев, Торжок, Осташков и Бежецк" --bbox "30.568131,54.534465,40.221729,59.373727" --source "OpenStreetMap / OpenStreetMap France administrative extract" --source-url "https://download.openstreetmap.fr/extracts/russia/central_federal_district/tver_oblast.osm.pbf"
```

```sh
python tools/pack_city_roads.py novgorod_oblast.osm.pbf --out . --id novgorod-oblast --name "Новгородская область" --coverage "Новгородская область целиком, включая Великий Новгород, Боровичи, Старую Руссу и Валдай" --bbox "28.16793,56.793239,39.785638,60.088924" --source "OpenStreetMap / OpenStreetMap France administrative extract" --source-url "https://download.openstreetmap.fr/extracts/russia/northwestern_federal_district/novgorod_oblast.osm.pbf"
```

## Республика Марий Эл

Отдельная карта всей Республики Марий Эл: 2 329 022 байта (2,22 MiB), 31 248 дорожных линий OSM, 10 489 индексированных ячеек. Проверены Йошкар-Ола, Волжск, Козьмодемьянск, Звенигово, Сернур, Морки, Юрино, Параньга, Куженер, Новый Торъял, Медведево, Оршанка и Килемары.

[Исходная выгрузка OSM France](https://download.openstreetmap.fr/extracts/russia/volga_federal_district/mari_el_republic.osm.pbf): данные на 23 ноября 2026, 00:02:28 UTC. © OpenStreetMap contributors, ODbL 1.0. На границах сохранены продолжения дорог из административной выгрузки; прямоугольник каталога описывает охват файла, а не административную границу.

В SpeedCAM откройте настройки карт, обновите список, выберите «Республика Марий Эл» и скачайте карту. Карта подключается автоматически по координатам. Проверены скачивание, установка, повторное открытие и удаление в коде SpeedCAM 0.9.95; база камер хранится отдельно.

## Кыргызская Республика

Карта пересобрана из проверенной выгрузки [Geofabrik Kyrgyzstan](https://download.geofabrik.de/asia/kyrgyzstan/kyrgyzstan-261124.osm.pbf). Данные OSM на **2026-11-24T21:21:23Z**. Размер: **8,835,009 байт (8.43 МиБ)**; 106,026 дорожных линий OSM и 33,823 индексированных ячеек.

Сохранён идентификатор `kyrgyzstan` и название «Кыргызская Республика»: новая карта заменяет установленную через «Карты городов → Обновить список → Кыргызская Республика → Обновить». Выпуск новой версии приложения не требуется. Камеры хранятся отдельно и не меняются.

Проверены контрольная сумма исходной выгрузки, все дорожные блоки, координаты, чтение и обновление карты кодом SpeedCAM 0.9.100 / Node.js 8. Проверены Бишкек, Ош, Джалал-Абад, Каракол, Нарын, Талас, Баткен и Чолпон-Ата. Это проверка формата и доступности дорожной геометрии, а не полноты дорог на местности. На границах возможны продолжения дорог; прямоугольник охвата не является административной границей.

© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0. SHA-256: `12d397fcb0b3eb3c7a36e409cf87c428c4e1a92a8ce96b87d883d09623131599`. Старый файл сохранён для клиентов с закешированным каталогом, но активная запись каталога указывает на новую карту.


## Республика Беларусь

Единая карта всей страны: **32 436 959 байт (30,93 МиБ)**. Содержит Минск и все шесть областей, 139 359 индексированных ячеек и 854 469 дорожных фрагментов. Данные [Geofabrik Belarus](https://download.geofabrik.de/europe/belarus.html) на 23 ноября 2026 года, 21:21:17 UTC. © OpenStreetMap contributors, ODbL 1.0.

**Требуется новая сборка с поддержкой крупных карт. Опубликованная версия 0.9.96 эту карту не поддерживает.** Доработка читателя подготовлена в [исходном коде приложения](https://github.com/skalitov-bit/bmwcaminfo/blob/main/bmw-speed-camera-warning/docs/country-road-maps.md); отдельный релиз ещё не выпущен. После установки такой сборки обновите список карт и выберите «Республика Беларусь».

Пакет хранится в дополнительном массиве `extendedCities` каталога. Новое приложение объединяет его с обычным списком; старые версии видят только совместимые записи `cities`. Для публикации других карт сохраняйте оба массива. Генератор выбирает массив автоматически: предел прежнего читателя — 2 МиБ / 50 000 ячеек, расширенного — 8 МиБ / 200 000 ячеек. Размер блока, лимит файла и кэш видимой области не увеличены.

Проверены все сжатые блоки, контрольная сумма, установка, повторное открытие и удаление, загрузка дорог в Минске, Бресте, Витебске, Гомеле, Гродно, Могилёве, Пинске, Браславе и Мозыре. Проверки выполнены кодом приложения под Node.js 8; проверка на реальном MGU ещё не проводилась. Камеры остаются отдельной базой. Прямоугольник охвата не является административной границей; на границе возможны продолжения дорог из исходной выгрузки.

SHA-256: `20b5fdd7cdf705d099231f5c47e2cc13b19f7a16953ba84a85896f4100a5fe80`.

## Республика Крым и Курская область

- **Республика Крым**: 3.50 MiB; 67159 дорог OSM; 11683 индексированных ячеек. Республика Крым: Симферополь, Керчь, Ялта, Евпатория, Феодосия и дороги региона. Данные исходной выгрузки: 2026-11-23T01:58:59Z. [OSM France](https://download.openstreetmap.fr/extracts/europe/ukraine/crimea.osm.pbf).
- **Курская область**: 4.42 MiB; 58163 дорог OSM; 19825 индексированных ячеек. Курская область: Курск, Железногорск, Курчатов, Рыльск, Суджа, Обоянь и дороги региона. Данные исходной выгрузки: 2026-11-23T00:08:36Z. [OSM France](https://download.openstreetmap.fr/extracts/russia/central_federal_district/kursk_oblast.osm.pbf).

Проверены все дорожные блоки и 16 населённых пунктов. Пакеты совместимы с SpeedCAM 0.9.96 и доступны через «Обновить список» в меню карт. В сборке с группировкой регионов они находятся в разделе «Россия». База камер скачивается отдельно. © OpenStreetMap contributors, ODbL 1.0. Охват файла включает продолжения дорог из исходной выгрузки; прямоугольник охвата не является административной границей.

## ОАЭ — Объединённые Арабские Эмираты

Отдельная карта страны: 12.98 МиБ, 401,946 дорожных линий OSM и 23,290 индексированных ячеек. Все семь эмиратов, города и междугородние дороги. Дата исходных данных: 2026-11-23T00:14:48Z.

Доступна через «Настройки → Карты городов → Обновить список → ОАЭ». Новый релиз приложения не требуется. Геометрия подгружается только вокруг отображаемой области, база камер остаётся отдельной. Прямоугольник охвата включает продолжения дорог из выгрузки и не обозначает административную границу.

Названия дорог берутся из name:en, затем name:ru, поддерживаемого name или ref в OSM. Арабские подписи без перевода не отображаются: текущий шрифт приложения не поддерживает арабское письмо; сама геометрия этих дорог сохранена.

Данные © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0. [Исходная выгрузка OSM France](https://download.openstreetmap.fr/extracts/asia/united_arab_emirates.osm.pbf).

## Германия — федеральные земли

16 отдельных дорожных пакетов, суммарно 232.39 МиБ. Можно скачать только нужные земли. Дата исходных данных: 2026-11-23T02:09:07Z.

| Федеральная земля | Размер, МиБ |
| --- | ---: |
| Бавария | 45.29 |
| Баден-Вюртемберг | 29.80 |
| Берлин | 3.52 |
| Бранденбург | 10.35 |
| Бремен | 0.94 |
| Гамбург | 2.05 |
| Гессен | 14.52 |
| Мекленбург-Передняя Померания | 7.28 |
| Нижняя Саксония | 26.58 |
| Рейнланд-Пфальц | 12.67 |
| Саар | 2.45 |
| Саксония | 13.60 |
| Саксония-Анхальт | 8.30 |
| Северный Рейн-Вестфалия | 37.50 |
| Тюрингия | 8.14 |
| Шлезвиг-Гольштейн | 9.39 |

Формат совместим с читателем SpeedCAM 0.9.98. После обновления списка карты доступны для скачивания. Раскрывающийся раздел «Германия» с прокруткой земель подготовлен в следующей сборке приложения; в уже опубликованной 0.9.98 земли показываются отдельными пунктами. Новый релиз приложения для этого изменения пока не опубликован.

Для совместимости с текущим шрифтом подписи немецких дорог используют Ae/Oe/Ue и ss вместо умлаутов и ß. Другие латинские диакритические знаки нормализованы; подписи с неподдерживаемыми символами скрыты, геометрия этих дорог сохранена.

Ограничения сохранены: до 64 МиБ на пакет и 128 МиБ на все установленные дорожные карты. Для загрузки другой земли при нехватке места удалите ненужную карту. База камер хранится отдельно.

Проверены все сжатые блоки, контрольные суммы, установка и удаление всех 16 пакетов, дороги в столицах земель и автоматический выбор между Берлином и Бранденбургом. Проверки выполнены кодом приложения под Node.js 8; проверка на реальном MGU не проводилась. Пограничные ячейки включены в обе соседние земли, чтобы при переключении не возникал разрыв. Прямоугольник охвата не является административной границей.

Данные © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0. [Исходная дорожная выгрузка OSM France](https://download.openstreetmap.fr/extracts/europe/germany.osm.pbf), [границы выгрузок земель Geofabrik](https://download.geofabrik.de/europe/germany.html).

## Пермский край / Perm Krai

Полная дорожная карта Пермского края: **9,689,180 байт (9.24 МиБ)**, 133,823 дорожных линий OSM, 43,756 индексированных ячеек. Пермь, Березники, Соликамск, Кунгур, Чайковский, Кудымкар и другие населённые пункты края.

Исходные данные на **2026-11-25T00:00:35Z**. [Выгрузка OSM France](https://download.openstreetmap.fr/extracts/russia/volga_federal_district/perm_krai.osm.pbf). © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0. Прямоугольник охвата описывает дорожные данные файла, включая продолжения дорог на границах, а не административную границу.

Проверены все сжатые блоки, SHA-256, дороги в 15 населённых пунктах, загрузка, повторное открытие и удаление кодом SpeedCAM 0.9.101 под Node.js 8. Проверка на физическом MGU не проводилась. В приложении: настройки карт → обновить список → Россия → Пермский край → скачать. Карта подключается автоматически по координатам. База камер хранится отдельно. Обновление приложения не требуется.

Perm Krai is available under Russia after refreshing the map list. The road package is compatible with SpeedCAM 0.9.101; no application update is needed. Camera data remains separate.

## Смоленская область / Smolensk Oblast

Дорожная карта всей Смоленской области: **4,933,132 байт (4.70 МиБ)**, 48,622 дорожных линий OSM, 24,842 индексированных ячеек. Смоленск, Вязьма, Рославль, Ярцево, Сафоново, Гагарин и другие населённые пункты области.

Исходные данные на **2026-11-25T00:06:47Z**. [Выгрузка OSM France](https://download.openstreetmap.fr/extracts/russia/central_federal_district/smolensk_oblast.osm.pbf). © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0. Прямоугольник охвата описывает дорожные данные файла, включая продолжения дорог на границах, а не административную границу.

Проверены все сжатые блоки, SHA-256, дороги в проверенных городах области, загрузка, повторное открытие и удаление кодом SpeedCAM 0.9.103 под Node.js 8. Проверка на физическом MGU не проводилась. В приложении: настройки карт → обновить список → Россия → Смоленская область → скачать. Карта подключается автоматически по координатам. База камер хранится отдельно. Обновление приложения не требуется.

Smolensk Oblast is available under Russia after refreshing the map list. The road package is compatible with SpeedCAM 0.9.103; no application update is needed. Camera data remains separate.

## Краснодарский край / Krasnodar Krai

Дорожная карта всего Краснодарского края: **11,093,973 байт (10.58 МиБ)**, 204,826 дорожных линий OSM, 32,929 индексированных ячеек. Краснодар, Сочи, Новороссийск, Анапа, Геленджик, Армавир, Ейск и другие населённые пункты края.

Исходные данные на **2026-11-25T00:07:48Z**. [Выгрузка OSM France](https://download.openstreetmap.fr/extracts/russia/southern_federal_district/krasnodar_krai.osm.pbf). © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0. Прямоугольник охвата описывает дорожные данные файла, включая продолжения дорог на границах, а не административную границу.

Проверены все сжатые блоки, SHA-256, дороги в проверенных городах и населённых пунктах края, загрузка, повторное открытие и удаление кодом SpeedCAM 0.9.103 под Node.js 8. Проверка на физическом MGU не проводилась. В приложении: настройки карт → обновить список → Россия → Краснодарский край → скачать. Карта подключается автоматически по координатам. База камер хранится отдельно. Обновление приложения не требуется.

Krasnodar Krai is available under Russia after refreshing the map list. The road package is compatible with SpeedCAM 0.9.103; no application update is needed. Camera data remains separate.

## Архангельская и Вологодская области / Arkhangelsk and Vologda Oblasts

**Архангельская область / Arkhangelsk Oblast: 7,100,431 байт (6.77 МиБ)**, 61,492 дорожных линий OSM, 42,224 индексированных ячеек. Архангельская область: Архангельск, Северодвинск, Котлас, Вельск, Онега, Каргополь и дороги региона. Исходные данные на **2026-11-23T00:02:28Z**: [OSM France](https://download.openstreetmap.fr/extracts/russia/northwestern_federal_district/arkhangelsk_oblast.osm.pbf).

**Вологодская область / Vologda Oblast: 7,060,014 байт (6.73 МиБ)**, 68,351 дорожных линий OSM, 40,822 индексированных ячеек. Вся Вологодская область: Вологда, Череповец, Великий Устюг, Тотьма, Кириллов, Вытегра и дороги региона. Исходные данные на **2026-11-25T00:02:33Z**: [OSM France](https://download.openstreetmap.fr/extracts/russia/northwestern_federal_district/vologda_oblast.osm.pbf).

© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0. Охват описывает дорожные данные выгрузки, включая продолжения дорог у границ. Ненецкий автономный округ не включён в отдельную выгрузку Архангельской области.

Проверены все сжатые блоки, размеры, SHA-256, дороги в контрольных населённых пунктах, установка, повторное открытие и удаление кодом SpeedCAM 0.9.104 под Node.js 8. Проверка на физическом MGU не проводилась. В приложении: настройки карт → обновить список → Россия → выбрать область → скачать. Порядок — по расстоянию от Москвы. Карта подключается автоматически по координатам; база камер хранится отдельно. Обновление приложения не требуется.

Refresh the map list, open Russia and download the required oblast. Both maps work with SpeedCAM 0.9.104 without an application update. Camera data remains separate.

## Хабаровский край / Khabarovsk Krai

Дорожная карта всего Хабаровского края: **5,342,714 байт (5.10 МиБ)**, 55,289 дорожных линий OSM, 26,959 индексированных ячеек. Хабаровск, Комсомольск-на-Амуре, Амурск, Николаевск-на-Амуре, Ванино и другие населённые пункты края.

Исходные данные на **2026-11-27T00:05:59Z** из [региональной выгрузки](https://download.openstreetmap.fr/extracts/russia/far_eastern_federal_district/khabarovsk_krai.osm.pbf). © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0.

В приложении: настройки карт → обновить список → Россия → Хабаровский край → скачать. Порядок регионов России определяется расстоянием от Москвы. Карта дорожной сети хранится отдельно от базы камер и подключается автоматически по координатам; обновление приложения не требуется.

Khabarovsk Krai is available under Russia after refreshing the map list. Download it from Settings → Maps → Russia. The road package is separate from camera data; no application update is required.

## Приморский край / Primorsky Krai

Дорожная карта всего Приморского края: **6,918,958 байт (6.60 МиБ)**, 125,105 дорожных линий OSM, 21,494 индексированных ячеек. Владивосток, Уссурийск, Находка, Артём и другие населённые пункты края.

Исходные данные на **2026-11-27T00:05:59Z** из [региональной выгрузки](https://download.openstreetmap.fr/extracts/russia/far_eastern_federal_district/primorsky_krai.osm.pbf). © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0.

В приложении: настройки карт → обновить список → Россия → Приморский край → скачать. Порядок регионов России определяется расстоянием от Москвы. Карта дорожной сети хранится отдельно от базы камер и подключается автоматически по координатам; обновление приложения не требуется.

Primorsky Krai is available under Russia after refreshing the map list. Download it from Settings → Maps → Russia. The road package is separate from camera data; no application update is required.

## Амурская область / Amur Oblast

Дорожная карта всей Амурской области: **5,112,960 байт (4.88 МиБ)**, 31,668 дорожных линий OSM, 28,792 индексированных ячеек. Благовещенск, Белогорск, Свободный, Тында, Зея и другие населённые пункты области.

Исходные данные на **2026-11-23T00:06:39Z** из [региональной выгрузки](https://download.openstreetmap.fr/extracts/russia/far_eastern_federal_district/amur_oblast.osm.pbf). © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0.

В приложении: настройки карт → обновить список → Россия → Амурская область → скачать. Порядок регионов России определяется расстоянием от Москвы. Карта дорожной сети хранится отдельно от базы камер и подключается автоматически по координатам; обновление приложения не требуется.

Amur Oblast is available under Russia after refreshing the map list. Download it from Settings → Maps → Russia. The road package is separate from camera data; no application update is required.

## Еврейская автономная область / Jewish Autonomous Oblast

Дорожная карта всей Еврейской автономной области: **811,925 байт (0.77 МиБ)**, 7,153 дорожных линий OSM, 4,192 индексированных ячеек. Биробиджан, Облучье, Смидович, Амурзет, Ленинское и другие населённые пункты области.

Исходные данные на **2026-11-23T00:06:39Z** из [региональной выгрузки](https://download.openstreetmap.fr/extracts/russia/far_eastern_federal_district/jewish_autonomous_oblast.osm.pbf). © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0.

В приложении: настройки карт → обновить список → Россия → Еврейская автономная область → скачать. Порядок регионов России определяется расстоянием от Москвы. Карта дорожной сети хранится отдельно от базы камер и подключается автоматически по координатам; обновление приложения не требуется.

Jewish Autonomous Oblast is available under Russia after refreshing the map list. Download it from Settings → Maps → Russia. The road package is separate from camera data; no application update is required.

## Региональные карты / Regional road maps · 2026-12-09

Настройки → Карты городов → Обновить список → Россия. Скачивайте нужные регионы по отдельности. / Refresh the map list in Settings → City maps → Russia and download individual regions.

© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0. [Региональные выгрузки / Regional extracts](https://download.openstreetmap.fr/extracts/russia/).

| Регион | Region | МиБ / MiB | Линий / Ways |
|---|---|---:|---:|
| [Алтайский край](https://download.openstreetmap.fr/extracts/russia/siberian_federal_district/altai_krai.osm.pbf) | Altai Krai | 8.63 | 98459 |
| [Астраханская область](https://download.openstreetmap.fr/extracts/russia/southern_federal_district/astrakhan_oblast.osm.pbf) | Astrakhan Oblast | 2.19 | 28422 |
| [Белгородская область](https://download.openstreetmap.fr/extracts/russia/central_federal_district/belgorod_oblast.osm.pbf) | Belgorod Oblast | 3.87 | 57744 |
| [Брянская область](https://download.openstreetmap.fr/extracts/russia/central_federal_district/bryansk_oblast.osm.pbf) | Bryansk Oblast | 3.83 | 49453 |
| [Владимирская область](https://download.openstreetmap.fr/extracts/russia/central_federal_district/vladimir_oblast.osm.pbf) | Vladimir Oblast | 4.22 | 73707 |
| [Волгоградская область](https://download.openstreetmap.fr/extracts/russia/southern_federal_district/volgograd_oblast.osm.pbf) | Volgograd Oblast | 6.65 | 88397 |
| [Воронежская область](https://download.openstreetmap.fr/extracts/russia/central_federal_district/voronezh_oblast.osm.pbf) | Voronezh Oblast | 6.13 | 79922 |
| [Забайкальский край](https://download.openstreetmap.fr/extracts/russia/siberian_federal_district/zabaykalsky_krai.osm.pbf) | Zabaykalsky Krai | 5.44 | 40520 |
| [Ивановская область](https://download.openstreetmap.fr/extracts/russia/central_federal_district/ivanovo_oblast.osm.pbf) | Ivanovo Oblast | 2.72 | 39564 |
| [Иркутская область](https://download.openstreetmap.fr/extracts/russia/siberian_federal_district/irkutsk_oblast.osm.pbf) | Irkutsk Oblast | 10.43 | 101516 |
| [Кабардино-Балкарская Республика](https://download.openstreetmap.fr/extracts/russia/north_caucasian_federal_district/kabardino_balkar_republic.osm.pbf) | Kabardino-Balkar Republic | 1.20 | 19706 |
| [Калининградская область](https://download.openstreetmap.fr/extracts/russia/northwestern_federal_district/kaliningrad_oblast.osm.pbf) | Kaliningrad Oblast | 2.41 | 48105 |
| [Калужская область](https://download.openstreetmap.fr/extracts/russia/central_federal_district/kaluga_oblast.osm.pbf) | Kaluga Oblast | 4.21 | 62625 |
| [Камчатский край](https://download.openstreetmap.fr/extracts/russia/far_eastern_federal_district/kamchatka_krai.osm.pbf) | Kamchatka Krai | 1.64 | 16013 |
| [Карачаево-Черкесская Республика](https://download.openstreetmap.fr/extracts/russia/north_caucasian_federal_district/karachay_cherkess_republic.osm.pbf) | Karachay-Cherkess Republic | 1.03 | 13311 |
| [Кемеровская область — Кузбасс](https://download.openstreetmap.fr/extracts/russia/siberian_federal_district/kemerovo_oblast.osm.pbf) | Kemerovo Oblast | 5.80 | 79711 |
| [Кировская область](https://download.openstreetmap.fr/extracts/russia/volga_federal_district/kirov_oblast.osm.pbf) | Kirov Oblast | 6.40 | 71743 |
| [Костромская область](https://download.openstreetmap.fr/extracts/russia/central_federal_district/kostroma_oblast.osm.pbf) | Kostroma Oblast | 2.76 | 31821 |
| [Красноярский край](https://download.openstreetmap.fr/extracts/russia/siberian_federal_district/krasnoyarsk_krai.osm.pbf) | Krasnoyarsk Krai | 10.17 | 102217 |
| [Курганская область](https://download.openstreetmap.fr/extracts/russia/ural_federal_district/kurgan_oblast.osm.pbf) | Kurgan Oblast | 3.34 | 34021 |
| [Липецкая область](https://download.openstreetmap.fr/extracts/russia/central_federal_district/lipetsk_oblast.osm.pbf) | Lipetsk Oblast | 3.76 | 50826 |
| [Магаданская область](https://download.openstreetmap.fr/extracts/russia/far_eastern_federal_district/magadan_oblast.osm.pbf) | Magadan Oblast | 1.88 | 8777 |
| [Мурманская область](https://download.openstreetmap.fr/extracts/russia/northwestern_federal_district/murmansk_oblast.osm.pbf) | Murmansk Oblast | 2.88 | 28204 |
| [Ненецкий автономный округ](https://download.openstreetmap.fr/extracts/russia/northwestern_federal_district/nenets_autonomous_okrug.osm.pbf) | Nenets Autonomous Okrug | 0.85 | 4145 |
| [Нижегородская область](https://download.openstreetmap.fr/extracts/russia/volga_federal_district/nizhny_novgorod_oblast.osm.pbf) | Nizhny Novgorod Oblast | 7.75 | 123522 |
| [Новосибирская область](https://download.openstreetmap.fr/extracts/russia/siberian_federal_district/novosibirsk_oblast.osm.pbf) | Novosibirsk Oblast | 6.41 | 80417 |
| [Омская область](https://download.openstreetmap.fr/extracts/russia/siberian_federal_district/omsk_oblast.osm.pbf) | Omsk Oblast | 5.84 | 82900 |
| [Оренбургская область](https://download.openstreetmap.fr/extracts/russia/volga_federal_district/orenburg_oblast.osm.pbf) | Orenburg Oblast | 6.72 | 73004 |
| [Орловская область](https://download.openstreetmap.fr/extracts/russia/central_federal_district/oryol_oblast.osm.pbf) | Oryol Oblast | 3.05 | 35424 |
| [Пензенская область](https://download.openstreetmap.fr/extracts/russia/volga_federal_district/penza_oblast.osm.pbf) | Penza Oblast | 3.42 | 47096 |
| [Псковская область](https://download.openstreetmap.fr/extracts/russia/northwestern_federal_district/pskov_oblast.osm.pbf) | Pskov Oblast | 5.51 | 51253 |
| [Республика Адыгея](https://download.openstreetmap.fr/extracts/russia/southern_federal_district/adygea_republic.osm.pbf) | Adygea Republic | 1.44 | 28863 |
| [Республика Алтай](https://download.openstreetmap.fr/extracts/russia/siberian_federal_district/altai_republic.osm.pbf) | Altai Republic | 1.44 | 14677 |
| [Республика Башкортостан](https://download.openstreetmap.fr/extracts/russia/volga_federal_district/bashkortostan_republic.osm.pbf) | Bashkortostan Republic | 11.36 | 136018 |
| [Республика Бурятия](https://download.openstreetmap.fr/extracts/russia/siberian_federal_district/buryatia_republic.osm.pbf) | Buryatia Republic | 3.76 | 35324 |
| [Республика Дагестан](https://download.openstreetmap.fr/extracts/russia/north_caucasian_federal_district/dagestan_republic.osm.pbf) | Dagestan Republic | 4.97 | 64534 |
| [Республика Ингушетия](https://download.openstreetmap.fr/extracts/russia/north_caucasian_federal_district/ingushetia_republic.osm.pbf) | Ingushetia Republic | 0.51 | 8968 |
| [Республика Калмыкия](https://download.openstreetmap.fr/extracts/russia/southern_federal_district/kalmykia_republic.osm.pbf) | Kalmykia Republic | 1.31 | 9738 |
| [Республика Карелия](https://download.openstreetmap.fr/extracts/russia/northwestern_federal_district/karelia_republic.osm.pbf) | Karelia Republic | 5.53 | 42040 |
| [Республика Коми](https://download.openstreetmap.fr/extracts/russia/northwestern_federal_district/komi_republic.osm.pbf) | Komi Republic | 5.77 | 50346 |
| [Республика Мордовия](https://download.openstreetmap.fr/extracts/russia/volga_federal_district/mordovia_republic.osm.pbf) | Mordovia Republic | 2.71 | 32063 |
| [Республика Саха (Якутия)](https://download.openstreetmap.fr/extracts/russia/far_eastern_federal_district/sakha_republic.osm.pbf) | Sakha Republic (Yakutia) | 12.41 | 44530 |
| [Республика Северная Осетия — Алания](https://download.openstreetmap.fr/extracts/russia/north_caucasian_federal_district/north_ossetia_alania_republic.osm.pbf) | North Ossetia-Alania Republic | 0.93 | 15055 |
| [Республика Татарстан](https://download.openstreetmap.fr/extracts/russia/volga_federal_district/tatarstan_republic.osm.pbf) | Tatarstan Republic | 9.39 | 157686 |
| [Республика Тыва](https://download.openstreetmap.fr/extracts/russia/siberian_federal_district/tuva_republic.osm.pbf) | Tuva Republic | 1.27 | 8442 |
| [Республика Хакасия](https://download.openstreetmap.fr/extracts/russia/siberian_federal_district/khakassia_republic.osm.pbf) | Khakassia Republic | 1.84 | 21741 |
| [Ростовская область](https://download.openstreetmap.fr/extracts/russia/southern_federal_district/rostov_oblast.osm.pbf) | Rostov Oblast | 8.28 | 123824 |
| [Рязанская область](https://download.openstreetmap.fr/extracts/russia/central_federal_district/ryazan_oblast.osm.pbf) | Ryazan Oblast | 3.57 | 45932 |
| [Самарская область](https://download.openstreetmap.fr/extracts/russia/volga_federal_district/samara_oblast.osm.pbf) | Samara Oblast | 6.10 | 107763 |
| [Саратовская область](https://download.openstreetmap.fr/extracts/russia/volga_federal_district/saratov_oblast.osm.pbf) | Saratov Oblast | 5.79 | 79705 |
| [Сахалинская область](https://download.openstreetmap.fr/extracts/russia/far_eastern_federal_district/sakhalin_oblast.osm.pbf) | Sakhalin Oblast | 2.17 | 28757 |
| [Севастополь](https://download.openstreetmap.fr/extracts/europe/ukraine/sevastopol.osm.pbf) | Sevastopol | 0.57 | 15592 |
| [Ставропольский край](https://download.openstreetmap.fr/extracts/russia/north_caucasian_federal_district/stavropol_krai.osm.pbf) | Stavropol Krai | 4.25 | 63369 |
| [Тамбовская область](https://download.openstreetmap.fr/extracts/russia/central_federal_district/tambov_oblast.osm.pbf) | Tambov Oblast | 3.40 | 45687 |
| [Томская область](https://download.openstreetmap.fr/extracts/russia/siberian_federal_district/tomsk_oblast.osm.pbf) | Tomsk Oblast | 4.25 | 39280 |
| [Тульская область](https://download.openstreetmap.fr/extracts/russia/central_federal_district/tula_oblast.osm.pbf) | Tula Oblast | 3.83 | 57136 |
| [Тюменская область](https://download.openstreetmap.fr/extracts/russia/ural_federal_district/tyumen_oblast.osm.pbf) | Tyumen Oblast | 4.99 | 70331 |
| [Удмуртская Республика](https://download.openstreetmap.fr/extracts/russia/volga_federal_district/udmurt_republic.osm.pbf) | Udmurt Republic | 4.51 | 61170 |
| [Ульяновская область](https://download.openstreetmap.fr/extracts/russia/volga_federal_district/ulyanovsk_oblast.osm.pbf) | Ulyanovsk Oblast | 3.59 | 66418 |
| [Ханты-Мансийский автономный округ — Югра](https://download.openstreetmap.fr/extracts/russia/ural_federal_district/khanty_mansi_autonomous_okrug.osm.pbf) | Khanty-Mansi Autonomous Okrug | 10.85 | 108727 |
| [Челябинская область](https://download.openstreetmap.fr/extracts/russia/ural_federal_district/chelyabinsk_oblast.osm.pbf) | Chelyabinsk Oblast | 7.48 | 134008 |
| [Чеченская Республика](https://download.openstreetmap.fr/extracts/russia/north_caucasian_federal_district/chechen_republic.osm.pbf) | Chechen Republic | 1.77 | 27917 |
| [Чувашская Республика](https://download.openstreetmap.fr/extracts/russia/volga_federal_district/chuvash_republic.osm.pbf) | Chuvash Republic | 3.04 | 53599 |
| [Чукотский автономный округ](https://download.openstreetmap.fr/extracts/russia/far_eastern_federal_district/chukotka_autonomous_okrug.osm.pbf) | Chukotka Autonomous Okrug | 2.15 | 4581 |
| [Ямало-Ненецкий автономный округ](https://download.openstreetmap.fr/extracts/russia/ural_federal_district/yamalo_nenets_autonomous_okrug.osm.pbf) | Yamalo-Nenets Autonomous Okrug | 4.92 | 30075 |
| [Ярославская область](https://download.openstreetmap.fr/extracts/russia/central_federal_district/yaroslavl_oblast.osm.pbf) | Yaroslavl Oblast | 4.31 | 64691 |

## Республика Казахстан / Republic of Kazakhstan

Для всей страны установите обе части. Граница автоматического выбора проходит по 70° в. д. По обе стороны сохранены дополнительные дорожные ячейки для прогноза пути.

Install both parts for nationwide coverage. Both include extra road cells along the boundary at 70° E.

| Карта | Map | MiB | Cells |
|---|---|---:|---:|
| Казахстан - Запад | Kazakhstan West | 20.72 | 134856 |
| Казахстан - Восток | Kazakhstan East | 22.51 | 118862 |

[OpenStreetMap contributors via Geofabrik](https://download.geofabrik.de/asia/kazakhstan/kazakhstan-261208.osm.pbf) · ODbL 1.0 · 495,326 ways · 250,655 distinct cells.

### Грузия / Georgia

[OpenStreetMap contributors via Geofabrik](https://download.geofabrik.de/europe/georgia/georgia-261211.osm.pbf) · ODbL 1.0 · 202,072 ways · 27,564 cells · 11.73 MiB.

### Украина / Ukraine

[OpenStreetMap contributors via Geofabrik](https://download.geofabrik.de/europe/ukraine/ukraine-261223.osm.pbf) · ODbL 1.0 · 22 regional maps · 302,154 distinct cells · 80.94 MiB in total. Kyiv is included in Kyiv Oblast. These packages exclude Donetsk and Luhansk oblasts, Crimea and Sevastopol.
