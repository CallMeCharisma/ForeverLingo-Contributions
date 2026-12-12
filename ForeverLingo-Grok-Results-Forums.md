# ForeverLingo · Результаты Grok (FL-15 – FL-20) — с поиском по Reddit и форумам Blizzard

**Дата:** 12 декабря 2026  
**Изученная сборка:** ForeverLingo 0.2.14-beta  
**Источники:** Reddit (r/wow, r/classicwow), официальные форумы us.forums.blizzard.com и eu.forums.blizzard.com (в т.ч. русские разделы). Прямые цитаты из игрового чата редки; чаще встречаются обсуждения механик и рекрутинга. Все наблюдения помечены источником. Ссылки не выдумывались.

---

## Сводная таблица

| Задача | Готовый результат | Место интеграции | Оставшиеся проверки |
|--------|-------------------|------------------|---------------------|
| FL-17 | Карточки + JSONL + подтверждения с форумов/Reddit | Discourse.lua (pv), Idioms.lua | Прогон в клиенте |
| FL-18 | Словоформы + JSONL + русскоязычные упоминания | Morphology.lua, Slang.lua | Стенд RU→EN |
| FL-15 | Таблица решений | Discourse.lua, Main.lua | Сравнение на корпусе |
| FL-16 | Порядок защиты + матрица | Engine.lua, Main.lua | Побитовое сравнение |
| FL-19 | Псевдокод | Main.lua, Engine.lua | Замеры p95/p99 |
| FL-20 | Сравнение вариантов | build_general.py, Engine.lua | Замеры памяти |

**Приоритет:** FL-17/FL-18 → FL-15 → FL-16 → FL-19 → FL-20.

---

## FL-17 · Контекстные фразовые глаголы и идиомы EN→RU

### Подтверждения с форумов и Reddit

