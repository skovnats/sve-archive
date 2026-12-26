# Отзыв на v7.0: проверка и правки «было / стало»

26.12.2026. Рабочий файл, не для публикации. Проект v7.0 **не изменён**, это предложения. Формулировки для лицензии на английском, пояснения на русском. Заключение юриста этот файл не заменяет.

## Коротко

| № | Вопрос | Что предлагаю | Решать вам |
|---|---|---|---|
| 1 | §6.9 длинный | Оставить правила для организаций, проверку равенства вынести в декларацию. С 951 слова примерно до 600 вместе с новым §6.9.14 | да |
| 2 | Maxim III и (God) Father | Нейтральные слова в лицензии, исходные остаются в подписанных документах | да |
| 3 | Некоммерческие организации | Узкая уступка: бесплатно, с названным человеком, без ИИ и передачи | да |
| 4 | Личная ответственность | Разделить два вида ответственности, добавить предел в договор и страхование | да |
| 5 | Право и суд | Пять вариантов, без выбора | да, с юристом |

## Насколько отзыв верен

| Тезис | Проверка по тексту |
|---|---|
| Спорно, что любая модель это Derivative (§4.5(b)) | **Верно.** Генеральный адвокат по делу C-250/25 считает, что модель обычно не хранит сами произведения, а суд в Мюнхене (GEMA v OpenAI) нашёл копию в модели. Решения Суда ЕС ещё нет |
| Идеи не защищены | **Верно**, это прямо сказано в §1.1 и §4.5(d) |
| Немедленная потеря прав при патентовании (§7.4) | **Неточно.** У человека есть 30 дней, чтобы отозвать заявку |
| §6.9 почти не влияет на практику | **Верно наполовину.** Проверка равенства на человека не влияет, кроме запрета добровольных платежей (§6.9.6). Но §§6.9.14 – 6.9.17 решают, кто из организаций допускается |
| Университеты и библиотеки запрещены | **Неточно.** §6.9.14 уже предлагает бесплатное использование, но помечен `[OPEN]` |
| Личная ответственность отпугнёт разработчиков | **Верно.** §2.4 можно прочитать страшнее, чем он есть (пункт 4) |
| Лицензия одного человека | **Верно, пока нет списка по §15.2.** Ответ на это: опубликовать список |
| Новая версия через 4 дня | **Впечатление верное, факт нет.** v7.0 не издана. По §15 проекта обсуждение длится 90 дней и публикация 30, то есть вступить в силу она может не раньше **25.04.2027**. Стоит написать это в README |
| Библейские цитаты мешают | Это оценка, а не ошибка. Кроме Мф. 7:6 в тексте есть Мф. 22:21 и 7:20 |

---

## 1. §6.9 короче

**Что сохраняется:** запрет для юрлиц (§6.9.15), правило о клиентах (§6.9.16, как вы выбрали), Gate, запрет добровольных платежей государству, защита человека.
**Что уходит в декларацию:** проверка равенства от рождения, исключение для неписаных гарантий, регионы, порядок доказательств, таблица 193 стран, подробности программы Parent–Child.

**Важно.** v6.0 считает §6.9 неотделимым (§6.9.12). Чтобы перенос не выглядел ослаблением, декларация должна быть подписана вместе с v7.0 и включена в неё ссылкой. Номера §6.9.6 и §§6.9.14 – 6.9.17 лучше сохранить, на них ссылаются другие документы.

**Было:** §§6.9 – 6.9.18, 951 слово.

**Стало:**

