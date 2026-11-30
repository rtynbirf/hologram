<!--ФОРЖ:МУЗА:НАЧАЛО-->
<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/rtynbirf/hologram@main/repo-muse.svg" width="100%" alt="Муза hologram: мастерская МЕРКЛ · ОСКОЛКИ, кузня ПОЛИМАТ, раунд 12 · REVE=РЕВО" />
  <br/>
  <img src="https://cdn.jsdelivr.net/gh/rtynbirf/hologram@main/forge-divider.svg" width="62%" alt="делитель мастерской МЕРКЛ · ОСКОЛКИ" />
</div>
<!--ФОРЖ:МУЗА:КОНЕЦ-->

<!--ФОРЖ:ПАСПОРТ:НАЧАЛО-->
<div align="center">
  <img src="revo-page.svg" width="100%" alt="РЕВО-паспорт страницы hologram №66 в каноне ORNAMENTAL MYTHO-REALISM: орнаментальная решётка, медальон-миф, строение файлов, лексикон — по фактическому контенту" />
</div>

| ФАЙЛОВ | ПАПОК | КОММИТОВ | ОБНОВЛЕНО | РЕЛИЗОВ |
|---:|---:|---:|---|---:|
| 61 | 9 | 226 | 2026-11-30 | 3 |
<!--ФОРЖ:ПАСПОРТ:КОНЕЦ-->

# hologram

<div align="center">

<a href="https://github.com/rtynbirf/hologram"><img src="banner.png" width="100%" alt="hologram — штандарт мастерской в каноне ORNAMENTAL MYTHO-REALISM"></a>

</div>





# hologram

<div align="center">

<a href="https://github.com/rtynbirf/hologram"><img src="banner.png" width="100%" alt="hologram — штандарт мастерской в каноне ORNAMENTAL MYTHO-REALISM"></a>

</div>





# hologram

<p align="center"><img src="https://cdn.jsdelivr.net/gh/rtynbirf/hologram@main/.github/social-preview.png" alt="hologram" width="100%"></p>

<div align="center">

<a href="https://github.com/rtynbirf/hologram"><img src="banner.png" width="100%" alt="hologram — штандарт мастерской в каноне ORNAMENTAL MYTHO-REALISM"></a>

</div>

<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/rtynbirf/hologram@main/banner.png" width="100%" alt="осколок знает целое: Merkle-осколки + Рид-Соломон (Целое из частей)" />
</div>





# hologram — осколок знает целое

Один файл `hologram.py`, stdlib. Четыре команды:

    python3 hologram.py build --r 5    # hologram/<repo>.json — осколок каждого репо
    python3 hologram.py verify         # проверка осколков; подмена записи отвергается
    python3 hologram.py verify-remote  # ЦЕЛОЕ из осколков, разложенных по живым репо GitHub
    python3 hologram.py curve          # curve.csv + curve.svg

В каждом осколке: корень Merkle целого, ПОЛНЫЙ индекс (имя+хэш всех репо), своя запись
и ещё r-доля чужих записей (rendezvous hashing, без координатора). Любые k осколков
собирают целое; всё сверяется по хэшам, подмена не проходит.

**Слой 1.2 исполнен (2026-11-15):** манифесты `hologram.json` лежат в корнях самих репо —
65 из 66 (door-zero исключена: заморожена по построению, пустота не наполняется).
`verify-remote` собирает вселенную из живого GitHub: полная сборка 66/66 плоти; случайные
k=22 дают ~71–81% плоти (кривая r=3). Blob (tar всех манифестов + HoloManifest) и 66
EC-осколков Рида—Соломона — в Release v1.2.0: любые k=22 из 66
восстанавливают blob побайтно (500 случайных подмножеств — 0 провалов; k-1 не хватает;
порча отсеивается по хэшам).

Честные границы:
- избыточность + проверка по хэшам: резкость растёт с k — r=3: 81% при k=n/3, 95% при k=35;
  ПОБОЙТНОЕ целое из любых k — ветка Рида—Соломона `hologram_ec.py`;
- вселенная = `universe.json` (SSOT, n=66); `build` с живым API возьмёт актуальную;
- «плоть» = записи name/desc/lang/cluster, не содержимое репо;
- `curve_ec` посчитана на trials=8 — полные 40 проб остаются машине на простое.

## Карта документов

- `STATUS.md` — числа прогонов (append-only): n=66, k=ceil(n/3)=22, r=3; слой 1.2 готов.
- `STRATEGY.md` — стратегия слоёв; слой 1.3 — следующий такт.
- `curve.csv` / `curve.svg` — плотность восстановления (обычная ветка), `curve_ec.*` — Рид—Соломон.
- `doors.json` — нумерация дверей дома (52 двери; Door Zero вне нумерации).
- `intent.log` — журнал намерений (слой 2, append-only).
- `tests/` + CI «ГОЛОГРАММА · целое из репо»: юниты математики + ежедневная живая сборка целого из GitHub.

<!--ФОРЖ:ПОДВАЛ-->