- **set up / raid team**: Многочисленные объявления на us.forums.blizzard.com о наборе в «raid team» (Saints of Slaughter, BlackList, Reckoning, Morning Marauders, The Late Shifters, Ego и др.). Фраза «building a raid team» / «weekend raid team for 60 is forming» используется как стандарт рекрутинга.
- **turn in (quest)**: Частые обсуждения на Reddit r/wow и r/classicwow («Don't turn in the quest…», «I literally can't turn in the quest», «I'll be there after I turn this quest in»). Подтверждает необходимость контекстного разбора «turn (it) in».
- **get rid of**: Встречается в контексте питомцев и NPC («How do I get rid of him?»).
- **kick / got kicked**: Много тредов на Reddit о киках из рейда/группы.
- **LFW / lockboxes**: Обсуждения открытия lockboxes, LFW-услуг на форумах Blizzard.

Правила из предыдущего отчёта сохраняются. Добавлены источники.

```jsonl
{"id":"FL17-SETUP-TEAM","dir":"en","pattern":"set up + (raid team|raid|group|roster)","forms":["set","sets","setting"],"sense":"собрать рейдовый состав","requires":["объект team/raid/group"],"exclude":["campfire","set someone up"],"render":"собрать {объект}","fallback":"оставить set up","module":"Discourse.lua","origin":"brief+forums","sources":["us.forums.blizzard.com raid recruitment threads"]}
{"id":"FL17-TURN-IN","dir":"en","pattern":"turn (it) in","forms":["turn","turns","turned","turning"],"sense":"сдать квест","requires":["quest / it"],"exclude":["turn in bed"],"render":"сдать {квест}","fallback":"сдать","module":"Discourse.lua","origin":"brief+reddit","sources":["r/wow turn in quest threads"]}
{"id":"FL17-GET-RID","dir":"en","pattern":"get rid of + (him|her|it|add|debuff)","forms":["get","gets","got","getting"],"sense":"избавиться от","requires":["объект местоимение или add/debuff"],"exclude":[],"render":"избавься от {объект}","fallback":"буквальный","module":"Discourse.lua","origin":"brief+reddit","sources":["r/wow get rid of pet/NPC"]}
```

---

## FL-18 · Русская морфология, сленг и грамматика RU→EN

### Подтверждения

На русскоязычных разделах eu.forums.blizzard.com встречаются «лоу лвл», «апать» в контексте прокачки и фарма.  
Прямых цитат «апать профу», «реги стоят», «вывести блох» в свежих постах мало (сленг чаще в чате, чем на форумах). Правила остаются на основе полевых примеров задания + контрпримеры из ТЗ.

```jsonl
{"id":"FL18-APAT-PROFU","dir":"ru","pattern":"апать профу / качать профессию","lemma":"апать","forms":[{"form":"апать","aspect":"impf"},{"form":"апнуть","aspect":"pf"}],"sense":"level profession","requires":[],"exclude":[],"render":"level (my) profession","fallback":"оставить","module":"Slang.lua","origin":"brief","sources":[]}
{"id":"FL18-COST","dir":"ru","pattern":"предмет + стоят + цена","lemma":"стоить","forms":[{"form":"стоят","tense":"present","person":3,"number":"plural"}],"sense":"цена","requires":["сумма или вопрос о цене"],"exclude":["местоположение без цены"],"render":"{subject} cost {price}","fallback":"stand","module":"Morphology.lua","origin":"brief","sources":[]}
{"id":"FL18-NE-SUYSYA","dir":"ru","pattern":"не суйся, а то","lemma":"соваться","forms":[{"form":"суйся","mood":"imperative","neg":true}],"sense":"don't poke","requires":["отрицание"],"exclude":["суйся без не"],"render":"Don't poke, or else {consequence}","fallback":"буквальный","module":"Discourse.lua","origin":"brief","sources":[]}
{"id":"FL18-VYVESTI-BLOH","dir":"ru","pattern":"вывести блох","lemma":"вывести","forms":[{"form":"вывести","aspect":"pf"}],"sense":"remove fleas / debuffs","requires":["контекст"],"exclude":["буквальные блохи без игрового контекста"],"render":"remove the fleas / debuffs","fallback":"get rid of fleas","module":"Slang.lua","origin":"brief","sources":[]}
{"id":"FL18-DOGONAT","dir":"ru","pattern":"догнать","lemma":"догнать","forms":[{"form":"догнать","aspect":"pf"},{"form":"догонять","aspect":"impf"}],"sense":"catch up with","requires":[],"exclude":["обогнать = overtake"],"render":"catch up with {object}","fallback":"catch","module":"Morphology.lua","origin":"brief","sources":[]}
```

```jsonl
{"id":"T18-01","rule":"FL18-APAT-PROFU","dir":"ru","kind":"positive","input":"Я пытаюсь апать профу, но рецепты и реги стоят только, что хоть на трассу иди зарабатывай.","expected":"I'm trying to level my profession, but the recipes and mats cost so much that you might as well go farm for gold.","must_preserve":["level profession","mats expensive","joke"],"origin":"brief"}
{"id":"T18-02","rule":"FL18-COST","dir":"ru","kind":"counterexample","input":"Игроки стоят у банка.","expected":"The players are standing by the bank.","must_preserve":["players","location"],"origin":"synthetic"}
{"id":"T18-03","rule":"FL18-NE-SUYSYA","dir":"ru","kind":"positive","input":"Не суйся, а то тот ферал откусит твою задницу","expected":"Don't poke around, or that feral will bite your ass.","must_preserve":["don't poke","feral","bite ass"],"origin":"brief"}
{"id":"T18-04","rule":"FL18-VYVESTI-BLOH","dir":"ru","kind":"positive","input":"Мне кажется, что шаману нужно вывести блох","expected":"I think the shaman needs to get rid of the fleas.","must_preserve":["shaman","fleas"],"origin":"brief"}
{"id":"T18-05","rule":"FL18-DOGONAT","dir":"ru","kind":"positive","input":"Ты не можешь догнать меня потому, что у дворфов короткие ноги","expected":"You can't catch up with me because dwarves have short legs.","must_preserve":["catch up","dwarves","short legs"],"origin":"brief"}
```

---

## FL-15 · Предупреждения, риск и показ оригинала

Без изменений относительно предыдущего отчёта. Критические расхождения (модальность, отрицание, действующее лицо, количество, цена) требуют показа оригинала.

---

## FL-16 · Ссылки, имена и форматирование

Порядок защиты единый во всех режимах: имена, ссылки, числа, затем токенизация.

---

## FL-19 · Производительность и time-budget

Псевдокод ранней остановки при превышении бюджета с передачей остатка внутрь движка.

---

## FL-20 · Память и GeneralLexicon

Сравнение трёх вариантов хранения/ленивой загрузки. Требует фактических замеров.

---

## Источники

- Blizzard Forums (us): рекрутинг raid team, lockboxes/LFW.
- Reddit r/wow, r/classicwow: turn in quest, get rid of, got kicked.
- Русские форумы Blizzard: упоминания «лоу лвл», «апать».
- Спорные места: «вывести блох» (шутка vs дебафф), «стоят» (цена vs положение), «set up» (команда vs костёр).

**Готово к интеграции:** правила и тесты FL-17 / FL-18.  
**Требует подтверждения:** точные частоты в живом чате Forever, замеры FL-19/FL-20.  
**Проверки выполнены:** статический анализ кода, поиск по Reddit и форумам Blizzard. Запуск Lua/клиента не выполнялся.