> **6.9 Countries and institutions.** Nothing in this part takes from a person what §3, §6.2 and §10 give them.
>
> **6.9.1 Equality by birth.** The signed *Declaration on Equality by Birth* contains the test, the rules of evidence and the table of countries. It is part of this License. A country is UNKNOWN until it is found TRUE. The same test applies to every country. In the table of 14 September 2026 no country is TRUE.
>
> **6.9.2 to 6.9.5** *Moved to the Declaration.*
>
> **6.9.6 No gifts to an unequal order.** Nobody uses a Product to make voluntary payments to the government of an UNKNOWN country, to share its income with that government, or to seek its favour, directly or through others. Taxes, social contributions and fees that the law requires are paid. Payments between people are allowed everywhere.
>
> **6.9.7 to 6.9.13** *Moved to the Declaration.*
>
> **6.9.14 Non-profit institutions.** *(see part 3)*
>
> **6.9.15 No Legal Entity as operator.** §2.2 applies in every country, whatever its status.
>
> **6.9.16 Institutions as customers.** A company, public body or other institution may become a customer of a Product, and never its operator, once all of the following are met:
>
> - (a) the competent authority of its country has publicly bound the country to the Parent–Child Program set out in the Declaration, and this has been verified there;
> - (b) one natural person accepts personal responsibility for the institution's use and its fruits;
> - (c) the Gate of §6.9.17 is passed;
> - (d) (a) and (c) are met wherever the institution has its seat, is managed or pays tax on its income.
>
> The customer uses the finished Product for its own ordinary work. It holds no right under §3, does not run, change or pass on the Product, makes no Machine Use of it, and gains no control over the person who offers it. If a condition ends, its use ends within 90 days. **No country has met (a) today, so only people can be customers now.**
>
> **6.9.17 The Gate.** (a) is not met while a lasting pattern of suppressing a group's ethnicity, origin, ancestry, religion or language is proven in that country by the evidence named in the Declaration. A single incident or a disputed claim is not enough. Whoever makes the claim is subject to §8.3.
>
> **6.9.18** *See §6.9.*

**Начало декларации (заготовка):**

> **Declaration on Equality by Birth.** *Companion to SVE License v7.0. It judges written law, not peoples. It never takes a right from a person.* 1. The test. 2. Unwritten guarantees. 3. Regions. 4. Evidence and changes of status. 5. The Gate: evidence. 6. The Parent–Child Program (from v6.0 §6.9.16(b) to (g)). 7. Table of 14 September 2026 with its own note that it is provisional and not reviewed by lawyers in the countries concerned.

**Плюс:** юрист видит одно короткое правило. **Минус:** появляется ещё один документ, который нужно подписать и хранить вместе с лицензией. Открытый вопрос о расчёте 10 % переходит в декларацию.

---

## 2. Maxim III и (God) Father

### Maxim III

**Было:**

> **Maxim III.** *"Do not give dogs what is holy, and do not throw your pearls before pigs, lest they trample them underfoot and turn to attack you."* (Matthew 7:6)

**Стало.** Смысл взят из пояснения самой v6.0: открытость не требует отдавать искреннего человека тем, кто его только растопчет.

> **Maxim III.** Openness serves people. It never requires a sincere person to hand themselves over to those who would only destroy them or their work.

Цитата остаётся в подписанной v6.0. Правило, которое она поясняет, остаётся в §4.9.

### (God) Father

**Связь с Декларацией № 0.** Она пишет, что её термины имеют «то же значение», что и в лицензии, то есть сама термин не определяет. Если просто убрать его из v7.0, Декларация № 0 повиснет. Поэтому нужна строка о синонимах. В v6.0 такое уже есть: «Sponsor» там полный синоним.

Выбрать можно из трёх слов: **Answerable Person** (точно по смыслу, советую), **Maker** (коротко, но не подходит тому, кто только размещает), **Responsible Person** (в праве ЕС о товарах уже значит другое).

**Было (§2.0):**

> **2.0 The office of (God) Father.** A Recipient who offers a Product to others holds the title **(God) Father**. Read it as "Father" or as "Godfather". It names an office. It says nothing about sex, gender or faith, and requires no belief.

**Стало:**

> **2.0 The Answerable Person.** A Recipient who offers a Product to others is its **Answerable Person**. This is a role and says nothing about sex, gender or faith. Earlier SVE documents, among them License v6.0 and Declaration No. 0, call the same role "(God) Father" or "Sponsor". The terms mean the same.

В §2.4, §6.3 и §6.3(b) «(God) Father» заменяется на «Answerable Person».

**Куда перенести исходные слова.** Подписанные Манифест и Декларацию № 0 менять нельзя. Титул в Декларации № 0 уже есть. Для Мф. 7:6 хватит v6.0 или нового отдельного Addendum II к Манифесту.

**Ещё одна неувязка.** Раздел 2 Декларации № 0 говорит о ваших будущих компаниях. В v7.0 компания оператором быть не может, поэтому этот раздел потеряет предмет. Это стоит сказать одной фразой в новом документе, не трогая старый.

**Минус:** титул и цитата часть вашего голоса. Оставить их можно, правовой силы текста они не меняют.

---

## 3. §6.9.14: некоммерческие организации

Ваши слова: сначала «никаких юр лиц», позже «некоммерческие = можно уступки». Два варианта:

