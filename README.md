# tinyasr

**tinyasr** — это лёгкая библиотека распознавания речи и набор квантованных INT4-моделей, обеспечивающих конкурентную точность многоязычного ASR для 75 языков при крошечном размере загрузки (~30–38 МиБ на модель) на каждом устройстве — мобильном, настольном и в браузере (WebAssembly).

**Живое веб-демо**: https://dkaraush.github.io/tinyasr/web/

**HuggingFace**: https://huggingface.co/TelegramMessenger/TinyASR

**Полный бенчмарк**: https://dkaraush.github.io/tinyasr/benchmark.html

<img src="benchmark.svg" width="1160">

### Возможности

- **Крошечный размер загрузки и малый объём памяти**: модели ~30–38 МиБ в gzip (~40–46 МБ при загрузке в ОЗУ, INT4-веса хранятся в памяти в квантованном виде, потоковая загрузка `.tzf` и транскрибирование файлов по частям методом скользящего окна) для 75 языков и вариантов письменностей.
- **Быстрый вывод на устройстве**: ~48× реального времени на Samsung Galaxy Z Fold7, ~155× реального времени на Apple Silicon (M5 Pro, 4 потока), ~65× реального времени на однопоточном WebAssembly (M5 Pro, Relaxed SIMD; ~90× и выше с 4 потоками в Chrome) в режиме второго прохода с полным контекстом (`beam=4`).
- **Потоковый режим + второй проход**: потоковое распознавание в реальном времени с обновлением текущего незавершённого предложения, а также более точный проход с полным контекстом по блокам для завершённых записей при постоянных ~2–3 МиБ ОЗУ под аудио.
- **Готовый к использованию результат**: пунктуация, заглавные буквы, временные метки слов, автоматическое разбиение длинного текста на абзацы (>300 символов с помощью `tinypar` размером 700 КБ), встроенный Silero VAD и определение конца реплики.
- **Определение языка речи**: `tinylid` (78 языков, 4-битный энкодер Whisper-tiny, ~4 МиБ) входит в состав библиотеки, имеет собственный C API (`include/tinylid.h`) и «слышит» только ту речь, которую находит Silero VAD (`tinylid_set_vad`, `tinylid_speech`): музыка, шум и тишина игнорируются.
- **Портативность и нулевые зависимости**: многопоточная библиотека на Rust с SIMD-ядрами для ARM (`i8mm`, `dotprod`, NEON), x86_64 (AVX-512 VNNI, AVX-VNNI, AVX2, AVX) и WebAssembly (SIMD128, Relaxed SIMD).

### Сборка (нативная)

```bash
cargo build --release --features c-api
# библиотека будет собрана в target/release/libtinyasr.a
# заголовочные файлы: include/tinyasr.h и include/tinylid.h (определение языка)
```

### Модели

**Полный бенчмарк**: https://dkaraush.github.io/tinyasr/benchmark.html