- **А. Строго.** Уступки нет, люди в университете работают только сами по себе. Просто, но академическая среда почти закрыта.
- **Б. Узкая уступка (советую).** Текст ниже. Чем он строже нынешнего: есть названный человек, проверка «настоящая ли НКО», оговорка о заказных исследованиях, прямое исключение ИИ.

**Почему отдельно сказано об ИИ:** LAION, ответчик в деле о данных для обучения, сама некоммерческая организация.

**Было:** §6.9.14 нынешнего проекта с меткой `[OPEN]`.

**Стало (вариант Б):**

> **6.9.14 Non-profit institutions.** A genuine non-profit school, university, library, museum, research institute or humanitarian organization may use a Product free of charge for its own teaching, research, preservation or aid work.
>
> - (a) *Named person.* One natural person working there states publicly that they look after the use and answer for keeping this section. They are not liable for the institution's other acts.
> - (b) *Genuine.* It distributes no profit, is recognized as non-profit or public where it is based, and no company decides on the use. A public school, university or library qualifies. A ministry, an authority, an army or a security service does not.
> - (c) *Not allowed.* It does not sell, offer, change or pass on the Product, makes no Machine Use of the Corpus, and does not use the Product for work commissioned or paid for by a company, an army or a security service.
> - (d) *Open results.* §9.2 and §9.3 apply to published research.
>
> It holds no right under §3. If a condition ends, the use ends. Rights that the law itself gives research and cultural institutions stay untouched.

**Что исправлено:** нынешний текст исключает всё, что «контролирует» государство. По буквальному чтению это закрыло бы и государственные университеты.
**Что остаётся:** в ЕС научные организации могут анализировать тексты для науки по закону, договором это не запретить (Директива 2019/790, ст. 3 и 7(1)).

---

## 4. Страх личной ответственности

**В чём путаница.** «Без ограничения» в §2.4 звучит как «отвечаю всем имуществом за любую ошибку». На деле видов ответственности два:

| Вид | Можно ли ограничить |
|---|---|
| **Перед лицензией:** быть настоящим человеком, не прикрываться компанией | Нет. Это неизменный принцип (§13.5, пункт 3) |
| **Перед клиентом:** ущерб от продукта | Да, в договоре, насколько разрешает закон |

**Было (§2.4):**

> A (God) Father must be a real, reachable person who controls the Product and answers for it personally and without limit, as far as the law allows. […]
> This section keeps a person from hiding behind a company. It does not make an honest person liable for more than the applicable law provides.

**Стало:**

> An Answerable Person must be a real, reachable person who controls the Product and answers personally for keeping this License. No company, straw person or indemnity stands between them and this duty. […]
>
> **2.12 Fair limits for people.** This License adds no liability for damage beyond what the law provides. A person may agree with customers on any limit that the law allows, buy insurance in their own name, and divide responsibility inside a group under §2.6. Such a limit never excuses a breach of this License and never lets a Legal Entity take the person's place.

**Договор, пункт 8. Было:**

> Both answer for the harm they cause as the law provides. The Maker does not promise […].

**Стало (проверить юристу в вашей стране):**

> **8. Responsibility.** Both answer without limit for intent, gross negligence, harm to life, body or health, and wherever the law forbids a limit, for example in product liability. For slight negligence the Maker answers only for breaking a duty that is essential to this agreement, and only for damage that was typical and foreseeable. [Optional, only if agreed individually: at most [amount].] The Maker does not promise […]. The Maker is insured with [name] up to [amount]. / The Maker is not insured.

### Где закон не позволяет ограничить (Германия и ЕС)

| Что | Правило |
|---|---|
| Умысел | Заранее исключить нельзя (§ 276(3) BGB) |
| Жизнь, здоровье, грубая неосторожность | Типовой договор с потребителем ограничить не может ([§ 309 № 7 BGB](https://www.gesetze-im-internet.de/bgb/__309.html)) |
| Дефектный продукт, **теперь и программы** | С **09.12.2026** в Германии новый закон. Ограничить ответственность перед пострадавшим [нельзя](https://www.it-recht-kanzlei.de/produkthaftung-2026-faq.html). Свободные программы вне предпринимательской деятельности исключены, а с продажей или платной поддержкой закон [может действовать](https://rickert.law/en/product-liability-software/) |
| Кибербезопасность (CRA) | Кто берёт цену за саму программу, считается производителем. Сообщать об активно используемых уязвимостях нужно [с 11.09.2026](https://www.orrick.com/en/Insights/2026/09/EU-Cyber-Resilience-Act-New-Guidance-Clarifies-Scope-Reporting), почти всё остальное с 11.12.2027. Отдельно оплаченные поддержка, консультации и обучение производителем не делают |

Источники о немецком законе, которые я открыл, описывают проект и решение Бундестага. Опубликованный текст закона я не читал, его должен сверить юрист.

### Что практично для человека

1. **Самый лёгкий путь в ЕС:** программу отдавать бесплатно, а деньги брать за обучение, консультации и помощь. По CRA это снимает обязанности производителя. Ответственность за продукт при этом может остаться.
2. **Страховка на своё имя.** Для [IT-специалистов](https://www.freelancermap.de/blog/it-haftpflichtversicherung-fuer-freelancer/) она может покрывать ошибки в коде и нарушение чужих прав. Умысел [не покрывается](https://lexetius.com/VVG/103). Письменно спросить: покрыты ли открытый код, продажи за рубеж и ответственность за продукт.
3. **Начинать с малого риска:** тексты, обучение, инструменты для работы. Медицина, финансы и управление техникой только с юристом и страховкой.

Обе новости об ответственности и CRA стоит добавить в `HOW_TO_EARN`: сейчас там о них ни слова.

**Чего это не решит:** полноценной замены ограниченной ответственности компании нет. Часть разработчиков из-за этого не придёт, и это цена правила «только люди».

---

## 5. §14.5: право и суд

**Ограничения для любого варианта:**

- За нарушение авторского права вне договора действует право страны, где просят защиты. Договориться об ином [нельзя](https://legislation.gov.uk/eur/2007/864/article/8/2020-01-31) (Rome II, ст. 8(3)). Выбор права важен в основном для толкования самой лицензии.
- Потребитель сохраняет защиту своей страны и обычно [судится дома](https://userpage.fu-berlin.de/~rjanal/lehre/consumer/10_brussels_rome.html).
- В Германии обычный человек не может заранее согласиться на суд: это возможно в основном между коммерсантами ([§ 38 ZPO](https://www.gesetze-im-internet.de/zpo/__38.html)). Частных лиц по авторским делам судят [по месту жительства](https://www.gesetze-im-internet.de/urhg/__104a.html).
- Организация без прав по лицензии её не принимала. К ней применяют закон об авторском праве, а не §14.5.

| Вариант | Текст | За | Против |
|---|---|---|---|
| **A. Германия** | *German law applies. Mandatory rights of consumers stay untouched. The courts named by law decide.* | Первая в подписанном Appendix F §5. Автор живёт там, знакомая юристам судебная практика по открытым лицензиям | Строгий контроль типовых условий: под вопросом штрафы и часть запретов |
| **B. Без выбора права** | *The law that applies under the rules of the court seized governs this License.* | Нейтрально, меньше споров о «лицензии одной страны». По этому пути [шла Creative Commons](https://wiki.creativecommons.org/4.0/Internationalization) при подготовке 4.0 | Одну фразу разные суды могут понять по-разному. Отход от Appendix F |
| **C. Швейцария** | *Swiss law applies. […]* | Вторая в Appendix F, нейтральный образ | Вне ЕС: оговорка по TDM всё равно решается по праву ЕС. Дороже |
| **D. Эстония** | *Estonian law applies. […]* | Третья в Appendix F, право ЕС, привычна электронная подпись | Меньше практики и юристов, судиться далеко |
| **E. Арбитраж (DIS или ICC)** | *Disputes between parties who have signed a separate agreement go to arbitration under the rules of [DIS].* | Нейтральность, решения признают во многих странах | Нужна отдельная подпись сторон, дорого для людей, для потребителей почти не годится. На организацию без договора не действует |

A, C и D можно сочетать с E. Каскад «Германия, потом Швейцария, потом Эстония» в одном пункте лучше не писать: суд может счесть его неясным. Похожий образец: лицензия Евросоюза EUPL берёт [право и суд страны правообладателя](https://interoperable-europe.ec.europa.eu/collection/eupl/faqs).

**Вопрос юристу:** что лучше защищает запрет для юрлиц и §4.5 от контроля типовых условий, A или B?

---

## Что ещё добавить

1. В README: «v7.0 can take effect no earlier than 25 April 2027» и просьбу присылать замечания. Это снимает упрёк в спешке.
2. Список людей по §15.2 до подписи. Это лучший ответ на «лицензию одного человека».
3. §4.5(b): добавить «as far as the law allows; for a Recipient this is a condition of the license», чтобы спорный тезис не тянул вниз весь пункт.