<table>
  <thead>
    <tr>
      <th rowspan="2">Размер</th>
      <th rowspan="2">Язык</th>
      <th colspan="4">FLEURS (WER / CER)</th>
      <th colspan="4">Common Voice 17 (WER / CER)</th>
    </tr>
    <tr>
      <th>tinyasr</th>
      <th>MLKit</th>
      <th>Apple Speech</th>
      <th>Apple Dict</th>
      <th>tinyasr</th>
      <th>MLKit</th>
      <th>Apple Speech</th>
      <th>Apple Dict</th>
    </tr>
  </thead>
  <tbody>
    <tr><td rowspan="3" align="right">31.9 МиБ</td><td>Английский</td><td align="right">7.8 / 3.4</td><td align="right">11.6 / 5.6</td><td align="right"><b>7.4 / 3.2</b></td><td align="right">12.1 / 5.6</td><td align="right">13.5 / 6.6</td><td align="right">22.3 / 12.9</td><td align="right"><b>11.7 / 5.8</b></td><td align="right">20.4 / 11.7</td></tr>
    <tr><td>Русский</td><td align="right"><b>5.1 / 1.4</b></td><td align="right">11.6 / 3.4</td><td align="right">—</td><td align="right">10.8 / 3.0</td><td align="right"><b>7.6 / 2.1</b></td><td align="right">15.3 / 5.4</td><td align="right">—</td><td align="right">14.2 / 4.5</td></tr>
    <tr><td>Украинский</td><td align="right"><b>6.5 / 1.8</b></td><td align="right">—</td><td align="right">—</td><td align="right">12.9 / 6.0</td><td align="right"><b>8.6 / 2.0</b></td><td align="right">—</td><td align="right">—</td><td align="right">15.2 / 7.1</td></tr>
    <tr><td rowspan="2" align="right">35.5 МиБ</td><td>Китайский (упрощённый)</td><td align="right">10.0</td><td align="right">20.2</td><td align="right"><b>9.2</b></td><td align="right">11.7</td><td align="right">13.1</td><td align="right">26.0</td><td align="right"><b>12.2</b></td><td align="right">17.1</td></tr>
    <tr><td>Китайский (традиционный)</td><td align="right"><b>9.0</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td rowspan="3" align="right">30.4 МиБ</td><td>Хинди</td><td align="right"><b>10.4 / 3.9</b></td><td align="right">26.5 / 10.3</td><td align="right">26.1 / 10.0</td><td align="right">30.9 / 16.9</td><td align="right"><b>10.8 / 4.1</b></td><td align="right">28.2 / 11.7</td><td align="right">29.6 / 10.3</td><td align="right">32.7 / 16.3</td></tr>
    <tr><td>Урду</td><td align="right"><b>13.1 / 4.6</b></td><td align="right">—</td><td align="right">92.1 / 37.7</td><td align="right">—</td><td align="right"><b>13.3 / 4.9</b></td><td align="right">—</td><td align="right">92.3 / 38.0</td><td align="right">—</td></tr>
    <tr><td>Маратхи</td><td align="right"><b>18.2 / 5.5</b></td><td align="right">—</td><td align="right">38.1 / 11.3</td><td align="right">—</td><td align="right"><b>18.1 / 4.0</b></td><td align="right">—</td><td align="right">34.0 / 7.8</td><td align="right">—</td></tr>
    <tr><td rowspan="3" align="right">30.7 МиБ</td><td>Испанский</td><td align="right">5.7 / 2.0</td><td align="right">7.4 / 2.9</td><td align="right"><b>4.9 / 1.9</b></td><td align="right">7.6 / 2.7</td><td align="right">8.9 / 3.3</td><td align="right">11.2 / 5.4</td><td align="right"><b>6.4 / 2.1</b></td><td align="right">11.7 / 5.1</td></tr>
    <tr><td>Португальский</td><td align="right">6.5 / 2.2</td><td align="right">9.4 / 3.7</td><td align="right"><b>4.8 / 1.9</b></td><td align="right">8.0 / 3.2</td><td align="right">9.1 / 3.5</td><td align="right">11.8 / 5.5</td><td align="right"><b>5.7 / 2.0</b></td><td align="right">11.1 / 5.0</td></tr>
    <tr><td>Итальянский</td><td align="right">4.9 / 1.3</td><td align="right">7.3 / 2.3</td><td align="right"><b>4.2 / 1.4</b></td><td align="right">6.1 / 1.8</td><td align="right">7.5 / 2.3</td><td align="right">10.7 / 4.1</td><td align="right"><b>5.4 / 1.6</b></td><td align="right">9.6 / 3.2</td></tr>
    <tr><td align="right">29.8 МиБ</td><td>Арабский</td><td align="right"><b>5.0 / 2.0</b></td><td align="right">—</td><td align="right">—</td><td align="right">19.1 / 6.9</td><td align="right"><b>6.2 / 1.8</b></td><td align="right">—</td><td align="right">—</td><td align="right">24.6 / 9.3</td></tr>
    <tr><td rowspan="2" align="right">30.8 МиБ</td><td>Французский</td><td align="right">8.8 / 3.0</td><td align="right">19.2 / 8.7</td><td align="right"><b>7.1 / 2.5</b></td><td align="right">16.3 / 6.4</td><td align="right">13.6 / 5.0</td><td align="right">24.4 / 12.1</td><td align="right"><b>10.8 / 4.2</b></td><td align="right">20.4 / 9.6</td></tr>
    <tr><td>Немецкий</td><td align="right">7.7 / 2.1</td><td align="right">13.6 / 4.5</td><td align="right"><b>6.8 / 2.2</b></td><td align="right">13.7 / 4.1</td><td align="right">9.4 / 2.9</td><td align="right">15.9 / 6.7</td><td align="right"><b>7.5 / 2.2</b></td><td align="right">16.2 / 6.1</td></tr>
    <tr><td align="right">34.2 МиБ</td><td>Бенгальский</td><td align="right"><b>14.4 / 4.6</b></td><td align="right">—</td><td align="right">71.4 / 19.8</td><td align="right">—</td><td align="right"><b>9.9 / 2.6</b></td><td align="right">—</td><td align="right">69.3 / 19.1</td><td align="right">—</td></tr>
    <tr><td rowspan="2" align="right">29.9 МиБ</td><td>Индонезийский</td><td align="right"><b>5.9 / 1.9</b></td><td align="right">10.2 / 4.4</td><td align="right">—</td><td align="right">7.5 / 4.0</td><td align="right"><b>6.3 / 2.3</b></td><td align="right">9.9 / 4.9</td><td align="right">—</td><td align="right">8.2 / 4.0</td></tr>
    <tr><td>Малайский</td><td align="right"><b>8.5 / 2.5</b></td><td align="right">—</td><td align="right">—</td><td align="right">13.7 / 5.4</td><td align="right"><b>4.9 / 1.4</b></td><td align="right">—</td><td align="right">—</td><td align="right">5.2 / 1.6</td></tr>
    <tr><td rowspan="3" align="right">37.0 МиБ</td><td>Японский (кандзи + кана)</td><td align="right">7.7</td><td align="right">11.9</td><td align="right"><b>6.2</b></td><td align="right">9.5</td><td align="right">15.1</td><td align="right">19.8</td><td align="right"><b>14.6</b></td><td align="right">18.4</td></tr>
    <tr><td>Японский (хирагана)</td><td align="right"><b>5.4</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>16.4</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Японский (катакана)</td><td align="right"><b>5.4</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>16.3</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td rowspan="4" align="right">37.0 МиБ</td><td>Телугу</td><td align="right"><b>21.2 / 5.9</b></td><td align="right">—</td><td align="right">61.1 / 15.3</td><td align="right">—</td><td align="right"><b>36.3 / 7.7</b></td><td align="right">—</td><td align="right">65.9 / 13.7</td><td align="right">—</td></tr>
    <tr><td>Тамильский</td><td align="right"><b>25.0 / 8.2</b></td><td align="right">—</td><td align="right">85.9 / 28.6</td><td align="right">—</td><td align="right"><b>28.6 / 4.8</b></td><td align="right">—</td><td align="right">83.6 / 23.1</td><td align="right">—</td></tr>
    <tr><td>Каннада</td><td align="right"><b>19.0 / 6.1</b></td><td align="right">—</td><td align="right">37.7 / 9.2</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Малаялам</td><td align="right"><b>18.7 / 5.7</b></td><td align="right">—</td><td align="right">83.0 / 20.6</td><td align="right">—</td><td align="right"><b>33.6 / 7.1</b></td><td align="right">—</td><td align="right">89.3 / 20.1</td><td align="right">—</td></tr>
    <tr><td rowspan="2" align="right">29.9 МиБ</td><td>Турецкий</td><td align="right"><b>7.5 / 2.1</b></td><td align="right">10.8 / 3.1</td><td align="right">—</td><td align="right">12.7 / 3.3</td><td align="right"><b>7.9 / 2.0</b></td><td align="right">11.7 / 3.4</td><td align="right">—</td><td align="right">14.6 / 4.8</td></tr>
    <tr><td>Азербайджанский</td><td align="right"><b>10.6 / 3.1</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>10.7 / 2.0</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td align="right">37.9 МиБ</td><td>Кантонский</td><td align="right">11.1</td><td align="right">—</td><td align="right"><b>8.8</b></td><td align="right">10.1</td><td align="right"><b>6.8</b></td><td align="right">—</td><td align="right">9.5</td><td align="right">9.7</td></tr>
    <tr><td align="right">35.1 МиБ</td><td>Вьетнамский</td><td align="right"><b>6.8 / 4.0</b></td><td align="right">9.9 / 6.2</td><td align="right">—</td><td align="right">10.8 / 6.3</td><td align="right"><b>6.2 / 2.9</b></td><td align="right">13.2 / 7.7</td><td align="right">—</td><td align="right">7.7 / 4.5</td></tr>
    <tr><td align="right">36.0 МиБ</td><td>Корейский</td><td align="right">5.5</td><td align="right">8.2</td><td align="right"><b>5.3</b></td><td align="right">8.5</td><td align="right"><b>5.1</b></td><td align="right">11.9</td><td align="right">6.4</td><td align="right">15.9</td></tr>
    <tr><td align="right">34.2 МиБ</td><td>Персидский</td><td align="right"><b>5.5 / 1.9</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>11.7 / 3.1</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td rowspan="5" align="right">36.5 МиБ</td><td>Панджаби</td><td align="right"><b>16.6 / 6.9</b></td><td align="right">—</td><td align="right">61.6 / 20.1</td><td align="right">—</td><td align="right"><b>17.0 / 5.8</b></td><td align="right">—</td><td align="right">55.7 / 16.7</td><td align="right">—</td></tr>
    <tr><td>Сингальский</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Гуджарати</td><td align="right"><b>17.6 / 5.0</b></td><td align="right">—</td><td align="right">44.7 / 12.7</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Ория</td><td align="right"><b>19.7 / 4.7</b></td><td align="right">—</td><td align="right">50.6 / 14.6</td><td align="right">—</td><td align="right"><b>24.4 / 4.5</b></td><td align="right">—</td><td align="right">48.5 / 10.9</td><td align="right">—</td></tr>
    <tr><td>Ассамский</td><td align="right"><b>19.5 / 5.4</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>16.5 / 4.6</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td rowspan="2" align="right">35.1 МиБ</td><td>Тайский</td><td align="right">8.7</td><td align="right">8.9</td><td align="right">—</td><td align="right"><b>8.3</b></td><td align="right">4.7</td><td align="right">4.8</td><td align="right">—</td><td align="right"><b>3.8</b></td></tr>
    <tr><td>Лаосский</td><td align="right"><b>15.0</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>5.6</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td align="right">35.0 МиБ</td><td>Амхарский</td><td align="right"><b>17.8 / 5.0</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>26.8 / 10.0</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td align="right">34.2 МиБ</td><td>Бирманский</td><td align="right"><b>6.8</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td rowspan="3" align="right">30.3 МиБ</td><td>Польский</td><td align="right"><b>7.0 / 2.2</b></td><td align="right">11.9 / 4.6</td><td align="right">—</td><td align="right">12.8 / 6.5</td><td align="right"><b>6.0 / 1.6</b></td><td align="right">10.6 / 4.0</td><td align="right">—</td><td align="right">11.5 / 5.3</td></tr>
    <tr><td>Чешский</td><td align="right"><b>7.5 / 2.3</b></td><td align="right">—</td><td align="right">—</td><td align="right">15.0 / 7.2</td><td align="right"><b>5.3 / 1.4</b></td><td align="right">—</td><td align="right">—</td><td align="right">11.6 / 6.0</td></tr>
    <tr><td>Словацкий</td><td align="right"><b>5.6 / 2.0</b></td><td align="right">—</td><td align="right">—</td><td align="right">11.9 / 5.9</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td rowspan="3" align="right">32.6 МиБ</td><td><a href="#uzbek-kotib">Узбекский (латиница)</a></td><td align="right"><b>10.1 / 2.4</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>6.6 / 1.5</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Узбекский (смешанный)</td><td align="right"><b>9.7</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>6.8</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Узбекский (кириллица)</td><td align="right"><b>10.0</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>6.9</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td rowspan="2" align="right">35.1 МиБ</td><td>Румынский</td><td align="right"><b>10.9 / 3.8</b></td><td align="right">—</td><td align="right">—</td><td align="right">17.8 / 12.0</td><td align="right"><b>9.7 / 2.6</b></td><td align="right">—</td><td align="right">—</td><td align="right">11.5 / 4.4</td></tr>
    <tr><td>Албанский</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>12.8 / 3.2</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td rowspan="7" align="right">36.5 МиБ</td><td>Нидерландский</td><td align="right"><b>11.3 / 3.6</b></td><td align="right">14.6 / 6.2</td><td align="right">—</td><td align="right">16.9 / 6.6</td><td align="right">7.2 / 2.6</td><td align="right"><b>6.9 / 2.9</b></td><td align="right">—</td><td align="right">8.8 / 3.5</td></tr>
    <tr><td>Африкаанс</td><td align="right"><b>18.8 / 8.1</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>14.5 / 4.3</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Шведский</td><td align="right"><b>14.5 / 4.5</b></td><td align="right">18.5 / 6.5</td><td align="right">—</td><td align="right">17.7 / 6.1</td><td align="right"><b>12.4 / 5.1</b></td><td align="right">16.9 / 7.9</td><td align="right">—</td><td align="right">13.8 / 6.0</td></tr>
    <tr><td>Датский</td><td align="right"><b>16.8 / 8.2</b></td><td align="right">24.9 / 10.1</td><td align="right">—</td><td align="right">17.7 / 7.2</td><td align="right"><b>10.9 / 3.9</b></td><td align="right">20.4 / 9.2</td><td align="right">—</td><td align="right">13.9 / 5.0</td></tr>
    <tr><td>Норвежский (букмол)</td><td align="right">9.5 / 4.2</td><td align="right"><b>8.9 / 2.9</b></td><td align="right">—</td><td align="right">13.3 / 4.8</td><td align="right">20.4 / 10.3</td><td align="right"><b>18.2 / 9.9</b></td><td align="right">—</td><td align="right">26.6 / 15.4</td></tr>
    <tr><td>Норвежский (нюнорск)</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>27.2</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Исландский</td><td align="right"><b>10.8 / 4.3</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>13.6 / 3.1</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td align="right">28.7 МиБ</td><td>Кхмерский</td><td align="right"><b>8.6</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td rowspan="2" align="right">36.0 МиБ</td><td>Казахский</td><td align="right"><b>7.9 / 2.4</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>19.7 / 10.0</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Киргизский</td><td align="right"><b>10.4 / 4.3</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>12.6 / 8.2</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td rowspan="2" align="right">35.1 МиБ</td><td>Курдский (курманджи)</td><td align="right"><b>34.8 / 14.9</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>11.5 / 2.9</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Курдский (сорани)</td><td align="right"><b>27.8 / 7.3</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>26.7 / 7.6</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td align="right">34.2 МиБ</td><td>Греческий</td><td align="right"><b>10.6 / 5.2</b></td><td align="right">—</td><td align="right">—</td><td align="right">14.0 / 8.0</td><td align="right"><b>9.2 / 2.6</b></td><td align="right">—</td><td align="right">—</td><td align="right">13.6 / 6.4</td></tr>
    <tr><td rowspan="3" align="right">36.0 МиБ</td><td>Венгерский</td><td align="right"><b>13.6 / 3.5</b></td><td align="right">—</td><td align="right">—</td><td align="right">21.8 / 13.0</td><td align="right"><b>11.4 / 2.3</b></td><td align="right">—</td><td align="right">—</td><td align="right">15.2 / 7.0</td></tr>
    <tr><td>Финский</td><td align="right"><b>9.1 / 2.1</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>9.3 / 1.7</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Эстонский</td><td align="right"><b>9.7 / 2.3</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>15.9 / 3.8</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td rowspan="7" align="right">35.1 МиБ</td><td>Сербский (кириллица)</td><td align="right"><b>6.4 / 2.0</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>5.3 / 2.2</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Сербский (латиница)</td><td align="right"><b>6.4</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Болгарский</td><td align="right"><b>9.2 / 2.9</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>9.7 / 2.4</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Хорватский</td><td align="right"><b>8.7 / 2.8</b></td><td align="right">—</td><td align="right">—</td><td align="right">21.5 / 11.2</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Словенский</td><td align="right"><b>10.3 / 3.6</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>6.5 / 2.4</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Боснийский</td><td align="right"><b>8.2 / 2.5</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Македонский</td><td align="right"><b>6.0 / 2.1</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>5.1 / 1.1</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td align="right">35.0 МиБ</td><td>Таджикский</td><td align="right"><b>11.8 / 5.2</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>7.1 / 3.5</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td align="right">36.0 МиБ</td><td>Иврит</td><td align="right"><b>20.3 / 9.5</b></td><td align="right">—</td><td align="right">—</td><td align="right">35.0 / 15.5</td><td align="right"><b>16.9 / 5.5</b></td><td align="right">—</td><td align="right">—</td><td align="right">35.8 / 20.1</td></tr>
    <tr><td align="right">35.1 МиБ</td><td>Туркменский</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>14.9 / 3.4</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td rowspan="2" align="right">35.1 МиБ</td><td>Армянский</td><td align="right"><b>13.5 / 3.6</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>13.7 / 3.2</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Грузинский</td><td align="right"><b>13.2 / 3.3</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>8.6 / 1.5</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td rowspan="2" align="right">36.0 МиБ</td><td>Татарский</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>6.5 / 3.0</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Башкирский</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>6.3 / 2.2</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td align="right">35.0 МиБ</td><td>Монгольский</td><td align="right"><b>11.9 / 4.5</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td align="right">35.1 МиБ</td><td>Белорусский</td><td align="right"><b>10.6 / 4.1</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>5.7 / 1.6</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td rowspan="2" align="right">35.1 МиБ</td><td>Литовский</td><td align="right"><b>12.1 / 5.6</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>7.6 / 1.5</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
    <tr><td>Латышский</td><td align="right"><b>6.8 / 1.9</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>6.2 / 2.0</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
  </tbody>
</table>

### Лицензия

tinyasr, включая файлы моделей в каталоге `models/`, распространяется по лицензии [GNU General Public License v3.0 или более поздней](LICENSE). Если вы распространяете приложение с этой библиотекой или моделями — как в некоммерческих, так и в коммерческих целях, — пожалуйста, внесите вклад в открытое ПО и опубликуйте исходный код своего приложения.

Модели обучены преимущественно на [YODAS v3](https://huggingface.co/datasets/espnet/yodas3) (ESPnet, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)) — корпусе аудио с YouTube под лицензиями Creative Commons; атрибуция по каждому источнику приведена в карточке датасета. Для определения голосовой активности используется [Silero VAD](https://github.com/snakers4/silero-vad) (MIT).

### Атрибуция

<a id="uzbek-kotib"></a>
- Модель для узбекского языка обучена в сотрудничестве с [kotib.ai](https://kotib.ai/), который внёс вклад в сбор датасета и бенчмаркинг.

### Публикации в СМИ

- [Telegram выложил в открытый доступ свою модель распознавания речи: что про неё известно и тесты](https://kod.ru/telegram-tinyasr-raspoznavanie-rechi) — Никита Мышаев, kod.ru, 28 декабря 2026.
