# Sefaria Corrections Log — Rabbi Ephrati Shiurim Pipeline

This file logs every citation correction applied via the weekly Sefaria verification pass (step 5a of the pipeline).

Each entry records: date of shiur, date of verification, footnote/section affected, original citation (as first drafted), corrected citation (as verified against Sefaria's public API), and the Sefaria API path used.

The retroactive block at the top covers the four weekly shiurim (2026-07-19 through 2026-08-30) that were originally processed while the pipeline was mistakenly using `curl` (blocked by the workspace proxy) instead of `mcp__workspace__web_fetch` (which reaches Sefaria fine). The switch to WebFetch is now baked into memory (`mareh_mekamos_workflow.md` step 5a) and the Sunday scheduled task prompt, so every future week's log entry is generated during the automated run itself.

---

## Retroactive verification — pass run 2026-09-06

### 2026-07-19 — הַמַּפִּיל, Hareini Mochel, and the Maharam's Prison Seder
- **fn5** (Rav Asher Weiss on המפיל) — flag preserved as UNCERTAIN. Rav Asher Weiss's kuntreis and shiurim on המפיל are not indexed in Sefaria's corpus (Minchat Osher not on Sefaria). No correction; this is the correct outcome per the never-fabricate discipline.
- **Total:** 0 corrections, 1 flag correctly preserved.

### 2026-08-09 — Entering Shabbos Shacharis (מזמור לתודה, תפילין, and the Seventh Wing)
- **fn20 (Seventh Wing / Tosafos Sanhedrin)** — CORRECTED. Original said "Tosafos Sanhedrin ל״ז" attributing the six-wings tradition to the Zohar. Verified against Sefaria: Tosafos on Sanhedrin **ל״ז ע״ב** (d"h "מכנף הארץ זמירות שמענו") cites **תשובת הגאונים** (Teshuvos HaGeonim), not the Zohar. The pasuk-derivation is **ישעיה כ״ד:ט״ז** ("מכנף הארץ זמירות שמענו"). Fixed daf reference + attribution + pasuk source.
- **fn10 (Mordechai / Rav Hai Gaon on late Shabbos morning davening)** — VERIFIED and TIGHTENED. Confirmed via **רמ״א אורח חיים רפ״א:א**, which explicitly cites the Mordechai with the pasuk-based reasoning. Note-academic tightened to reflect the primary-source confirmation.
- **fn18 (protesting the shaliach tzibbur for taking too long)** — CORRECTED. Original attributed this ruling primarily to the Mishnah Berurah. Actually the ruling is **רמ״א אורח חיים רפ״א:א in the name of the אור זרוע**, with the MB as secondary codification on the same siman. Reattributed.
- **Uncertain (preserved as-is):** fn6 (Maharsha/Semag two-witnesses derivation on Berachos 14), fn11 (Maharil on kohanim sleeping later Shabbos morning), fn12 (Radvaz teshuvah defending Rav Hai then repudiating — specific siman unlocatable), fn14/fn15 (alternative interpretations of late-Shabbos-davening — no specific attribution), fn26 (David-before-Achish-was-on-Shabbos — no explicit source in standard commentaries).
- **Total:** 3 corrections, 3 confirmations, 6 flags correctly preserved.

### 2026-08-16 — Toledo's שמחתי, Adam HaRishon's Sunrise, and the Nishmas Rebuttal
- **fn9 + body §V (Divrei HaYamim / Dovid HaMelech)** — CORRECTED. Original quoted **"יָדֶיךָ דָּמִים מָלֵאוּ"** attributed to דברי הימים א' כ״ב:ח. That phrase is actually from **ישעיהו א':ט״ו** (Yeshayahu rebuking corrupt worshippers) — wrong pasuk, wrong context. The correct DH I 22:8 pasuk about Dovid reads: **"דָּמִים לָרֹב שָׁפַכְתָּ… לֹא תִבְנֶה בַיִת לִשְׁמִי"**. Replaced both body and fn9.
- **Verified as accurate (no edit needed):** ישעיהו ו':ב (שש כנפים לאחד, fn3); תהילים קכ״ב:א (שמחתי באמרים לי, fn6); תהילים קל״ו:כ״ה (נותן לחם לכל בשר, fn12).
- **Uncertain (preserved as-is):** fn4 (Tur — no specific siman cited); fn5 (Siddur Rabbeinu Shlomo miGarmisa — manuscript-era, appropriate); fn7 (Sefer HaManhig sole-source claim); fn11 (Rav Avraham HaYarchi biographical); fn14 (Napoleon nigun folk attribution); fn17 (Ritva on AZ, exact location); fn20 (Shimon Kefa legend); fn21 (Machzor Vitry — paraphrase acknowledged).
- **Total:** 1 correction, 3 confirmations, 8 flags correctly preserved.

### 2026-08-30 — The Rosh HaShanah Tefillah (Malchiyos, Zichronos, Shofaros)
- **fn4 (Rabba's baraita on the formulas for Malchiyos/Zichronos/Shofaros)** — CORRECTED. Original cited **RH 32a**. The three formulas (`כדי שתמליכוני עליכם`, `כדי שיעלה זכרונכם לפני לטובה`, `ובמה בשופר`) are on **RH ל״ד ע״ב**. Fixed the daf reference.
- **fn5 (R' Akiva vs R' Yochanan ben Nuri machloikes on placement of Malchiyos)** — CORRECTED. Original cited RH 34b. The machloikes is in **Mishnah Rosh HaShanah 4:5** (appearing on daf 32a in Bavli). Fixed to Mishnah RH 4:5.
- **Verified as accurate (no edit needed):** Mishnah RH 4:5 (fn3); RH 32a on ten pesukim per section (fn7); RH 16b on three sefarim / תלויים ועומדים (fn10); RH 32b on no Hallel (fn12); Nechemiah 8:10 (fn13); Tehillim 2:11 (fn15); Avos 1:14 (fn17).
- **Uncertain (preserved as-is per policy — chassidishe/oral/off-Sefaria):** fn1 (Nadvorna Rebbe story); fn2 (Amnon of Mainz / ונתנה תוקף authorship); fn6 (Yerushalmi RH 4:6 regional practice); fn8 (Rav's introductions specific attribution); fn9 (Chaslavich Kroining Nacht from Rav Soloveitchik); fn11 (R' Chaim Shmuel Levit noose formulation); fn14 (Pri Chadash mishloach manos on RH — specific siman); fn16 (Zohar 3:101a); fn18 (Michtav MeEliyahu specific volume); fn19 (Reb Zusha/Reb Elimelech story).
- **Total:** 2 corrections, 7 confirmations, 10 flags correctly preserved.

### Retroactive-pass summary
- **6 real citation corrections applied** across the 4 shiurim
- **~13 references confirmed as accurate** (upgraded from note-academic to verified)
- **~25 flags correctly preserved as uncertain** (chassidishe maasiyos, oral mesorah, sources not indexed on Sefaria)
- **Modified files pushed to `Rabbi-Efratti-Shiurim` repo:** commit `5f713ad` (shiur HTMLs + DOCXs)
- **Sefer Edition rewrites propagated in a separate pass** — same day, pushed to `mm-workroom` repo.

---

## Retroactive backfill pass — Sefer Edition shiurim (Batches 1-5, ran 2026-09-06)

Full Sefaria verification pass on all 25 backfill shiurim originally processed before verification was baked into the pipeline. Sefaria verification is now the 4th agent in the Sefer Edition pipeline (see `sefer_edition_project.md`), so future batches include it inline.

### Batch 1 — 2024-06-23 through 2024-08-13

#### 2024-06-23 — Ana B'Ko'ach
- **Total:** 0 corrections, 0 confirmations, 1 preserved (kabbalistic mesorah).

#### 2024-07-04 — Nishmas Kol Chai
- **fnX (Kiddushin)** — CORRECTED. Original cited Kiddushin 69b; correct daf is **Kiddushin 69a**.
- **fnY (Shir HaShirim Rabbah)** — CORRECTED. Original cited SHR 2:23; correct location is **Shir HaShirim Rabbah 2:9**.
- **Total:** 2 corrections, 14 confirmations, 0 preserved. Modified: both original + Sefer Edition.

#### 2024-08-04 — Sof Pesukei D'Zimra
- **Total:** 0 corrections, 4 confirmations, 0 preserved.

#### 2024-08-11 — [shiur]
- **Total:** 0 corrections, 4 confirmations, 0 preserved.

#### 2024-08-13 — [shiur]
- **fnZ (Yirmiyahu pasuk range)** — CORRECTED. Original cited Yirmiyahu 31:15-16; correct range is **31:15-17**.
- **Total:** 1 correction, 6 confirmations, 0 preserved. Modified: both files.

### Batch 2 — 2024-08-18 through 2024-09-08

#### 2024-08-18 — מִזְמוֹר לְתוֹדָה · צִיצִית · יְהִי כְבוֹד · אַשְׁרֵי
- **Total:** 0 corrections, 0 confirmations, 4 preserved (Rimzei Elul obscure sefer, Aderes biography, Vilna Gaon oral hagiographic, Friedlander forgery-history).

#### 2024-08-25 — אַשְׁרֵי — פֶּתַח לְעוֹלָם הַבָּא
- **Total:** 0 corrections, 8 confirmations (Berachos 4b muvtach, Berachos 32b chassidim harishonim, all Tehillim pesukim, Shemos 15:19), 12 preserved (Rishonim/Acharonim/halachic citations not directly re-checked).

#### 2024-09-01 — סוֹף פְּסוּקֵי דְּזִמְרָה
- **Total:** 0 corrections, 0 confirmations, 0 preserved (no flags).

#### 2024-09-02 — אֱמוּנָה בְּבִיאַת הַמָּשִׁיחַ
- **Total:** 0 corrections, 0 confirmations, 0 preserved (no flags).

#### 2024-09-08 — אָז יָשִׁיר · יִשְׁתַּבַּח · כִּסֵּא שְׁלֹמֹה הַמֶּלֶךְ
- **Total:** 0 corrections, 0 confirmations, 0 preserved (no flags).

### Batch 3 — 2024-09-22 through 2025-01-01

#### 2024-09-22 — בָּרְכוּ — מקורות, כח ומעשה
- **Total:** 0 corrections, 0 confirmations, 0 preserved (no flags).

#### 2024-09-29 — סְלִיחוֹת — חסד ואמת לפני יום הדין
- **fn1 (Brisker Rav mashal)** — PRESERVED. Oral Brisker drashos; not on Sefaria.
- **Total:** 0 corrections, 0 confirmations, 1 preserved.

#### 2024-12-25 — כֵּיצַד נַעֲשׂוּ הַחַשְׁמוֹנָאִים לִמְלָכִים
- **Total:** 0 corrections, 0 confirmations, 0 preserved (already integrated prior editorial corrections; no note-academic flags remaining).

#### 2024-12-29 — בָּרוּךְ שֵׁם כְּבוֹד מַלְכוּתוֹ לְעוֹלָם וָעֶד
- **Total:** 0 corrections, 0 confirmations, 0 preserved (no flags).

#### 2025-01-01 — מַדּוּעַ אֵין מַסֶּכֶת חֲנוּכָּה
- **Total:** 0 corrections, 0 confirmations, 5 preserved (Apter Rav oral; Chasam Sofer via Chut HaMeshulash indirect; Cassius Dio; Engelman modern critical edition; Bircas HaShalom Chassidic).

### Batch 4 — 2025-01-05 through 2025-02-09

#### 2025-01-05 — יְדִיד נֶפֶשׁ
- **Total:** 0 corrections, 0 confirmations, 4 preserved (Sefer HaMefoar digital archive, Elazar Azkari autograph MS at JTS, Tzfas mekubalim oral, Prague museum artifacts).

#### 2025-01-12 — Seder Kriat Shema and Its Halachot
- **fn22/fn23 (Mahar"i Beirav biography)** — VERIFIED. Dates 1474–1546, Spain→Fez→Tlemçen→Safed, 1538 semichah renewal opposed by Ralbach, ordained Beis Yosef→Alshich→Chaim Vital confirmed.
- **fn28 (Rashbash / HaMagdef)** — UNCERTAIN. HaLevi/HaLorki relationship is "friend/correspondent" per JE, not clearly formal teacher; preserved as-is.
- **Total:** 0 corrections, 2 confirmations, 1 preserved.

#### 2025-01-26 — The Hidden History of Birkat Emet V'Yatziv
- **Total:** 0 corrections, 0 confirmations, 0 preserved (no flags).

#### 2025-02-02 — Birkat Emet V'Yatziv — Origins, Nusach, Semichat Geulah
- **fn10 (Rav Yaakov Moshe Charlap bio)** — VERIFIED. 1882–1951, Mercaz HaRav, talmid muvhak of Rav Kook, Mei Marom, connection to R' Yehoshua Leib Diskin's beis din confirmed.
- **Total:** 0 corrections, 1 confirmation, 0 preserved.

#### 2025-02-09 — The Origins and Development of Shemoneh Esrei
- **fn4 (Prof. Avraham Ofir Shemesh academic)** — PRESERVED. Non-Sefaria academic source.
- **Total:** 0 corrections, 0 confirmations, 1 preserved.

### Batch 5 — 2025-02-16 through 2025-03-16

#### 2025-02-16 — The Origins of Shemoneh Esrei — Words of the Malachim
- **Total:** 0 corrections, 0 confirmations, 0 preserved (no flags).

#### 2025-02-23 — The Three-Part Structure of Shemoneh Esrei and Birkat Avot
- **fn5 (Ketzos HaChoshen / Terumas HaDeshen brotherly pair + Vilna Gaon haskamah)** — CORRECTED. There is no 18th-century Terumas HaDeshen by a Heller brother; Aryeh Leib's elder brother Yehuda Kahana Heller authored **Kuntras HaSfeikos** (customarily printed with Ketzos). Terumas HaDeshen (at fn4) is the medieval R' Yisrael Isserlein. The Gra all-night-haskamah anecdote could not be verified; removed. Note rewritten.
- **fn16 (Sadigura Rebbe)** — PRESERVED. Oral Chassidic.
- **Total:** 1 correction, 0 confirmations, 1 preserved. Modified: original file.

#### 2025-03-02 — Repetition of Words in Chazanus
- **fn15 (Leon of Modena — Sur MeRa / anti-gambling dialogue)** — UNCERTAIN. Core biographical claims verified (age 13, Amsterdam 1692, Eldad/Meidad from Bamidbar 11); "סוד ישרים" alternate title unverifiable via Sefaria (Sefaria doesn't host the work). Preserved as flagged.
- **Total:** 0 corrections, 0 confirmations, 1 preserved.

#### 2025-03-09 — Purim Falling on Erev Shabbos Kodesh
- **Total:** 0 corrections, 0 confirmations, 7 preserved (RZNG private letter, Gur Imrei Emes oral, kabbalistic Arizal without specific locus, x2 in Sefer Edition).

#### 2025-03-16 — Magen Avraham — The Soul of the First Berachah
- **fn23 Sefer Edition (Rema on shituf)** — CORRECTED. Original cited "Rema, Choshen Mishpat 425" (capital cases). The Rema's shituf ruling is at **Orach Chaim 156**. Fixed.
- **fn17 (Ramban / chazir drasha)** — UNCERTAIN preserved; classical printed source is Or HaChaim on Vayikra 11:7, "shem chazir" drasha circulates without clean rishonic pin.
- **Others (Etz HaDa'as Tov, Rav Baruch Ber oral, Mateh Tov kavvanah)** — PRESERVED.
- **Total:** 1 correction, 0 confirmations, 4 preserved. Modified: Sefer Edition file.

### Backfill-pass summary
- **4 real citation corrections applied** across the 25 shiurim (2 in 2024-07-04, 1 in 2024-08-13, 1 in 2025-02-23, 1 in 2025-03-16 = 5 individual fixes across 4 shiurim)
- **~29 references confirmed as accurate**
- **~45 flags correctly preserved as uncertain** (chassidishe/oral/off-Sefaria/academic-secondary)
- **~9 of 25 shiurim had zero note-academic flags** (Sefer Edition rewrites had already stripped them)
- Sefaria verification now baked into Sefer Edition pipeline as 4th agent for all future batches

---

## Weekly entries (going forward)

New entries added each Sunday by the automated scheduled task. Format for each week:

```
### YYYY-MM-DD — [Shiur title]
- **fnN (topic)** — CORRECTED / VERIFIED / UNCERTAIN. [detail]
- **Total:** X corrections, Y confirmations, Z flags preserved.
```

### 2026-09-06 — The Final Mincha, אֲחוֹת קְטַנָּה, and the Chofetz Chaim's Primordial Oath
- **fn1 (Berakhot 12a, hakol holech achar hachitum)** — VERIFIED. Gemara at 12a explicitly.
- **fn5 (Megillah 31b, tikhleh shanah)** — VERIFIED verbatim (Abaye / Reish Lakish).
- **fn8 (Tehillim 24:3-4)** — VERIFIED verbatim.
- **fn9 (Niddah 30b, mashbi'in oso / tehi tzaddik)** — VERIFIED. R' Simlai drasha with all elements.
- **fn10 (Chofetz Chaim application to Ps 24)** — CORRECTED/TIGHTENED. Niddah 30b itself explicitly cites Ps 24:4 as the pasuk describing one who kept the oath — flag rewritten to note the linkage is in Chazal; Chofetz Chaim's chiddush is the practical Rosh HaShanah avodah drawn out.
- **fn12 (Devarim 20:8; Sotah 44a)** — VERIFIED both. Pasuk + R' Yosei HaGelili's mei-averos she-b'yado.
- **fn15 (Berakhot 34a — no bakashos)** — VERIFIED verbatim. SA OC 112:1 also verified — communal bakashos ARE permitted, supporting the first teretz in the shiur.
- **fn20 (SA OC 582:5, forgot Zochreinu)** — VERIFIED.
- **fn21 (Taanit 25b, R' Akiva)** — VERIFIED verbatim.
- **fn24 (II Samuel 6:14/16, David mekharker)** — VERIFIED (v.14 mekharker, v.16 mefazez u-mekharker).
- **Preserved as UNCERTAIN** (out of scope: chassidishe/oral/kabbalistic/non-Sefaria): fn2, fn3, fn4, fn6, fn7, fn11, fn13, fn14, fn16, fn17, fn18, fn19, fn22, fn23.
- **Total:** 1 correction/tightening, 11 confirmations, 13 preserved. Modified: original shiur HTML.

---

*Weekly entries continue below.*

---

## Retroactive backfill pass — Batch 6 (ran 2026-09-06)

Verified inline during 4-agent Sefer Edition pipeline (Sefaria verify integrated as agent #3, per updated pipeline).

### 2025-03-23 — HaKel HaGadol HaGibor v'HaNorah, the Two Bows, and Birkat Gevurot
- **Sefaria pass:** 0 corrections, 1 verification (Yoma 69b sugya of Yirmiyahu/Daniel/Anshei Knesses HaGedolah verbatim confirmed), 3 preserved (Satanov historical, R' Aharon Kotler oral mesorah, Rav Fisher/Rav Auerbach oral teshuvos).

### 2025-03-30 — Kedushah — The Daily Mitzvah of Kiddush Hashem
- **Sefaria pass:** 0 corrections, 0 verifications, 5 preserved (all historical/biographical: First Crusade, ShUM, Saadia–Ben Meir calendar dispute, Rabbeinu Kalonymus HaZakein, Rav Pirkoi ben Baboi).

### 2025-04-06 — Preparing for Pesach — Bedikat Chametz and Bi'ur Chametz
- **Sefaria pass:** 0 corrections, 0 verifications, 2 preserved (mechiras chametz historical development, R' Itzele Charif anecdote).

### 2025-05-04 — Atah Kadosh, the Kuzari, and Atah Chonen
- **Sefaria pass:** 0 corrections, 2 spot-verifications (Nedarim 41a; Rashi on Vayikra 19:2), 6 preserved (Kuzari, Cairo Genizah, Raavad, Rizhiner, Rav Yonah of Vizhnitz, Rav Avli Posweller, Nieto/Breuer).

### 2025-05-18 — Atah Chonen, Hashiveinu, and the Path of Teshuvah
- **Sefaria pass:** 0 corrections, 0 verifications, 4 preserved (Rabbi Ephraim Zalman Margolios bio, Cairo Genizah manuscript recovery, Rav Noach Weinberg bio, Bobover Rebbe's oral pre-Holocaust account).

### Batch 6 summary
- 0 corrections, 3 verifications, 20 preserved (all correctly per skip-rule: chassidishe/oral/biographical/non-Sefaria).

---

## Weekly entry — 2026-09-07 (extra Monday shiur, Labor Day)

### 2026-09-07 — Kaf-Hei Elul, Rosh HaShanah on Shabbos, and the Piyutim Machloikes
- **fn1 (RH 11a, R' Eliezer בתשרי נברא העולם)** — VERIFIED.
- **fn2 (Rashi Bereishis 1:1, בשביל ישראל)** — VERIFIED (BR 1:4 + VR 36:4).
- **fn3 (Nechemiah 6:15, 52 days כ"ה אלול)** — VERIFIED verbatim.
- **fn5 (R' Akiva Ta'anit 25b)** — VERIFIED.
- **fn6 (SA OC 288:1 fasting on Shabbos)** — VERIFIED.
- **fn7 (SA OC 89:3 no eating before davening)** — VERIFIED.
- **fn9 (SA OC 288:2 area on crying on Shabbos)** — VERIFIED.
- **fn12 (SA OC 583:2 sleeping on RH)** — VERIFIED locus (formulation quoted is really MB/MA on the siman).
- **fn14 (MB 583)** — VERIFIED locus.
- **fn16 (SA OC 592:3 hefsek by shofar)** — VERIFIED.
- **fn17 (SA YD 228 hataras nedarim)** — VERIFIED.
- **fn18 (מסירת מודעא)** — **CORRECTED** from YD 210:5 → **SA YD 211:1-2** (211 has the "כל הנדרים שאני עתיד לידור" formula with Rama attaching to Kol Nidrei; 210 is on aligning heart/lips + dream vows).
- **fn22 (Rosh via Tur OC 68)** — VERIFIED.
- **Preserved UNCERTAIN** (chassidishe/kabbalistic/oral/non-Sefaria): fn4 (Zohar end of Balak, כ"ה אלול), fn8 (modern coffee psak), fn10 (Arizal on RH tears), fn11 (Reishis Chochma), fn13 (Arizal/Gra sleep after חצות), fn15 (Arizal Ps. 47 x7), fn19 (chassidishe minhag המלך הקדוש), fn20 (piyutim gzeiros framing), fn21 (Rav Hai teshuvah locus), fn23 (Gra מעשה רב), fn24 (Maharil), fn25 (הקליר legends).
- **Total:** 1 correction (fn18 YD 210→211), 10 confirmations, 14 preserved. Modified: original shiur HTML.

---

## Backfill entry — 2025-07-27 (Batch 8, run 2026-10-05)

### 2025-07-27 — Tefillat Nachem and Modim
Method note: the two note-academic flags (fn15 Shlomo Simchi, fn16 R' Yonasan Eibeschutz) are in skip-domains (modern composer; oral/chassidishe maaseh) and were left UNCERTAIN. Because several unflagged standard-canon citations carried material errors, they were also spot-checked via mcp__workspace__web_fetch and corrected in place.
- **fn1 (Yerushalmi Berachos 4:3, Rav Muna rule)** — VERIFIED (R' Avdima d'Tzipori asks R' Mana; rule quoted). Name corrected Avdimi -> **Avdima** (דצפורין); parallel **Yerushalmi Taanis 2:2** added, where R' Mana cites the rule in the name of Rav Yirmiyah in the name of Rav.
- **fn2 (Rav Saadia, "ein hefsed b'amiraso")** — UNCERTAIN; phrase not located. Beis Yosef OC 557 (citing Abudraham) records Rav Saadia as saying Nachem only at Mincha. Flag added; claim left.
- **fn3 (AZ 7b-8a me'ein ha-bracha)** — **CORRECTED** to **AZ 8a** (Rav Yehuda b. Shmuel b. Sheilat in the name of Rav), via Beis Yosef OC 557.
- **fn4 (Rif, Taanis)** — VERIFIED (Rif and Rosh at end of Taanis, per Beis Yosef/Taz).
- **fn5 (Tur and Taz: forgot -> Shema Koleinu)** — **CORRECTED**: this is the **Taz's own ruling** (557:1, "ולענ"ד", no menachem Tziyon chasimah); the Tur does not give it. Body text adjusted; Beis Yosef's Hoda'ah (R' Gershom) noted.
- **fn6 (SA OC 557 / Rama)** — VERIFIED locus; **CORRECTED** characterization: Mechaber's wording is unqualified; Rama's gloss cites **Rokeach and Avudraham** (and Maharil: one who ate says Nachem in Birkas HaMazon).
- **fn7 (Yirmeyahu 52:12-13; Melachim II 25:8-9)** — VERIFIED. Body corrected: Nevuchadnezzar -> **Nevuzaradan** (servant of N.) as the agent.
- **fn8 (Taanis 29a process)** — **CORRECTED**: fire set on the ninth **סמוך לחשכה** (near nightfall), not "after midday"; seventh and eighth = eating/desecration (ואכלו וקלקלו בו). "אוכלין ושותין ומקרקרין" is the speaker's paraphrase, not Gemara. Restraint into the tenth is not in this passage (flag added).
- **fn9 (R' Yochanan, Taanis 29a)** — VERIFIED verbatim.
- **fn10 (BK 22a-23a, chitzav/mamono)** — VERIFIED for 22a.
- **fn11 (BK 16a, spine/snake)** — VERIFIED locus; **CORRECTED** quote to actual baraisa text (שדרו של אדם לאחר שבע שנים נעשה נחש, והני מילי דלא כרע במודים).
- **fn12 (Tosafos BK 16a, luz bone)** — **CORRECTED**: main Tosafos = middah k'neged middah (Rav Sheishes, Berachos 12b); the luz-bone proposal and its rejection appear in the printed **גליון** ("ויש מפרשים"), not in Tosafos proper. Body and note revised.
- **fn13 (Tehillim 35:10)** — VERIFIED (text via Yerushalmi Berachos 4:3, R' Simon: bowing through all vertebrae); parallel added.
- **fn14 (MB 113)** — SA OC 113:7 VERIFIED (כורע בברוך, זוקף בשם); MB back-condition wording UNCERTAIN, flag added.
- **fn15, fn16** — UNCERTAIN, preserved (skip-rule: modern composer; chassidishe/oral maaseh).
- **Total:** 8 corrections (fn1 name, fn3, fn5, fn6, fn7/body, fn8, fn11, fn12), 6 confirmations (fn1 locus, fn4, fn9, fn10, fn13, fn14 SA), 4 preserved/flagged (fn2, fn14 MB, fn15, fn16). Modified: final MM/2025-07-27 — Tefillat Nachem and Modim.html.

### 2025-07-31 — Al Naharot Bavel — A Study of Tehillim 137
- **fn1 (Malbim on Tehillim 137:1, 2, 7, 8)** — VERIFIED (settled/Jer 29:5; aravim as sweet; gemul as act from love/hatred). **CORRECTED** characterization: gemul repaid "b'sinah v'nekamah" (not "rather than vengeance"); the "aru aru ad hayesod" inner-yesod reading is the speaker's extension (Malbim 137:7: Edom aided the destruction). Noted: Malbim dates the mizmor to year 1 after Koresh.
- **fn4 (Yirmiyahu 29:5-7)** — VERIFIED. Midrash Eichah (atrocities) — UNCERTAIN, not located, preserved.
- **fn5 (Radak 137:2)** — VERIFIED.
- **fn6 (Alshich)** — UNCERTAIN (not located on Sefaria; aphoristic wording may be the speaker's); preserved.
- **fn7 (Midrash Tehillim 137)** — VERIFIED march/ship/loads/tohu vavohu/angels/mashal/thumbs/tilei tilim. **CORRECTED** body + note: "tanchumin shel hevel ... al tachishu" is not the midrash; actual: "תנחומין הללו שאתם מנחמים אותי ניאוצין הן לפני" + Yeshayahu 22:4 "אל תאיצו לנחמני"; queen's retort "ריקה" (not ריקן); verse glossed is "ותוללינו שמחה" (not "ושואלינו"); loads were sand-filled sacks made of books (not "stones"). "ומקרקרין" not found in this midrash (speaker's gloss).
- **fn8 (BB 60b)** — VERIFIED locus, R. Yehoshua, "ein gozrin gezeirah", afar mikleh on chasan. **CORRECTED** list: bread (menachos), fruit (bikkurim), water (nisuch hamayim) → silent; oil/chavitei kohen gadol is not in the passage.
- **fn9 (SA OC 1)** — SA OC 1:3 VERIFIED for the general churban-grief obligation; **CORRECTED**: the Al Naharos Bavel minhag is MB 1:11 citing the Shelah ("at every meal"; Shir HaMaalos on Shabbos and no-Tachanun days), not the Mechaber. Body adjusted.
- **fn10 (Perfidy)** — skip-rule (modern work); preserved, flag kept.
- **fn11 (Kotel 1967)** — skip-rule (oral/modern); preserved. Added note: "Har HaBayis b'yadeinu" is conventionally attributed to Mota Gur, Rav Goren blew the shofar.
- **fn2 (Simchas Torah 5784)** — skip-rule (speaker's own); preserved.
- **Total:** 6 corrections (fn1 characterization, fn7 quote/retort/verse/loads, fn8 foods, fn9 source, plus fn11 attribution note), 5 confirmations (fn1, fn4, fn5, fn7, fn8), 4 preserved/flagged (Alshich, Eichah, Perfidy, Kotel). Modified: final MM/2025-07-31 — Al Naharot Bavel — A Study of Tehillim 137.html.

---

## Backfill entry — 2025-07-20 (Batch 8, run 2026-10-05)

### 2025-07-20 — Shema Koleinu: The Culmination of Our Petitions
Method note: mcp__workspace__web_fetch against Sefaria (texts API). Aruch HaShulchan, Bach, Iyun Tefillah and Zohar were not retrievable and were left UNCERTAIN (flags added). Corrections applied in place to the final MM HTML (body + notes); fn19 (Rashi) added.
- **fn1 (Megillah 17b)** — **CORRECTED** to **17b-18a**: Hoshea 3:5 then Yeshayahu 56:7 ("בית תפילתי") are on 18a; body reworded (David comes -> tefillah comes). Tur 119 and Beis Yosef 119:1 give the same rationale.
- **fn2 (Tur OC 118, 1,800)** — locus VERIFIED, **CORRECTED** attribution: the Tur cites the מדרש דורשי רשומות (not the Zohar) in Boneh Yerushalayim, in support of ולירושלים עירך; no mention of אב הרחמן in 118 or 119. The ש-vs-א conclusion is the speaker's application, flagged. Editorial arithmetic: 19 initials = 1,799 (+1 kollel); with א for ש = 1,500.
- **fn3 (Shaar HaKavanos)** — UNCERTAIN (flag added).
- **fn4 (Taanis 25b)** — VERIFIED (before sunrise / after sunset; both meshalim). Gemara's own answer (משיב הרוח / מוריד הגשם) added.
- **fn5 (AZ 7b-8a)** — **CORRECTED** to **8a**; **be'arai/bekviyus is NOT in the Gemara** (removed; attributed to Taz/AH as presented).
- **fn6 (SA OC 119)** — VERIFIED 119:1-2 (Rabbeinu Yonah, Rama); MB 119:4 viduy/parnasah verified; "majority permits daily" unverified, flagged.
- **fn7 (Taz 119)** — UNCERTAIN: 119:1 has Rabbeinu Yonah's four categories and "בקשה שלו תהיה טפילה", but no be'arai/bekviyus prohibition located.
- **fn8 (MB 119)** — **CORRECTED**: verified s"k 3, 4, 12; the Taz-machloket description and the Kedusha warning not located in 119 (cross-ref siman 122), flagged.
- **fn9 (AH 119)**, **fn13 (Bach)**, **fn11 (Iyun Tefillah)**, **fn14 (Zohar: 1,800 / Rav Yeiva Saba)** — UNCERTAIN; Zohar Vayishlach locus for specifying the sin found via MB 119:2 (Pri Chadash).
- **fn10 (Yaavetz/Landsofer)** — UNCERTAIN; caution added (Yaavetz = Altona/Emden; Prague drasha points to Landsofer).
- **fn12 (Tehillim 37:25)** — VERIFIED.
- **fn19 (new, Rashi Bereishis 30:8)** — **CORRECTED**: "חיבור" is Menachem ben Saruk's reading cited by Rashi; Rashi's own is persistent wrestling (נתעקשתי והפצרתי).
- **Preserved UNCERTAIN (non-Sefaria):** fn15 (R' Yaakov Yosef), fn16 (Brisker Rav), fn17 (Baal Shem Tov), fn18 (R' Schorr); Editorial: "השיבנו בחיים / בא נשלום" possible transcription artifacts (noted in Sefer Edition).
- **Total:** 5 corrections (fn1, fn2 attribution, fn5, fn8, Rashi), 5 confirmations (fn4, fn6 SA, fn12, MB 119:4, Megillah verses), ~12 preserved/flagged. Modified: final MM/2025-07-20 — Shema Koleinu — The Culmination of Our Petitions.html. Sefer Edition: book-rewrites/2025-07-20 — Shema Koleinu — The Culmination of Our Petitions — Sefer Edition.html.

---

## Backfill entry — 2025-08-24 (Batch 8, run 2026-10-05)

### 2025-08-24 — Birkat Modim and Nesias Kapayim
Method note: mcp__workspace__web_fetch against Sefaria (texts API; search-wrapper returned "Unsupported HTTP method" and was not usable). Corrections applied in place to the final MM HTML (body + notes). Ran/Ri Migash, Yerushalmi, Torat Chaim, Beis Yosef, Mishnah Berurah, Avudraham were not retrievable and left UNCERTAIN.
- **fn1 (Sotah 40a, Modim DeRabbanan)** — VERIFIED locus and Rav Pappa's "recite all of them". **CORRECTED** list of formulators: Rav, Shmuel, R. Simai, the sages of Neharde'a in his name, Rav Acha bar Yaakov (not R. Shimon bar Menasya). "ברוך א-ל ההודאות" / "אתה הוא ה' אלהינו" are siddur composite wording, not attributed to individual amoraim in the sugya; body line 104 corrected to the actual Rav / Shmuel formulations.
- **fn2 (Yerushalmi Berachos 2:4, body bows)** — UNCERTAIN (not located); flag added.
- **fn3 (Torat Chaim; Tehillim 150:6)** — UNCERTAIN (Torat Chaim not located); flag added.
- **fn4 (Vayikra Rabbah 9:7)** — VERIFIED (R. Pinchas / R. Levi / R. Yochanan in name of R. Menachem of Galya; korbanos and tefillos/hoda'ah). **CORRECTED** SA locus: **OC 51:9** (all *songs* batel except Mizmor LeTodah, hence said to a melody), not korbanos/tefillos; body adjusted. "Modim" = hoda'ah is the speaker's application.
- **fn5 (Ran, "al she'anu modim lach")** — UNCERTAIN: recording reads "...megash" (Ri Migash?), not located on Sefaria; flag added.
- **fn6 (Rambam SM Aseh 26; Chinuch 378)** — VERIFIED. **CORRECTED**: "בכל מקום, בכל זמן, בכל יום" is not the Chinuch's wording (practiced every day and at all times; body/notes changed to בכל יום ובכל זמן); the "three mitzvos aseh" are R. Yehoshua ben Levi, **Sotah 38b** (non-ascending kohen transgresses three), not the Chinuch; speaker's "fulfills three" is the converse.
- **fn7 (Rambam, Hil. Tefillah ch. 15)** — **CORRECTED** to **ch. 14:1-2** (no nesias kapayim at Mincha: people already ate, perhaps wine, a drunk may not duchen; fast-day Mincha decree; Mincha near sunset like Ne'ilah). Rambam does not call it avodah here; avodah = Sotah 38b.
- **fn8 (Mishnah Tamid 5:1, 7)** — VERIFIED / **CORRECTED**: Tamid 5:1 = three blessings incl. Birkas Kohanim as prayer (Lishkas HaGazis); Tamid **7:2** = kohanim on the Ulam steps, one blessing in the Mikdash, Name as written, hands above head. "Baalei maamados in the azarah" not in these mishnayos (removed; speaker was hedging). Body quote "וידבר ה' אל משה... ויברך את העם" replaced by **Vayikra 9:22** (וישא אהרן את ידיו אל העם ויברכם), the Sotah 38b source for avodah.
- **fn9 (Rema OC 128:44)** — VERIFIED (Ashkenaz custom, Yom Tov only, only at Musaf; livelihood on Shabbos too; Yom Kippur incl. Ne'ilah/Shacharis in some places). **CORRECTED**: Hebrew "quote" was a paraphrase (removed); dibbur/machshavah (Yeshayahu 58:13) is the speaker's elaboration, not in the Rema. "נשבת גמר" (Editorial) not recoverable; omitted in Sefer Edition.
- **fn10 (Beis Yosef 128)** — UNCERTAIN (not retrieved); Aruch HaShulchan 128:64 verifies daily duchening in EY, Egypt, Asia.
- **fn11 (Aruch HaShulchan OC 128)** — locus pinned to **128:64**, VERIFIED "כאילו בת קול יצא שלא להניח לנו לישא כפים". **CORRECTED**: AH records an unnamed tradition ("ומקובלני") of **two** great men of earlier generations, each in his own place; he names neither the Gra nor Reb Chaim and mentions no jail or fire (those are the speaker's/oral tradition; flag added). Body re-worded.
- **fn12 (Lubavitcher Rebbe sicha on Baal HaTanya)**, **fn15 (9/11 beis din)**, **fn16 (Rav Noach Shimonowitz)**, **fn18 (Baal Shem Tov families)**, **fn19 (Rav Elyashiv)**, **fn20 (Pinsk)** — skip-rule (oral/modern/chassidish); preserved, flags kept. fn15 flag extended per Editorial (roster/page count unverified).
- **fn13/fn14 (Sheilas Margolios; Rav Frank)** — **CORRECTED** attribution per the recording (Shiur Review): **R' Efraim Zalman Margolios (of Brody)**, not Rabbi Reuven Margoliot; body "Rabbi Margoliot" changed. Title/work not located on Sefaria: UNCERTAIN, flag added.
- **Body (Editorial)**: garbled "שטעט יקי" resolved from recording ("a yekish shtot, a German city") to יעקישע שטאט.
- **Total:** 9 corrections (fn1, fn4 SA locus, fn6, fn7, fn8, fn9, fn11, fn13/14 author, body Yekkish), 5 confirmations (fn1 locus, fn4 VR, fn6 Rambam/Chinuch, fn9 Rema, fn11 AH quote), ~11 preserved/flagged. Modified: final MM/2025-08-24 — Birkat Modim and Nesias Kapayim.html. Sefer Edition: book-rewrites/2025-08-24 — Birkat Modim and Nesias Kapayim — Sefer Edition.html.


---

## Backfill entries — Batch 7 (ran 2026-10-05; Sefaria pass completed earlier in session)

### 2025-05-25 — Refaeinu and Barech Aleinu
- **CORRECTED**: Megillah 17a → **17b**; Maharam captivity numbers corrected. Modified: final MM/2025-05-25 html.

### 2025-05-26 — Mitzvat Yishuv Eretz Yisrael
- Rambam Melachim/Ishus citations pinned; shalosh shevuos added; Megillas Esther author resolved. No flags found.

### 2025-06-15 — Teka B'Shofar in a Time of War
- **CORRECTED**: fn3, fn7 (Chazon Ish → Chofetz Chaim at Mir), fn10, Hebrew agreement. Pirkei d'R. Eliezer 31 / Megillah 17b VERIFIED. Modified: final MM/2025-06-15 html.

### 2025-06-22 — Hashivah Shofteinu and Birkat HaMinim
- **FLAGGED**: fn14 Yerushalmi Sukkah vs. Sotah 9:13 possible miscitation (warrants final pin).

### 2025-06-29 — Birkat HaMinim and Birkat Al HaTzaddikim
- **FLAGGED**: fn25 Terumot 1:1 vs. Chagigah 3:1; fn7 Tehillim 75:11 variant (warrants final pin).

## Backfill entry — 2025-07-06 (Batch 8, run 2026-10-05)

### 2025-07-06 — Birkat Yerushalayim and Tzemach David
- **fn3 (Tur OC 118)** — VERIFIED; 1,800 count is the darshei reshumos', not Zohar; removed unconfirmed "siman 236".
- **fn7 (Tosefta Berakhot 3:25)** — **CORRECTED**: only David+Jerusalem combination permitted; Yerushalmi tightened to 4:3; unsupported "later split" dropped.
- **fn12 (Yoma 10a)** — VERIFIED (Rome/Persia dispute); Megillah 6 parallel dropped.
- **fn13 (Sanhedrin 98b)** — **CORRECTED**: Menachem is a "some say" opinion, not a school.
- Confirmed: Megillah 17b, Pesachim 54a. Not re-fetched: fn15 Shabbat 31a.
- **UNCERTAIN (non-Sefaria)**: fn6, 11, 17, 21, 22 (Rashi Taanis/third Mikdash, Vital cave, Gra kavanah, acrostic, Hirsch quote). Sefer Edition: Hirsch childhood example attributed to Rav Schwab (Hirsch d. 1888) — editorial note.


---

## 2026-10-11 — Nishmas Kol Chai — Layers, Legends, and the Question of Authorship

- **fn2 (Pesachim 117b/118a)** — **VERIFIED** amud split (mishnah on the fourth cup 117b; "מאי ברכת השיר" 118a). **CORRECTED/pinned**: Nishmas is Rabbi Yochanan's answer, Yehalelucha is Rav Yehuda's; wording added to note.
- **fn3 (Berachos 59)** — **CORRECTED**: 59a → **59b**. The phrase is Rabbi Yochanan's closing of the rain thanksgiving ("אילו פינו מלא שירה כים וכו'", Gemara has no initial vav); Rav Yehuda's formula is "מודים אנחנו לך על כל טיפה וטיפה". 59a (thunder/lightning) lacks it. Body: "(59b ...)" added.
- **fn4 (Berachos 60b)** — **VERIFIED**: מתיר אסורים, זוקף כפופים, פוקח עורים, מלביש ערומים, המעביר חבלי שינה מעיני are there; המשיח אלמים / המפענח נעלמים / סומך נופלים are not in the Gemara's list (noted).
- **fn9 (Bereishis 25:21)** — **VERIFIED** verse text added.
- **fn10 (Berachos 26b; Bereishis 24:63)** — **VERIFIED** (baraita supporting R. Yosei b. R. Chanina; Avraham/Yitzchak/Yaakov with verses). **Machzor Vitry located**: Order of Shabbat §161 "פתרון נשמת" (as numbered on Sefaria): "וכתוב בו יצחק ורבקה ... אין עניין יצחק ורבקה לכאן ... דהא יצחק אבינו תיקן תפילת המנחה". **UNCERTAIN**: the Rav's "later couple" conclusion is not in that text (body now says "as the Rav reports it").
- **fn14 (Avos 1; Berachos 48a)** — **VERIFIED** Avos 1:6/1:8/1:10 pairs; Berachos 48a (Yannai, מלכתא, "שמעון בן שטח אחוה"). **CORRECTED** note: the Gemara does not name the queen Shlomtzion or the king "Alexander Jannaeus".
- **fn17 (Shulchan Aruch OC 580)** — **CORRECTED**: locus is **580:2**; wording is "לא נודע איזה היא הצרה שאירע בו", not "ולא נודע על מה" (header + body fixed); no Rema/Ezra/Shimon Kipa in that text. Baruch Ta'am gloss not on Sefaria: UNCERTAIN.
- **fn1 (SA/Mishnah Berurah OC 52)** — SA 52 is a single se'if (with Rema). **VERIFIED** MB 52:5 (Shabbos: obligated in Nishmas; minimum "ב"ש ותהלה לדוד ונשמת וישתבח") and 52:6. **UNCERTAIN**: "must say Nishmas after davening" not found in MB 52 (52:9 = Torah blessings/אלהי נשמה); flag kept and extended; body prefaced "According to the Rav".
- **fn23 (Beitzah 16a; Taanis 27b)** — **CORRECTED** quote: Beitzah 16a (Resh Lakish) "נשמה יתירה נותן הקדוש ברוך הוא באדם ערב שבת, ולמוצאי שבת נוטלין אותה הימנו"; Taanis 27b "נשמה יתירה ניתנה בו באדם בערב שבת". Old quote ("ניתנה לאדם בערב שבת") was a hybrid.
- **fn24 (Tur OC 281; Devarim 5:15)** — **CORRECTED/located**: Tur OC 281 "ואחר השירה מוסיפין נשמת שיש בו מענין יציאת מצרים, לכך סמכוהו אצל השירה וחותמין בישתבח": the Tur ties **Nishmas** (not Shabbos) to Yetzias Mitzrayim. Body re-worded; Devarim 5:15 VERIFIED; flag tightened.
- **fn26 (Mishnah Yadayim 3:5)** — **VERIFIED**: Rabbi Akiva, "שכל הכתובים קודש ושיר השירים קודש קדשים"; the Rav's "Gemara" is a Mishnah. Rokeach part not checkable.
- **fn5 (Chida, Simchas HaRegel)** — index **VERIFIED** (Chida, Haggadah commentary, c. 1758-82, Livorno 1782); passage text not retrievable: **UNCERTAIN**.
- **fn28 (Yesod VeShoresh HaAvodah)** — index VERIFIED (R. Alexander Ziskind, c. 1769-81, pub. 1782); Third Gate (שער השיר) = Pesukei DeZimra; Nishmas/simchah passage **UNCERTAIN** (not located).
- **fn18, fn19, fn21, fn22 (Machzor Vitry Peter passage; Sefer Chasidim; Avodah piyut; Nishmas daily)** — **UNCERTAIN**: not located in Sefaria's Machzor Vitry (Order of Shabbat §§155-168, Laws of Shabbat, Order of Yom Kippur §354 has only a rubric "אתה כוננת") nor, for Sefer Chasidim, found; flags extended.
- **Not checkable on Sefaria / skip-rule**: fn6 (Algazi), fn7 (Gaonic siddurim not indexed as texts), fn8, fn11 (Rokeach not indexed), fn12, fn13, fn15, fn16, fn20 (New Testament), fn25, fn27, fn29.
- **Total:** 8 corrections (fn3, fn14 note, fn17, fn23, fn24, fn2 attribution pin, fn1 body attribution, fn10 body attribution), 9 verified (fn2, fn4, fn9, fn10, fn14, fn17 locus, fn23, fn24 Devarim, fn26), ~8 UNCERTAIN, ~12 not checkable/skipped. Modified: final MM/2026-10-11 — Nishmas Kol Chai — Layers, Legends, and the Question of Authorship.html.


### 2026-10-11 addendum — reconciled to Sofer.ai transcript

- **fn25 (Tosafos Pesachim 118a, d"h רבי יוחנן אמר נשמת כל חי)** — **LOCATED/VERIFIED** on Sefaria (Tosafot on Pesachim 118a:1): "וקורא נשמת כל חי ברכת השיר לפי שבשבתות אומרים אותו אחר פסוקי דזמרה"; "רבינו חיים כהן לא היה חותם ביהללוך כי אם בנשמת לבדו". The Rav (Sofer) says "Tosafos in Pesachim" holds it was said in Chazal's time while Gaonic siddurim say only yechidim; **UNCERTAIN/flagged**: the Tosafos text does not say so explicitly (only the Shabbos practice). The Plaud-based attribution (Tosafos = individuals only) was reversed per Sofer.
- **fn3 (Shulchan Aruch OC 221)** — **VERIFIED/added**: the Rav's "a whole siman" = Orach Chaim 221 (ברכת הודאת הגשמים): 221:1 + Rema (custom not to recite today); 221:2 "מודים אנחנו לך ה' אלהינו על כל טפה וטפה". Siman number is the editor's identification (flagged).
- **fn1 (Mishnah Berurah 52:5)** — **RE-CHECKED**: text "עוד כתב דבשבת מחוייב לומר נשמת והיא נקראת [בפסחים קי"ח] ברכת השיר" (the Rav's Pesachim 118 reference matches); still **no** statement that a skipped Nishmas is said after davening. Sofer shows the Rav attributes that to the Mishnah Berurah; flag kept (UNCERTAIN).
- **fn2 (Pesachim)** — pinned to the Rav's own daf: 118a (Sofer: "קי"ח ע"א"); 117b Mishnah remains the editor's.
- **fn4 (Berachos 60b)** — Rav's daf given in Sofer as "ס׳ ס״א" (60-61); content previously VERIFIED at 60b; flag updated, no new text check.
- **fn26 (Yadayim 3:5)** — Sofer: the Rav says "Mishnah" (not "Gemara"); Mishnah previously VERIFIED, wording only.
- **fn6 (Algazi)** — Sefaria search (name API) returned no topic for Yisrael Yaakov Algazi / Yom Tov Algazi: **not checkable**; Sofer: Rav says "the Maharit Algazi's son", name "רב יעקב ישראל אלגאזי"; family relation flagged for verification.
- **fn17 (SA OC 580:2 / Baruch Ta'am)** — no change to the Sefaria text; Sofer shows the Rav's "ולא נודע למה" is a paraphrase and that "מצאתי כתב יד" is the Baruch Ta'am's phrase (not the Rav seeing a manuscript); Baruch Ta'am is father-in-law (not father) of the Tzanzer Rav per the Rav. Gloss still not on Sefaria: UNCERTAIN.
- **Not checkable / unchanged**: fn5, fn7, fn8, fn10-fn16, fn18-fn22 (as in the earlier entry), fn27-fn29. Modified: final MM/2026-10-11 — Nishmas Kol Chai — Layers, Legends, and the Question of Authorship.html.

## Backfill entry — 2025-09-14 (run 2026-10-12)

### 2025-09-14 — Machnisei Rachamim and the Question of Intermediaries
Method note: WebFetch against Sefaria (v3 texts API, name/index APIs; search-wrapper returned "Unsupported HTTP method" and was not usable). Corrections applied in place to the final MM HTML (body + notes). One WebFetch (Nimukei Yosef on Bava Batra 116a, name API) was rate-limited (HTTP 429) and not retried; the Nimukei Yosef text, Mahari Bruna passage, Ramban's Toras Hashem Temimah (not on Sefaria), Maharit Asad (not on Sefaria; Sefaria's "Maharit" is Yosef Trani), Igros Moshe and R. Yaakov bar Yakar's commentary were not located and left UNCERTAIN. No Hebrew twin exists for this date.
- **fn2 (Rambam AZ 2:1–2; Yesodei HaTorah 1:6)** — **CORRECTED**: Dor Enosh is **Hil. Avodah Zarah 1:1** (stars/spheres as servants who minister before Him); AZ **2:1** VERIFIED (essence of the prohibition: serving any creature, angel included, even knowing God is true God); YT 1:6 VERIFIED but is knowledge of God's *existence* (Shemos 20:2) + prohibition of another god (20:3), not "Oneness". Added the actual source of the quoted "ואין לזולתו ראוי להתפלל": 5th principle, Rambam on Mishnah Sanhedrin 10 (Intro to Perek Chelek) — VERIFIED (intermediaries forbidden).
- **fn3 (Yerushalmi Berachos 9:1)** — VERIFIED ("flesh and blood has a protector… cry neither to Michael nor to Gabriel, but to Me, and I shall answer immediately"; only these lines checked).
- **fn4 / fn6 (Ramban, Toras Hashem Temimah)** — UNCERTAIN (not located; derashah not on Sefaria); caveats added: wording is the lecturer's paraphrase; structure/edition details are from the write-up, unverified.
- **fn5 (Shabbos 12b)** — text VERIFIED (R. Yochanan: whoever asks needs in Aramaic, the ministering angels do not attend to him; the sick person is different; same in Sotah 33a). **CORRECTED** characterization: it is not a prohibition of asking angels and not the Ramban's source; the lecturer raised it as a kashya. Body line rewritten accordingly. Cross-ref Sanhedrin 38b (Rav Idit, "do not exchange Me for him") VERIFIED, noted as not cited by the lecturer.
- **fn7 (Chasam Sofer OC 166)** — locus VERIFIED (responsum on Machnisei Rachamim, addressed to R. Meir av beis din of Yarmut; relies on the Maharal; "מכניסי רחמים דרכי להאריך בנפילת אפים"). **CORRECTED**: it cites the Ramban *on the Torah* (Bereishis 25:22, "ותלך לדרוש") not the derashah, and concludes the piyyut may be omitted following the Maharal; "does not change the public nusach", Rav Amram and "nobody noticed" are the lecturer's report, not located in OC 166.
- **fn8 (Maharal)** — **CORRECTED/pinned** to **Netivot Olam, Netiv HaAvodah ch. 12**; VERIFIED: objects to "הכניסו רחמינו", allows an instruction-to-appointed-angels reading, prefers the future "מכניסי רחמים יכניסו רחמינו" so that the address to God is unmistakable (the lecturer's "command" noted as his presentation).
- **fn9 (Seder Rav Amram)** — **CORRECTED** (general knowledge, not on Sefaria): "Ashkenazi-style" is anachronistic; it is a Babylonian geonic siddur. Presence of Machnisei Rachamim in it and the Chasam Sofer link: UNCERTAIN (caveat added).
- **fn10 / fn11 (Maharit Asad), fn12 (Igros Moshe)** — UNCERTAIN (not on Sefaria); fn11 "chillul Hashem" gloss noted as not in the lecturer's account (removed in Sefer Edition).
- **fn13 (Taanis 23b; Bava Basra 116a)** — BB 116a VERIFIED (R. Pinchas bar Chama; Mishlei 16:14). **CORRECTED** Taanis 23b: it concerns Chanan HaNechba (Choni's grandson), to whom schoolchildren were sent, not Choni himself.
- **fn14 (Nimukei Yosef)** — author/dates **CORRECTED/VERIFIED** via Sefaria index: Yosef ibn Habib (Habiba), c. 1330–1410, on the Rif; the Ein Yaakov alternative dropped; body "late 1300s" → "c. 1330–1410". The passage on the French custom: UNCERTAIN (not retrieved).
- **fn15 (R. Yaakov bar Yakar)** — UNCERTAIN (not on Sefaria); seat (Worms vs Mainz) flagged for verification; Rashi/Siddur Rashi/Machzor Vitri claims marked unverified.
- **fn16 (Berachos 18b)** — VERIFIED ("even in death called living").
- **fn17 (Mahari Bruna)** — **CORRECTED** via Sefaria index: Yisrael ben Chaim of Brno, 15th c., student of the **Mahari Weil** (not the Terumas HaDeshen), responsa c. 1430–1480, 111 simanim; passage not located (UNCERTAIN).
- **Body (Shiur Review/transcript)**: "ספרדים" → **"ספרים"** (the sefarim say the Safriel gematria; 381 = 381 checked); garbled "בתחפיסה" → **"בדווקא"** (Editorial; enhanced text).
- **Not located (Sefaria):** Oseh HaShalom practice (SA/Rema OC 582 do not mention it); Mahari Bruna siman; Zevadyah/Midas HaRachamim loci.
- **Total:** 8 corrections (fn2, fn5, fn7, fn8, fn13, fn14, fn17, plus fn9 label from general knowledge) + 2 body fixes (ספרים, בדווקא); 9 confirmations (fn3 Yerushalmi, fn2 AZ 2:1/YT 1:6/Rambam 5th principle, fn5 Shabbos 12b text, fn7 OC 166 locus + practice, fn8 Netiv HaAvodah 12, fn13 BB 116a, fn16 Berachos 18b, Sanhedrin 38b, Gen 25:22/Job 22:28 cross-refs); ~10 preserved/flagged. Modified: final MM/2025-09-14 — Machnisei Rachamim and the Question of Intermediaries.html (backup: tmpbuild/pre_2025-09-14.html). Sefer Edition: book-rewrites/2025-09-14 — Machnisei Rachamim and the Question of Intermediaries — Sefer Edition.html (+ styled.docx).

## Backfill entry — 2025-09-28 (Batch 8, run 2026-10-12)

### 2025-09-28 — The Cholera Epidemic and רבי ישראל סלנטר's Decision on יום כיפור
Method note: WebFetch against Sefaria (texts API v3; search-wrapper returned "Unsupported HTTP method" and was not usable). Corrections applied in place to the final MM HTML (body + notes); no Hebrew twin exists for this date. No Sofer.ai docx for this date. Chasam Sofer cholera responsum, Ketzos/Akiva Eger kiddush position, Biur Halachah, Gedolim fun Unzer Zeit, Almanori, Emes LeYaakov not retrievable and left UNCERTAIN.
- **fn3 (Devarim 4:15; Rambam Rotzeach 11; Berachos 32b)** — VERIFIED Berachos 32b cites ונשמרתם מאד לנפשתיכם (Devarim 4:15). **CORRECTED**: Rambam, Hil. Rotzeach UShemiras HaNefesh **11:4** grounds the duty in **Devarim 4:9** (השמר לך ושמור נפשך מאד), not 4:15; "pikuach nefesh overrides" rests on וחי בהם (Yoma 85b, VERIFIED "ולא שימות בהם").
- **fn4 (SA OC 618; MB 618:21)** — VERIFIED locus (10 seifim). **CORRECTED**: seif 1 = patient vs. physician, 2–5 conflicting physicians/doubt, 6 non-expert physician, **7 = the measures (about two-thirds of a medium egg, pause of the time to eat four eggs; drink כמלא לוגמיו)**, 8 urgent need, 10 Ya'aleh VeYavo in Birkas HaMazon; the "ככותבת הגסה" measure is not in 618:7. MB 618:21 VERIFIED (patient tests his own tolerance; Chasam Sofer ח"ו סי' ט"ז, 9 minutes = time to eat a peras); Chasam Sofer Collected Responsa 16 VERIFIED to state "חצי מיל שהוא ט' מינוטין" (dated Slichos 5594, a different question).
- **fn5 (Ketzos HaChoshen on kiddush when YK falls on Shabbos)** — UNCERTAIN (not located; audio reads "kiveh eger", possibly Rabbi Akiva Eger). VERIFIED instead: Magen Avraham 618:10 (sick person who ate need not make kiddush — berachah levatalah) and Mishnah Berurah 618:29 ("קידוש בודאי אין לו לעשות", discusses Ya'aleh VeYavo/Retzei); passage appears to run against the position cited. Note rewritten; flag kept.
- **fn6 (Gedolim fun Unzer Zeit; eyewitness)** — UNCERTAIN (work not located). **CORRECTED** (per audio, Shiur Review): surname **שטראשון** (Strashun), not שטרויסון (6 places); "ראש שטרויסון" → הרש"ש (Shmuel Strashun); unsupported "cited in The Making of a Gadol ad loc." hedged.
- **fn8 (MB / Biur Halachah on the story)** — UNCERTAIN: MB 618:21 and 618:29 contain no reference to Salanter or cholera; Biur Halachah not retrievable. **CORRECTED**: unsupported claims ("Chofetz Chaim's strong language … stands behind", "firsthand weight") removed.
- **fn9 (Yerushalmi Yoma 8:5; Beis Yosef OC 328)** — VERIFIED. **CORRECTED** quote order: הזריז משובח, והנשאל מגונה, והשואל הרי זה שופך דמים (variant reading noted); Beis Yosef on "הנשאל הרי זה מגונה" cites ה"ר ישראל (סימן קנ"ו): the rav should have informed his townspeople in advance — matches the lecturer's explanation.
- **fn10 (Sotah 21b; Rambam Shabbos 2:3)** — VERIFIED Mishnah Sotah 3:4 and Sotah 21b (drowning woman example; the extension to asking a rav is the lecturer's). **CORRECTED**: Rambam Shabbos 2:3 says "ואסור להתמהמה" — the words השואל / שופך דמים are not there (they are SA OC 328:2).
- **fn11 (Tur OC 328)** — VERIFIED ("הנשאל הרי זה מגונה והשואל הרי זה שופך דמים … וחי בהם ולא שימות בהם"); SA OC 328:2 also verified.
- **fn12 (Chasam Sofer, Pressburg cholera 1836)** — UNCERTAIN (not located; OC 157 and 158 checked — other subjects). Lecturer's year/pregnant-woman reasoning preserved as reported; "Verify exact siman" replaced by a "Not located" statement.
- **fn1, fn2, fn7, fn13 (Making of a Gadol; Mekor Baruch; Almanori; Emes LeYaakov)** — non-Sefaria; flags kept. **CORRECTED** fn1: unsupported author dates (1930–2018) removed; fn2: unsupported sentence on modern scholarship (Etkes) removed.
- **Body (Shiur Review / Editorial)**: **CORRECTED** the Hebrew year תר״ח → **תר״ט** (autumn 1848 = 5609; 7 places); **CORRECTED** the elder dayan (רבי יחזקאל לנדא הכהן, anachronistic and a duplicate of "ר׳ איצל הכהן") → **רבי איצל הכהן** with the identification marked unresolved; "ערב יום כיפור" → "in the days before יום כיפור" (talk of 28 Sept 2025 was four days before YK); Baruch Ber Leibowitz "of Kamenetz" added.
- **Total:** 13 corrections (fn3, fn4, fn6, fn8, fn9, fn10, fn1, fn2, תר״ט, dayan name, Strashun, ערב, Kamenetz), 7 confirmations (Berachos 32b, Yoma 85b, SA 618, MB 618:21/29 + MA 618:10, Yerushalmi Yoma 8:5 + Beis Yosef 328, Sotah 21b/Mishnah 3:4, Tur/SA 328), 6 UNCERTAIN (fn5 Ketzos/Akiva Eger, fn6 Gedolim fun Unzer Zeit, fn8 MB/BH, fn12 Chasam Sofer, fn7 Almanori, fn13 Emes LeYaakov). Modified: final MM/2025-09-28 — The Cholera Epidemic and רבי ישראל סלנטר's Decision on יום כיפור.html (backup at ~/tmpbuild/pre_2025-09-28.html). Sefer Edition: book-rewrites/2025-09-28 — The Cholera Epidemic and רבי ישראל סלנטר's Decision on יום כיפור — Sefer Edition.html (+ — styled.docx).

## Backfill entry — 2025-10-19 (Batch 8, run 2026-10-12)

### 2025-10-19 — Siyum Shemoneh Esrei: Yihyu Leratzon, Elokai Netzor, and the Machlokes of Pressburg
Method note: WebFetch against Sefaria (texts API v3; search-wrapper unusable). The source HTML was checked against the cleaned recording transcript as well; several errors inherited from the AI summary (Sandalfon, Zohar, Rema MiPano, "tradition" for "legend", "until all their thoughts") were removed. Corrections applied in place to the final MM HTML (body + notes). Hebrew-twin: none. Backup: tmpbuild/pre_2025-10-19.html.
- **fn1 (Chut HaMeshulash)** — UNCERTAIN (book not on Sefaria). **CORRECTED**: the earlier draft's name/dates for the author could not be verified and were removed; "by a grandson of the Chasam Sofer" kept as the speaker's report. Body: "Rabbeinu Baruch" removed; Pressburg account hedged as single-source (the speaker found it nowhere else).
- **fn2 (Koheles 4:12; Ketubos 62b)** — VERIFIED Ketubos 62b (Rami bar Chama cites the verse of R. Oshaya bar R. Chama bar Bisa, third generation). **CORRECTED**: an earlier draft made Bava Metzia 85a the primary source; reversed. BM 85a (R. Yochanan, Yeshayahu 59:21) is the parallel.
- **fn3 (Berachos 4b, 9b; Tehillim 51:17, 19:15)** — **CORRECTED** loci: placement argued at 9b (not 31a); the nineteen-chapter count resolved by counting chapters 1-2 as one; Hashem Sefasai Tiftach as extension of the tefillah. VERIFIED.
- **fn4 (Rashba, Berachos 17a)** — **CORRECTED**: the position that Yihyu Leratzon precedes Elokai Netzor is the **Rabad's**, cited by the Rashba on 17a (not Rashba's own, and not "Chiddushei HaRashba 31"). The Rashba's own conclusion is UNCERTAIN.
- **fn5 (Rema, SA OC 122:1; Biur HaGra)** — **CORRECTED**: "Rema MiPano" (summary error) replaced with the **Rema's gloss on SA OC 122:1** (VERIFIED: custom of Elokai Netzor before Yihyu, interrupting for Kaddish/Kedushah). Gra's position (Elokai Netzor inside the Amidah) UNCERTAIN: Biur HaGra OC 122 does not mention Elokai Netzor; flag added.
- **fn6 (Mishnah Berurah 122:3)** — VERIFIED ("tov lomar Yihyu Leratzon kodem hatachanunim ve'acharehem"). **CORRECTED** attribution: the two-reasons explanation and "tarti d'sasri" are the speaker's, not located in MB.
- **fn7 (Avudraham)** — UNCERTAIN (location not retrievable); Elokai Netzor said by individuals preserved as the speaker's report; flag kept.
- **fn8 (Berachos 16b-17a)** — VERIFIED list of personal prayers. **CORRECTED**: list of amoraim and sequence (R. Elazar, R. Yochanan, R. Zeira, R. Chiya, Rav, Rebbi, Rav Safra; R. Alexandri, Rava, Mar bereih d'Ravina, Rav Sheshes); wording of Mar's prayer ("...hafer atzasam vekalkel machashavtam," not "until all their thoughts"); the Gemara gives no reason his prayer became standard.
- **fn9 (Berachos 54a; Mishnah Berachos 9:1)** — VERIFIED Mishnah and Rava/lion blessing. **CORRECTED**: locus 54a (not 54b); the compound blessing at each place (ba'aravos u'vagamal); he "went inside" the wall (not "flew"); epithet "melumad b'nissim" not located (flag); geography of Mechoza (Tigris near Ctesiphon, not Mosul) noted as outside Sefaria.
- **fn10 (Berachos 30b-31a; Tosafos; Rema OC 560:2, EH 65:3)** — VERIFIED: Mar made a wedding for his son, broke a cup worth 400 zuzei; Rav Ashi's white-glass cup; Tosafos "mikan nahagu leshaber zechuchis b'nisu'in". **CORRECTED**: the zecher l'churban reason is not in Tosafos; it comes via SA OC 560:2 and the Rema (OC 560:2; EH 65:3) as the custom.
- **fn11 (Tehillim 137:5)** — VERIFIED.
- **fn12 (Tehillim 20:8)** — VERIFIED; Radak there confirms the chariots/Name contrast.
- **fn13 (Radak)** — **CORRECTED** locus: Radak on **Tehillim 19:15** (imrei fi vs. hegyon libi, unspoken thoughts), not 20:8. VERIFIED.
- **fn14 (SA OC 122)** — VERIFIED in outline (se'if 1-3; Rema; MB 122:3).
- **fn15 (Shelah)** — UNCERTAIN: direct attribution of the segulah to the Shelah not located; flag kept.
- **fn16 (Shem Ephraim)** — UNCERTAIN (not located); Sefaria confirms Rashi on Shoftim 20 contains parenthetical passages; flag kept.
- **fn17 (Rashi on Micah 6:9)** — VERIFIED parenthetical passage (venoshiyah yireh shemecha ... hatorah matzilo migehinom). **CORRECTED**: the summary's "sefer Mechlal" / "Tereisar" titles removed; Micah in Trei Asar.
- **fn18 (Siddur Amsterdam 1699)**, **fn19 (Yaavetz)** — UNCERTAIN (not retrievable); flags kept.
- **fn20 (Or HaChaim, Parshas Haazinu)** — **CORRECTED**: summary's "Zohar HaKadosh" (with a Zohar locus that was internally inconsistent) replaced by the speaker's "Or HaChaim HaKadosh" (hedged "I think"); UNCERTAIN, not located in Or HaChaim on Devarim 32.
- **fn21 (Arizal on naming at the bris)**, **fn22 (Bnei Yissaschar / Agra D'Pirka)** — UNCERTAIN (not retrievable); flags kept.
- **Misc.** VERIFIED: Berachos 9b (David, 18 chapters), Bava Basra 165a (avak lashon hara), Mishnah Makkos 3:16, Yeshayahu 42:21. Gematria arithmetic checked: HaShalom = Oseh = Safriel = 381 (not Sandalfon = 280).
- **Total:** 13 corrections (fn1, fn2, fn3, fn4, fn5, fn6, fn8, fn9, fn10, fn13, fn17, fn20, body "Rabbeinu Baruch"/Pressburg hedge), 14 confirmations (Ketubos 62b, Berachos 9b, Tehillim 19:15/20:8/51:17/137:5, Koheles 4:12, Mishnah Berachos 9:1, SA OC 122, MB 122:3, Rema EH 65:3, Mishnah Makkos 3:16, Rashi Micah, Rashi Shoftim parentheses), ~10 preserved/flagged (Gra's position, Rashba's conclusion, Avudraham, Shelah, Shem Ephraim, Amsterdam 1699, Yaavetz, Or HaChaim, Arizal, Bnei Yissaschar, Chofetz Chaim remark, Mechoza geography). Modified: final MM/2025-10-19 — Siyum שמונה עשרה — יהיו לרצון, אלוקי נצור, and the מחלוקת of Pressburg.html. Sefer Edition: book-rewrites/2025-10-19 — Closing the Amidah — Yihyu Leratzon, Elokai Netzor, and the Pressburg Controversy — Sefer Edition.html.

---

## Backfill entry — 2025-10-27 (run 2026-10-18)

### 2025-10-27 — The Depth of Kavanah at the Close of the Amidah: Elokai Netzor, the Four Lema'an-Phrases, and the Three Steps Back
Method note: WebFetch against Sefaria (texts API v3). The source HTML was checked against the cleaned recording transcript and the AI summary; several errors inherited from the summary (truncated Tehillim 19:15, "Rabbah" for Rava, a fabricated blessing and Divine quotation, "midrash" for haggadah, the "lifted 1493" expulsion claim, the wrong Hebrew date) were removed. Corrections applied in place to the final MM HTML (body + notes). Hebrew-twin: none. Backup: tmpbuild/pre_2025-10-27.html.
- **fn1 (Seder HaYom, Tehillim 19:15)** — VERIFIED the count for the full verse (ten words, opening and closing yud, ten yuds if the Name is spelled out). **CORRECTED**: the seven-word truncated quotation restored to the whole verse; the Yigdal identification (summary's, not in the audio), Ein Zeitim and the ten sefiros link removed. Venice 1599 and the Seder HaYom remark UNCERTAIN (not located).
- **fn2 (Rav Amram Gaon)** — UNCERTAIN (placement not retrievable); flag kept as the lecturer's report.
- **fn3 (Avudraham)** — **CORRECTED**: concluding blessing wording hedged (not asserted); "reserved for yechidim" and the dating to the early printers removed as unverified. UNCERTAIN (passage not located).
- **fn4 (Berachos 16b-17a)** — VERIFIED list of personal prayers and Mar's text. **CORRECTED**: the list and sequence of sages; the last word of Mar's prayer is mirmah (not sheker); v'nafshi ke'afar comes partway through, the prayer ends Hashem Tzuri v'Go'ali; the Gemara gives no reason his prayer became standard.
- **fn5 (Gra / Zohar)** — UNCERTAIN (not located); Bereishis 13:16 and 28:14 verified as the dust promises. Zohar attribution kept as the lecturer's hedged report ("I think").
- **fn6 (Maharsha, Berachos 17a)** — UNCERTAIN. The comment as retrieved reads the phrase as continuing the preceding petition; the lecturer's reading was not found there.
- **fn7 (R. Simcha Bunim of Peshischa)** — VERIFIED Sanhedrin 37a (the world was created for me) and Bereishis 18:27. **CORRECTED**: R. Bunim was a leader of the Peshischa school and the Kotzker's teacher, not "founder of Peshischa and rebbe of Kotzk".
- **fn8 (Kli Yakar, Bereishis 28:14)** — VERIFIED that it speaks of dust and Avraham's humility. UNCERTAIN: the dust-and-stars pairing as the lecturer presents it not found; locus unconfirmed.
- **fn9 (Beis Yosef, OC 122)** — VERIFIED Yirmeyahu 14:7 (asei lema'an shemecha). **CORRECTED**: haggadah, not "midrash"; the four things, R. Akiva and R. Eliezer are not in the paragraph (given as the lecturer's report); the unverified verse list removed.
- **fn10 (Chasam Sofer, Noach)** — UNCERTAIN (acronym teaching not found in the text retrieved); kept as reported by his students.
- **fn11 (Bereishis 9:13; Chagigah 16a)** — VERIFIED (rainbow; Chagigah 16a with Yechezkel 1:28).
- **fn12 (Berachos 32b)** — VERIFIED. **CORRECTED**: the gates of prayer are locked per Eichah 3:8; the gates of tears (singular dim'ah) are open per Tehillim 39:13; the body's illogical proof from Eichah 3:44 repaired.
- **fn13 (Eichah 3:44)** — VERIFIED. **CORRECTED**: the claim that it is Rashi's proof-text for the Gemara removed.
- **fn14 (Yoma 53a-b)** — VERIFIED (Mishnah; derivation from Shlomo; maamados and teacher leaving sideways; R. Elazar and R. Yochanan; Rava and Rav Yosef; the blessing yehei ra'ava deteirum reishach akulei karka; three steps at the end of prayer, R. Yehoshua ben Levi in the name of R. Alexandri, Abaye and Rava). **CORRECTED**: Rava, not Rabbah, throughout; the fabricated blessing ("head of all Israel, head of Mechoza") and Divine quotation removed; the claim that "Yoma does not mention the number three" is false and was reversed; the blood-on-the-threshold and Mechoza glosses UNCERTAIN (lecturer's).
- **fn15 (Mishnah Taanis 4:2; Taanis 27a)** — VERIFIED.
- **fn16 (yaal kegam)** — UNCERTAIN (the six exceptions not enumerated). **CORRECTED**: the unverified list and daf references and the Rabbah confusion removed; "two or three hundred" kept as the lecturer's estimate.
- **fn17 (Sanhedrin 96a, Nebuchadnezzar)** — VERIFIED in outline (Baladan, letter to Hizkiyahu, scribe, Gabriel, reward). **CORRECTED**: the Gemara has four steps, not three; the Divine "quotation" ("three steps ... three kings") is not in the passage and was removed; the lecturer's three-steps link and the Beis HaMikdash link attributed to him and to a Rabbi Kalish (unconfirmed).
- **fn18 (Beis Yosef OC 123; R. Yitzchak Abuhav)** — VERIFIED that the Beis Yosef cites "rabbeinu hagadol Mahari"a" for the three mil from Sinai. **CORRECTED**: "expulsion order lifted in 1493" and "led a delegation to Portugal" removed; the biographical narrative otherwise kept as the lecturer's. UNCERTAIN: identification of the Mahari"a with R. Yitzchak Abuhav, the Toledo and King Joao details.
- **fn19 (Shabbos 88b)** — VERIFIED (twelve mil at each utterance; souls departing and revived with the dew of resurrection; Rashi on Shemos 20:15 gives twelve). **CORRECTED**: the invented Hebrew quotation removed; the lecturer's difficulty (three vs twelve) preserved as his own; Mechilta parallel UNCERTAIN.
- **fn20 (Magen Avraham; SA OC 123:1, 102:4)** — VERIFIED SA OC 123:1 (three steps in one bow; left, right; bow) and the Rema's gloss; OC 102:4 (four amos). **CORRECTED**: the unsupported remark about not returning to one's place before the Shatz's repetition removed. UNCERTAIN: the Magen Avraham passage on leaving facing the Aron not located.
- **Body-only.** **CORRECTED**: Hebrew date and weekday (27 Oct 2025 was a Monday, 5 Cheshvan 5786, not 26 Tishrei / Sunday); typos (ח״ח, "Hr Sinai", "sופר", "Reb Moshe" in the Volozhin story, the Mar heading שקר).
- **Misc.** VERIFIED: Hebcal date conversion; Bereishis 18:27; Tehillim 37:11. First-blessing remark (SA OC 101:1 with the Rema) given as cited, not re-fetched.
- **Total:** 18 corrections (fn1, fn3, fn4, fn7, fn9, fn12, fn13, fn14, fn16, fn17, fn18, fn19, fn20, and 5 body-only: date/weekday, Yoma "three" claim, Rabbah to Rava, typos, "midrash" to haggadah), about 17 confirmations, 9 UNCERTAIN/flagged (Seder HaYom, Rav Amram, Avudraham, Gra/Zohar, Maharsha, Kli Yakar pairing, Chasam Sofer, Magen Avraham, Abuhav identification). Modified: final MM/2025-10-27 — The Depth of כוונה in שמונה עשרה.html. Sefer Edition

## Backfill entry — 2025-11-02 (run 2026-10-18)

### 2025-11-02 — Tachanun: The Confession, the Fall on the Face, and the Custom of Omitting It
Method note: WebFetch against Sefaria (v3 texts API; name/index APIs; search-wrapper not used). Corrections applied in place to the final MM HTML (body + notes); the source was also checked against the cleaned recording transcript and the AI summary. Several fetches failed or returned only a summary (Zohar III 222a / I 58b, Ba'er Heitev on SA OC 131, Ritva on Bava Metzia [not on Sefaria], Baal HaTurim on Gen 3:6 [no text], Numbers 16:45, Tur OC 131 returned a summary only), so those items were left UNCERTAIN. Minchas Elazar, Divrei Chaim, the Radoshitzer story, Igros Moshe, the Chazon Ish story, the Chida's account and the Chofetz Chaim are not searchable on Sefaria. Hebrew-twin: none (the "- Copy.html" was ignored). Backup: tmpbuild/pre_2025-11-02.html.
- **Callout (NASA / Armstrong)** — **CORRECTED**: "first space mission" → "first spacewalk, as the message put it" (the recording says spacewalk); the year 1969 was supplied by a listener, now stated; claims left as relayed (unverifiable).
- **fn1 (Zohar III Balak 222a; I 58b; Shaar HaKavanos)** — UNCERTAIN (could not be opened); loci were the write-up's, not the speaker's; the Balak/222a pairing is internally doubtful (flagged, not asserted).
- **fn2 / body (Tur and SA OC 131–134; Arizal "three or four hundred years"; "17th century")** — SA OC 131:1, 131:2 (sitting), 131:4–7, 131:5 (selichos and vidui on a fast day with a bris) VERIFIED. **CORRECTED**: Tur 131 as consulted describes nefilas apayim (Rambam, Rav Natronai, Rav Hai) but does not mention a vidui/Ashamnu before it; the speaker's report that the Tur notes some kehillos is UNCERTAIN and hedged in body and note; the unsupported "Lamenatzeach/Eretz Yisrael distinctions", "simanim 131–134" and "17th century" removed; Arizal dated 1534–1572 against the speaker's round figure.
- **fn3 (Chida)** — UNCERTAIN (work not located); the speaker did not know who the sage was (now stated).
- **fn4 + body (kol hakoeis ke'ilu oved avodah zarah)** — **CORRECTED**: not Shabbos 105b/R. Avin and not Zohar I 27b. The wording is the **Rambam, Hilchos De'os 2:3** ("the early Sages said": anyone who becomes angry is like one who worships idols) — VERIFIED. Shabbos 105b VERIFIED as related only (baraita: tearing garments/breaking vessels in anger = like an idolater; R. Avin on Tehillim 81:10 = the strange god is the evil inclination). Not in Nedarim 22b. Body "The גמרא says" → "The saying of חז״ל is".
- **fn5 (Yesod VeShoresh HaAvodah)** — Nechemiah 9:33 VERIFIED. UNCERTAIN: the midrash's location (write-up's "in his treatment of nefilas apayim" was its own addition, removed), the author's dates (1730–1794 marked unverified), ArtScroll translation (speaker: "I think"). Work exists on Sefaria; passage not searchable.
- **fn6 (Devarim 9:18, 9:25)** — VERIFIED; **CORRECTED** "other crisis moments": both verses retell the same forty days after the calf.
- **fn7 + body (Bamidbar 16:22, 16:45)** — 16:22 VERIFIED (they fell on their faces and said "O God, Source of the breath of all flesh"). **CORRECTED** body: it is **Moshe and Aharon**, not Klal Yisrael (speaker's wording noted); "were forgiven through the falling" marked as the speaker's inference.
- **fn8 + body (Bava Metzia 59b; Mishnah Kelim 5:10; Sanhedrin 68a; Gittin 56b)** — all VERIFIED. **CORRECTED**: the oven was cut into rings with **sand** between them (Kelim 5:10), not "cement"; carob tree/walls detail (walls leaned, neither fell nor straightened); **R. Akiva** volunteered to bring R. Eliezer the news (not merely "joined" the Sages); the Sages' visit and "we are sorry" is the speaker's paraphrase, the Gemara (Sanhedrin 68a) has them visit him ill and R. Yehoshua lift the ban at his death; calendar error: **"thirtieth, not thirty-first"** removed (there is no 31st day; BM 59b: she mistook a full month for a deficient one); R. Yochanan ben Zakkai is not in the BM 59b episode (the ban is led by Rabban Gamliel; Yavne request in Gittin 56b VERIFIED) — framing marked as the speaker's.
- **fn9 (Devarim 30:12; Shemos 23:2)** — VERIFIED; **CORRECTED**: the "acharei rabim lehatot" explanation is **R. Yirmeya's**, not R. Yehoshua's.
- **fn10 (Ritva; Beis Yosef)** — **CORRECTED**: the **Beis Yosef (OC 131) cites Talmidei HaRashba** on BM 59b ("kol yoma lo hava shavka leih limipal al apeih" → no speaking between tefillah and tachanun), not the Ritva; the reshus point is attributed to "the Rishonim" without a name, not to the Ritva. Ritva on Bava Metzia not located on Sefaria (UNCERTAIN).
- **fn11 (Chofetz Chaim)** — **CORRECTED**: Rashi on Bereishis 21:12 VERIFIED but says only that Avraham was inferior to Sarah in prophecy; BM 59a VERIFIED (R. Chelbo; "if your wife is short, bend down and whisper") — neither is a source for the principle; "Shmiras HaLashon" unsupported; removed. The Chofetz Chaim's own source: UNCERTAIN, kept as the speaker's report.
- **fn12 + body (Beis Yosef OC 131; Brisk vs. Vilna)** — **CORRECTED**: the retrieved Beis Yosef does not mention Brisk/Vilna; the speaker said "Bar Heitam" (possibly the Ba'er Heitev — fetch failed; UNCERTAIN), the summary turned it into "Beis Yosef". Rema on SA 131:4 VERIFIED (at Mincha tachanun is said even in the presence of the child); Mishnah Berurah 131:33 VERIFIED for Purim Katan.
- **fn13 (Minchas Elazar)** — not on Sefaria, UNCERTAIN; unsupported superlative ("one of the most quoted poskim") removed.
- **fn14 + body (Divrei Chaim; "נורא עלימה מלך")** — UNCERTAIN; body **CORRECTED** to the **Noam Elimelech** (R. Elimelech of Lizhensk), an identification by date (21 Adar) from a garbled recording; flagged as such.
- **fn15 (Radoshitzer)** — UNCERTAIN; speaker did not identify him; the write-up's identification marked as such. Body: arithmetic noted (5 weeks × 70–80/day ≈ 2,450–2,800, not 5,000).
- **fn16 (days tachanun is omitted)** — VERIFIED SA OC 131:4–7 (Tu B'Av, Tu BiShvat, Rosh Chodesh, Chanukah, Purim, Lag BaOmer, erev YK/RH, Nisan, Tisha B'Av, YK to Sukkos, Rema: Sivan to Shavuos). **CORRECTED**: the speaker's "all of Tishrei after Sukkos" is not in SA 131 (which has YK to Sukkos) — UNCERTAIN, hedged; Shushan Purim/Adar I items removed from the note except Purim Katan (MB 131:33).
- **fn17 (Igros Moshe)** — UNCERTAIN (no responsum given by the speaker); quoted paraphrase marked as such. **fn18 (Chazon Ish)** — UNCERTAIN (oral tradition; dates 1878–1953 not verified).
- **Body (yored, retort, Litvaks/Ashkenazim, Zalman Meltzer, קבלת עולים)** — **CORRECTED**: "יורד" → "יורד מנכסיו"; the visitor's unintelligible retort removed; "Litvaks do; Ashkenazim who follow the SA" → "Litvaks do, and others"; "מלמדי זלמן… his grandson" removed as unsupported (recording unclear); "קבלת עולים" (unintelligible) removed; yahrzeit fast VERIFIED as SA YD 402:12 (main text, not the Rema).
- **Not located / not relied on:** the Baal HaTurim aside on Chavah striking Adam; the Babylonian yeshivos saying tachanun on Chanukah/Purim; Brisk/Vilna dispute.
- **Total:** 17 corrections (callout, fn2, fn4, fn6, fn7/body Korach, fn8/body oven+Akiva+calendar+ban, fn9, fn10, fn11, fn12/body Brisk-Vilna, fn13, fn14/body Noam Elimelech, fn16, body Arizal dates, body yored/retort/arithmetic, body Litvaks/Zalman Meltzer/kabbalas olim, fn5), ~19 confirmations (BM 59a/59b, Mishnah Kelim 5:10, Sanhedrin 68a, Gittin 56b, Rambam Deos 2:3, Shabbos 105b text, Tehillim 81:10, Nechemiah 9:33, Devarim 9:18/9:25/30:12, Shemos 23:2, Bamidbar 16:22, SA OC 131:1/2/4–7, Rema 131:4, MB 131:33, Beis Yosef 131, SA YD 402:12, Rashi Bereishis 21:12), ~13 UNCERTAIN/preserved with flags (fn1 Zohar loci, Tur vidui claim, fn3 Chida, fn5 midrash locus, Ritva, Chofetz Chaim, Minchas Elazar, Divrei Chaim, Radoshitzer, Ba'er Heitev/Bar Heitam, Igros Moshe, Chazon Ish, Tishrei-after-Sukkos). Modified: final MM/2025-11-02 — שיעור על תחנון.html (backup: tmpbuild/pre_2025-11-02.html). Sefer Edition: book-rewrites/2025-11-02 — Tachanun — The Confession, the Fall on the Face, and the Custom of Omitting It — Sefer Edition.html (+ — styled.docx).

## Backfill entry — 2025-11-10 (run 2026-10-18)

### 2025-11-10 — תחנון, נפילת אפים, and the Origins of והוא רחום

Method: every note-academic flag and Sefaria-indexed citation was checked against the Sefaria v3 texts API (WebFetch); non-Sefaria sources (Zohar locus where unreachable, Rivash, Levush, Kol Bo/Rokeach, Gra/Maaseh Rav, Hanover/Epstein/Emden dates) were not fabricated. Hanover, Kitzur Shelah (1683) and Emden dates were cross-checked against secondary (Wikipedia) sources only. No Hebrew twin exists for this date.

- CORRECTED — Body date: recording dated 10 Nov 2025 = י״ט חשון (not 11 Cheshvan); header and footer fixed.
- UNCERTAIN — fn1 Zohar locus (Nefilas Apayim / Tehillim 25 danger): could not be located; flagged.
- VERIFIED — fn2 Rosh Hashanah 17b (Yochanan; Moshe; Thirteen Attributes; tallis).
- CORRECTED — fn3 Maharsha (Chidushei Agados, RH 17b): quote verified; white garment is טלית לבנה, rewritten with the verified wording.
- VERIFIED — Psalms 104:2 (עוטה אור כשלמה).
- CORRECTED — fn4: Tur (OC 131) citing Rav Natronai, Aruch HaShulchan, and Berachos 27b verified; Rambam 5:13 and Rosh dropped as unsupported; "שלחן ערוך" corrected to ערוך השלחן; "Rav Heschel" replaced with "a participant".
- UNCERTAIN — fn4 Rivash responsum (that Nefilas Apayim is optional): not located.
- VERIFIED — fn5 Genesis 22:24 (ומעכה / תחש list); UNCERTAIN — Baal Shem Tov acronym source.
- UNCERTAIN — fn6 Levush (different chapter): not located.
- VERIFIED — Bava Metzia 59b (R. Eliezer fell on his face; Rabban Gamliel).
- CORRECTED — fn7: "seated" changed to "without falling"; VERIFIED Aruch HaShulchan; Berachos 27b (Maariv optional).
- VERIFIED — fn8 II Samuel 24:13–15.
- CORRECTED — fn9: חרם wording changed to קול קורא; verse corrected to ויאמר דוד אל גד; 1683 dating added as secondary note.
- UNCERTAIN — fn10 publication details of the cited work: marked unverified.
- CORRECTED — fn11 gematria: reported as lecturer's figure; arithmetic note (1643 vs 814) added.
- CORRECTED — fn12: "ויהי נועם" section replaced with "ויאמר דוד אל גד"; fully rewritten.
- CORRECTED — fn13: Hanover biography corrected; Epstein's name corrected to יחיאל, dating hedged (1683).
- CORRECTED — fn14 rewritten; "Mishnah Berurah" changed to "(as heard) מעשה רב"; "Siddur Bnei Yissaschar" changed to an unidentified Italian kabbalist's work (possibly משנת חסידים). UNCERTAIN — both identifications are inferences.
- VERIFIED — Shabbos 129b; CORRECTED — fn15 (BK 82a) and fn16 (Ketubos/Shabbos 129b) rewritten.
- CORRECTED — Section VI: קיצץ בנטיעות (Chagigah 14b VERIFIED) replaces "מקצת בנטיעת"; SA OC 131:3 night rule and OC 134 cited, with note that SA presupposes tachanun at Mincha.
- UNCERTAIN — fn17 Kol Bo siman 11 does not contain the story; Rokeach not located.
- VERIFIED — fn18 Isaiah.
- CORRECTED — fn19 rewritten (Sanhedrin 95b has no Hezekiah prayer); VERIFIED 2 Kings 19:35.
- CORRECTED — Azriel letters sentence rewritten; note added that the Hezekiah stanza words are reconstructed from an indistinct source.

Total: 20 CORRECTED, 12 VERIFIED, 8 UNCERTAIN (approximate tally by bullet; some bullets combine statuses).

Modified: final MM/2025-11-10 — תחנון, נפילת אפים, and the Origins of והוא רחום.html (in place; backup tmpbuild/pre_2025-11-10.html). No Hebrew twin. Footnotes 1–19 contiguous and matched.

## 2026-10-18 — Kel Odon — The Silent Angels, the Hefsek Debate, and Dancing on Shabbos

- **fn3 (Tosafos Sanhedrin 37b d"h מכנף הארץ זמירות שמענו; Yeshayahu 6:2)** — **CORRECTED**: the Rav says the six-wing verse is in Yechezkel; Yechezkel 1:6 gives four wings (VERIFIED), Yeshayahu 6:2 gives six. Tosafos (Vilna, opening lines) VERIFIED: "וכל כנף הוא אומר שירה אחת ביום בששת ימי החול"; speaks of the חיות. **UNCERTAIN**: the Rav's "I want to hear my children" detail not located in the part retrieved.
- **fn4 (Chullin 91b)** — **VERIFIED** (editor's cross-reference): angels do not say shirah above until Israel say it below; order differs from the Rav's picture, flagged.
- **fn5 (Bereishis Rabbah 1:3; Tehillim 104:3-4)** — **VERIFIED** R. Yochanan: second day (Tehillim 104:3-4); **CORRECTED**: R. Chanina gives the **fifth** day, not "the fourth" (body and Section VIII annotated). **UNCERTAIN**: which Rashi "implies" Monday (Rashi on Bereishis 1:1, 1:7 do not state it); "before the world" not located.
- **fn6 (Berachos 4b)** — **CORRECTED**: 4a → **4b** (Michael one flight, Gavriel two; Tosefta adds Eliyahu four, Angel of Death eight). Question itself not preserved on the recording.
- **fn8 (Rambam, Order of Prayer, end of Sefer Ahavah)** — **VERIFIED** in outline: Shabbos has נשמת, ישתבח, then יוצר אור ובורא חשך; the additions do not appear in the text retrieved.
- **fn9 (Tur OC 281)** — **CORRECTED/narrowed**: the Tur's sentence names only לאל אשר שבת for Toledo ("ובטוליטולא אין אומרים אותו"; Ashkenaz and France say it, Rav Amram also wrote it); אל אדון is not mentioned. **UNCERTAIN** as to the Rav's inclusion of אל אדון.
- **fn13 (Shulchan Aruch OC 54:3)** — **VERIFIED**: speaking between Yishtabach and Yotzer; "returns from the battle lines". Siman is the editor's identification.
- **fn15 (Or Zarua; Magen Avraham; Rema SA OC 281:1; Mishnah Berurah 281:3)** — **VERIFIED** Rema 281:1 "מלבד אם לא אמר לאל אשר שבת וכו' מחזירין אותו" and MB 281:3 (make-up after the Shemoneh Esrei without a berachah, limited to לאל אשר שבת; Chayei Adam: do not skip it to pray with the tzibbur). **CORRECTED** (flag split): the Rav's extension to אל אדון and his "skip it, yes" are contrary to MB/Chayei Adam. **UNCERTAIN**: Or Zarua and Magen Avraham wordings not located.
- **fn16 (Shulchan Aruch OC 138:1, Rema)** — **VERIFIED**: "להתחיל בדבר טוב ולסיים בדבר טוב" is in the Rema's gloss; Mechaber is the three-verse rule.
- **fn17 (Vayikra 5:26; Maor VaShemesh)** — **VERIFIED** verse and the acrostic ל-א-ש-מ-ה-ב-ה (checked letter by letter); Maor VaShemesh author/dates (R. Kalonymus Kalman Epstein, c. 1817-23, pub. 1842) VERIFIED on Sefaria. **UNCERTAIN**: the custom (Apter Rav) not located.
- **fn18 (Bereishis 22:24; Imrei Noam)** — **VERIFIED** verse and both acrostics (תחש = תקעו חודש שופר; מעכה = מלוך על כל העולם). **UNCERTAIN**: Imrei Noam passage; Rav calls the author "a son of the Ropshitzer", likely a grandson (hedged, unverified).
- **fn19 (Megillah 23a; Esther 1:14)** — **CORRECTED**: the Gemara derives the seven readers of Shabbos from the seven who saw the king's face (רואי פני המלך), not from sarisim; seven-sarisim wording was the congregant's.
- **fn21 (Avodah Zarah 8a; Bereishis Rabbah 22:13)** — **CORRECTED** (as the Rav's understanding): Avodah Zarah 8a does not state Adam's teshuvah or mention Shabbos; Bereishis Rabbah 22:13 (Adam says מזמור שיר ליום השבת after Cain's repentance) VERIFIED as cross-reference.
- **fn22 (Shulchan Aruch OC 339:3)** — **VERIFIED**: אין מספקין ואין מטפחין ואין מרקדין; Rema notes the practice of clapping and dancing and permitting authorities.
- **Not checkable / unchanged (UNCERTAIN, not located on Sefaria)**: fn1 (recap), fn2 (R. Chaim Vital), fn7 (Rav Saadia's siddur), fn10 (Sefer HaIttim), fn11 (Sefer HaPardes; attribution to Rashi flagged), fn12 (Beis Yosef), fn14 (Shir HaMaalos aside), fn20 (Zohar passage), fn23 (Landa hakdama / Talner tish), fn24 (Wolfson, personal testimony), fn25 (Rokeach; Rema 281:1 "להאריך ולהנעים" noted as parallel).
- **Total:** 8 corrections (fn3, fn5, fn6, fn9, fn15 narrowing, fn19, fn21, fn18 hedge) plus Sofer-over-Plaud exclusions (Sefer HaEshkol, Yad HaMelekh, R. Yehoshua Horowitz, named participants), ~13 verified (fn3 Tosafos, fn4, fn5 R. Yochanan, fn8, fn13, fn15 Rema/MB, fn16, fn17, fn18 verse/acrostics, fn22, plus Isaiah 6:2, Ezekiel 1:6, Gen 22:24), ~11 UNCERTAIN, ~11 not checkable. Modified: final MM/2026-10-18 — Kel Odon — The Silent Angels, the Hefsek Debate, and Dancing on Shabbos.html.

## 2026-10-25 — Shabbos Shemoneh Esrei — Why Seven, the ישמח משה Machloikes, and the Kedushah of Eretz Yisrael

- **fn1 (yahrzeit; "מה כאן עומד ומשמש")** — **UNCERTAIN**: source of the Aharon phrase not located; Hebrew date on recording garbled ("ט' סיון"), text says only "Tuesday". Plaud "ticket/chicken Tuesday" rejected (Sofer: תיקון).
- **fn2 (Berachos 28b)** — **VERIFIED**: Shmuel HaKatan instituted the berachah of the heretics (Rabban Gamliel's question quoted); continuation not retrieved.
- **fn3 (Berachos 21a; SA OC 268; Tur OC 268)** — **VERIFIED**: finish the berachah, "it is the Sages who did not impose upon him in deference to Shabbat"; SA OC 268 Hebrew (Sefaria presents as seif 2; English inferred seif 1).
- **fn4 (Yerushalmi, Rav Abba at Modim)** — **UNCERTAIN**: not located; Yerushalmi Berachos 1:5 has Rebbi Abba bar Zavda's thanksgiving formula only. Rav's "tanna" description flagged.
- **fn5 (Menachos 43b; Nishmas הן הם)** — **VERIFIED**: Rabbi Meir's hundred berachos; Rav Chiya bar Avya's spices; gematria 55+45=100. **UNCERTAIN**: author of the remez.
- **fn6 (Rishonim "ממהרים"; Shabbos 118b; Meiri)** — **UNCERTAIN**: wording not located; Shabbos 118b (English) has no such statement; Meiri not fetchable.
- **fn7 (Yerushalmi Shabbos 15:3)** — **VERIFIED**: "It is forbidden to pray for his needs on the Sabbath."
- **fn8 (Midrash Tanchuma Vayera 1)** — **CORRECTED**: parsha is Vayera, not "Vaeira"; the Sefaria text opens "how many blessings does a person pray each day"; "for sanctification, for joy and rest and not for sorrow" and Tehillim 119:164 VERIFIED. **UNCERTAIN**: the Rav's lines "אסור לתבוע צרכיו / נמצא שמחלל" not found (צרכיו absent); R' Tanchuma bar Abba is an amora, not a tanna (flagged).
- **fn9 (Tehillim 92; 119:164)** — **VERIFIED**: Name appears 7 times (vv. 2, 5, 6, 9, 10, 14, 16); 119:164 "seven times each day".
- **fn10 (Yaavetz siddur)** — **UNCERTAIN**: not located.
- **fn11 (Tur OC 292)** — **VERIFIED**: אתה קדשת/שבת בראשית, ישמח משה/מתן תורה, אתה אחד/עתיד; "דלכולי עלמא בשבת ניתנה תורה". Pharaoh not mentioned in this siman.
- **fn12 (Avudraham, wedding model)** — **UNCERTAIN**: not located.
- **fn13 (Rashi, Pardes, Machzor Vitry, Rabbeinu Tam)** — **UNCERTAIN**: Machzor Vitry fetch failed; Pardes/attribution to Rashi flagged; no passage located.
- **fn14 (Shemos Rabbah 1:28)** — **VERIFIED** in outline: Moshe to Pharaoh, "one day a week", "instituted the day of Shabbat for rest". **UNCERTAIN**: the Tur as source of this reading, and "מדרש מגילות".
- **fn15 (Shabbos 86b)** — **VERIFIED**: "everyone agrees that the Torah was given on Shabbat" (Rava); R' Yosei disputes only the date. **UNCERTAIN**: Panim Yafos (Noach) passage.
- **fn16 (Masechet Soferim)** — **UNCERTAIN**: the Rav's claim (no weekday Kedushah in Eretz Yisrael) not located; Sefaria Soferim (ch. 19) reader says Kedushah at Mincha, not morning, which is a different pattern; Chida not located.
- **fn17 (Vayikra 22:32; Berachos 21b)** — **VERIFIED**: Kedushah requires ten, derived from ונקדשתי. Rav's "Midrash: angels say Kedushah daily" not located.
- **fn18 (Cairo Genizah; Pirkoi ben Baboi)** — **UNCERTAIN**: not on Sefaria; "two nuns" and "738" flagged for editor.
- **fn19 (calendar dispute)** — **UNCERTAIN**: not on Sefaria; chronology (921-922, Saadia) flagged.
- **fn20 (Chasam Sofer, Pressburg)** — **UNCERTAIN**: responsum not located.
- **fn21 (Eretz Tzvi, א' ו' ח')** — **UNCERTAIN**: responsum not located; reported as chiddush, no change advocated.
- **Total:** 1 correction (fn8 parsha/wording), ~11 verified, ~11 UNCERTAIN/not checkable. Sofer-over-Plaud choices: "תיקון Tuesday" vs "ticket/chicken"; Rokeach-style misattributions none this week; Plaud's "Yaavetz/Sheva Berachos" and Yismach Moshe points confirmed by Sofer. Modified: final MM/2026-10-25 — Shabbos Shemoneh Esrei — Why Seven, the ישמח משה Machloikes, and the Kedushah of Eretz Yisrael.html

## 2025-11-23 — סיום תחנון and Opening the ארון קודש

- **fn1 (Siddur Rashi; Shomer Yisrael)** — **CORRECTED** (in shiur text, as the Rav's slip): the Rav said Ashkenazic siddurim "of the 1200s such as Rashi"; Siddur Rashi dates to c. 1080–1120 (Sefaria), so text now says the lecturer said "the 1200s" but it dates to about 1100. Buber–Freimann 1911 as given on Sefaria.
- **fn2 (Siddur Shaar HaShamayim; Shelah's testament; R. Nasan Adler)** — **UNCERTAIN**: missing stanza (שומר גוי קדוש) and printing details not on Sefaria; recording gives R. Nasan Adler (earlier draft said Binyamin, corrected).
- **fn3 (Maaseh Rav)** — **UNCERTAIN**: Gra only on a public fast not located.
- **fn4 (Taanis 25b)** — **VERIFIED** (story of R. Akiva, Avinu Malkeinu).
- **fn5 (Mishnah Berurah 131:9)** — **VERIFIED / CORRECTED**: Sefaria reads ואנחנו לא נדע בישיבה מה נעשה בעמידה, attributed to the Shelah; earlier draft had זכרנו, corrected to מה נעשה. Unverified Beis Yosef/Rivash sentence removed.
- **fn6 (Tehillim 79:8)** — **VERIFIED** (verse form אל תזכר; siddur אל תזכור).
- **fn7 (Ach Pri Tevuah)** — **UNCERTAIN**: not on Sefaria; author ambiguous on recording (Lisker vs R. Yeshayahle of Kretschnif).
- **fn8 (Bereishis 24:65)** — **VERIFIED** (ותקח הצעיף ותתכס).
- **fn9 (Berachos 3b)** — **VERIFIED**: lyre over David's bed; "Our master, the king, your nation requires sustenance". **UNCERTAIN**: the words כי אם ראש חודש ושבת are not in the passage (kept as the Rav's quote of the Lisker).
- **fn10 (Shabbos 31a)** — **VERIFIED**: "Did you conduct business faithfully? Did you set times for Torah?"
- **fn11 (Rambam, Tefillah)** — **UNCERTAIN**: Kaddish before/after Shema not located. Rambam Prayer 5:13 (sits, then falls on his face) retrieved; bears on the Rav's garbled remark on sitting after nefilas apayim (Open Question).
- **fn12 (Rabbeinu Manoach)** — **UNCERTAIN**: half-Kaddish reason not located.
- **fn13 (Zohar II 206a)** — **UNCERTAIN**: passage not retrieved; earlier invented Aramaic quotation removed.
- **fn14 (Chida)** — **UNCERTAIN**: work/siman not named; earlier Birkei Yosef citation and gabbai/bizayon details removed.
- **fn15 (Yeshayahu 2:3)** — **VERIFIED**.
- **fn16 (Keter Shem Tov)** — **UNCERTAIN**: not located.
- **fn17 (Gra on sages of Italy; Machzor Bnei Roma)** — **UNCERTAIN**: not located.
- **fn18 (Shibbolei HaLeket)** — **UNCERTAIN**: rite details are the Rav's report.
- **fn19 (Machzor Vitry)** — **VERIFIED**: Mon/Thu courts alike, increase prayer and mercy. **UNCERTAIN**: הצילנו מכל רע not located in the passage.
- **fn20 (Kesubos 1:1; Megillah 1)** — **VERIFIED** as pointers (court on Monday and Thursday).
- **fn21 (Sidur HaRokeach)** — **UNCERTAIN**: not located.
- **fn22 (Avudraham)** — **VERIFIED**: חמשים תיבות כנגד עשרת הדברות וארבעים יום; "error to say only one" **UNCERTAIN**.
- **fn23 (Rashi Bamidbar 10:35, Tanchuma)** — **VERIFIED**: ark three days ahead; "Stay and wait for us, do not travel further away from us"; Tanchuma (Vayakhel). Earlier invented leveling-mountains/snakes detail removed.
- **fn24 (Bamidbar 10:35)** — **VERIFIED**.
- **fn25 (Zohar first printing)** — **CORRECTED**: Rav said Turkey 1557/1559; Sefaria gives Mantua 1558 (Cremona 1559–60). Rav's words kept, correction in text and note.
- **fn26 (Magen Avraham)** — **CORRECTED**: OC 282 (opening comment), not 134. Reasoning from כתרך and Mon/Thu exclusion **UNCERTAIN**, the Rav's report.
- **fn27 (Mishnah Berurah 134:13)** — **VERIFIED**: ומנהג העולם לומר בריך שמיה בשעת הוצאת הס"ת בין בחול בין בשבת. "Until opened on the bimah" **UNCERTAIN** (Rav's statement; unsupported sentence softened).
- **fn28 (Yesod VeShoresh HaAvodah; Chida)** — **UNCERTAIN**: not located; claim that the Chida "codifies with halachic force" in Birkei Yosef softened to the Rav's report.
- **Total:** 5 corrections (fn1 date, fn5 sit/stand, fn25 Zohar printing, fn26 siman, Nasan Adler/date fixes), ~12 verified, ~14 UNCERTAIN. Also corrected: Hebrew date כ״ג חשון -> ג׳ כסלו תשפ״ו (Summary had תשפ״ה); מתרצה ברחמים ומתפייס (Summary garbled "מזריזין ... ומספיסין"); "next week" Sabbatean promise unsupported. Modified: final MM/2025-11-23 — סיום תחנון and Opening the ארון קודש.html

---

## 2025-11-30 — קריאת התורה — Sacred Protocols and the Legacy of יקעס

- **fn1 (Zohar II Vayakhel 206a; first printing)** — **UNCERTAIN**: not checkable on Sefaria; lecturer's "Constantinople 1557" vs standard Mantua/Cremona 1558–60 noted; entry via Shaarei Tzion (Prague 1662) conflicts with "standard by mid-1600s".
- **fn2 (Divrei Koheles; Geiger)** — **UNCERTAIN**: not on Sefaria; first-draft dates (1792–1878; 1862) unverified and conflict with lecturer's period; withdrawn from the Sefer Edition.
- **fn3 (Meshech Chochmah, Bechukosai)** — **UNCERTAIN**: retrieval failed.
- **fn4 (Sanhedrin 99a)** — **VERIFIED**: "והמגלה פנים בתורה שלא כהלכה" among those with no share in the World to Come. Added as new note to final MM.
- **fn5 (Chasam Sofer)** — **UNCERTAIN**: responsum not located; three teachers (Hafla'ah, Rav Nosson Adler, Rav Zalman Chasid) corrected to the recording; "from his tzavaah" claim withdrawn.
- **fn6 (Maharsha)** — **UNCERTAIN**: quotation not located; Lublin grave likely the Maharshal's (flagged).
- **fn7 (Noda BiYehuda)** — **UNCERTAIN**: Sefaria search unavailable; simanim unverified.
- **fn8 (Darkei Moshe)** — **UNCERTAIN**: principle not found in Darkei Moshe OC 25; MB cross-reference removed.
- **fn9 (Yerushalmi Shabbos 6:9; Daniel 3:25)** — **VERIFIED**: Nebuchadnezzar "similar to a son of gods"; angel strikes him on the mouth, "correct your words". **CORRECTED**: Pesachim 118a does not contain the phrase (cross-reference removed); Sanhedrin 92b noted as different context; Onkelos to Bereishis 6:2 is בני רברביא, and renders האלהים as דיינייא at Shemos 22:8 (lecturer's targum remark does not match; reported, not changed).
- **fn10 (Tehillim 116:16)** — **VERIFIED**: "אני עבדך בן אמתך". **CORRECTED**: אנא עבדא דקודשא בריך הוא is a parallel, not itself a verse.
- **fn11 (Yaavetz, Mitpachas Sefarim)** — **UNCERTAIN**: not located; "Chasam Sofer maskim" flagged as chronologically surprising.
- **fn12 (MB OC 134; Chofetz Chaim; R. Hillel Zaks)** — **UNCERTAIN**: no printed source; Mendel (son-in-law, YU) and Hillel (grandson, Chevron) separated per recording.
- **fn13 (Tehillim 34:4; Avudraham, Machzor Vitry)** — **VERIFIED**: six words. Avudraham/Machzor Vitry **UNCERTAIN**.
- **fn14 (Shmuel II 6; Berachos 63b; Sotah 35b; Sanhedrin 21a)** — **VERIFIED**; **CORRECTED**: Berachos 63b is a mother-in-law and her eight daughters-in-law, six at a time (lecturer said "daughters"); "64a" dropped.
- **fn15 (Soferim 14; SA OC 134:2; gloss OC 149:1; Eitz Chaim)** — **VERIFIED** (Soferim, SA, gloss); Eitz Chaim **UNCERTAIN**.
- **fn16 (Magen Avraham OC 134)** — **CORRECTED/HEDGED**: SA 134:2 and MB 134:8 confirm lifting after the reading but give no reason; reason not found in Magen Avraham; lecturer unsure of attribution.
- **fn17 (Or Zarua)** — **UNCERTAIN**: honor of handing the mantle not located.
- **fn18 (Chida; Bereishis 30:22)** — **CORRECTED**: invented title "מחזה כהונה תמרי תקניין" removed; "Yitzchak" replaced by "yizkor" (as heard); Bereishis 30:22 **VERIFIED** as editorial inference only.
- **fn19 (R. Chaim Palagi)** — **UNCERTAIN**: not located.
- **fn20 (Maharshag)** — **CORRECTED**: "שם אריה" identification removed; responsum **UNCERTAIN**.
- **fn21 (Devarim 32:3; Hakol havu godel)** — **VERIFIED**: "For the name of the Eternal I proclaim; give glory to our God!" **CORRECTED**: the call is הכל הבו גודל, not ברכו; verse is 32:3, not 32:1. Rishonim **UNCERTAIN**.
- **fn22 (Or Zarua in Mordechai)** — **UNCERTAIN**: not located; list of divided honors narrowed to the recording's three steps.
- **fn23 (Makkos 3:16; Yeshayahu 42:21)** — **VERIFIED**.
- **Total:** ~9 corrections (Pesachim 118a; Bereishis/Onkelos remark; Tehillim parallel; Obed-Edom; Hakol havu/Devarim 32:3; yizkor; Magen Avraham hedge; Chida title; Maharshag/שם אריה), ~12 verified, ~14 UNCERTAIN/not checkable. Sofer-over-Plaud/AI-summary choices: Satmar Rav not Chazon Ish; ותיקין, גולל, כולל; Zaks relatives; no Yochanan ben Zakkai prayer (אב הרחמים / ויחון). Modified: final MM/2025-11-30 — קריאת התורה — Sacred Protocols and the Legacy of יקעס.html

## 2025-12-07 — קריאת התורה, קדושה דסידרא, and למנצח מזמור לדוד

- **fn1 (Mishnah Megillah; Megillah 21a–b)** — **CORRECTED**: Mishnah cite was פ"ד מ"ב; the passage (three readers Mon/Thu/Shabbat Mincha; first blesses before, last after) is Mishnah Megillah 4:1. **VERIFIED**: Gemara 21b gives the reason. The Rav's "end of Maseches Megillah" is loose (it is ch. 4, 21a–b).
- **fn2 (SA OC 285; Berachos 8a)** — **UNCERTAIN**: text not retrieved; function as preparation for an aliyah is the poskim's, as reported.
- **fn3 (Megillah 21b)** — **VERIFIED**: decree on account of those who enter mid-reading and those who leave early, "lest they conclude that one blessing suffices" (note refined; the Rav's wording, a missed blessing, kept as his).
- **fn4 (Bava Kamma 82a; Rambam Tefillah 12:1)** — **CORRECTED**: Gemara ascribes the weekly schedule to "the prophets among them" and Ezra the three-reader/ten-verse structure; "Moshe at Mei Marah" not found there. **VERIFIED**: Rambam Tefillah 12:1 credits Moshe with the original reading (Shabbat, Mon, Thu), Ezra with Shabbat Mincha and three readers/ten verses. Exodus 15:22 derivation verified.
- **fn5 (Rav Menashe Klein, Mishneh Halachos)** — **UNCERTAIN**: dates (1923–2011), "talmid of Satmar", content of the kuntres not verifiable.
- **fn6 (Berachos 54b)** — **VERIFIED**: four who must thank; Hebrew is "הולכי מדברות" (HTML had "מדבריות", **CORRECTED**). Abaye: ten from בקהל עם; Mar Zutra: two of the ten rabbanan from ובמושב זקנים (Ps 107:32 begins וירוממוהו); Rav Ashi's objection left difficult.
- **fn7 (Tur OC 219; SA OC 219)** — **VERIFIED**: Tur's siman is "וכל החיים יודוך סלה" (read as חיים); ten לכתחילה; Tosafos cite Mar Zutra, unresolved. SA 219: custom to bless after the Torah reading since ten are present.
- **fn8 (Shalmei Nedarim)** — **UNCERTAIN**: not located on Sefaria; author's surname unresolved (Plaud/Sofer text "Kaplan"; summary and HTML "שפלן"). Not changed.
- **fn9 (Shabbat 137b)** — **VERIFIED**: "just as he entered the covenant, so may he enter into Torah, marriage, and good deeds", said by those standing there.
- **fn10 (Rosh on Berachos ch. 9)** — **UNCERTAIN**: Rosh Berachos 9:3 discusses ten (and two sages) but contains no comparison of the reading to a korban; not located. Note added to the HTML.
- **fn11 (Machzor Vitry)** — **UNCERTAIN**: Sefaria fetch failed; "Shabbat Mincha" claim not verified.
- **fn12 (Berachos 4b)** — **VERIFIED**: R. Elazar in the name of R. Avina; the Gemara rejects each reason alone (Ps 119 is also alphabetical; Hallel HaGadol also mentions sustenance) and concludes the two together.
- **fn13 (SA OC 51:7; MB 51:16)** — **VERIFIED**: SA 51:7 requires kavanah in פותח את ידך and going back if one did not. **UNCERTAIN**: MB 51:16 wording not retrieved. Body now credits the poskim/Shulchan Aruch rather than "achronim".
- **fn14 (Aruch HaShulchan)** — **VERIFIED** in outline: AH OC 132 explains the closing Ashrei as a request for bodily sustenance after the soul was fed; two Ashrei at Shacharis, one at Mincha; none at Maariv (no Kedushah). **UNCERTAIN**: years as rav (body 45–50 vs fn "over 35"), "nephew was the Netziv" (likely brother-in-law/uncle of his son), dates.
- **fn15 (Yesod VeShoresh HaAvodah)** — **UNCERTAIN**: not located.
- **fn16 (Rav Natronai, ed. Brody)** — **UNCERTAIN**: responsum to Lucena and "earliest mention of Lamnatzeach" not on Sefaria; publisher not confirmed; the legend of kefitzas haderech is usually told of Mainz, the Rav said Spain; Rav Hai's reply not located; "a hundred years later" is the Rav's (Hai was ~150 years later).
- **fn17 (Megillah 29a)** — **VERIFIED**: Ezek 11:16; R. Yitzchak: synagogues and study halls in Babylonia; R. Elazar: the house of our master (Rav) in Babylonia. The Sura/Rav's-shul identification is the Rav's.
- **fn18–19 (Mishnah Berachos 5:1; Berachos 32b; Yerushalmi 5:1; Rambam Tefillah 4:16)** — **VERIFIED**: Mishnah an hour before; Berachos 32b / Yerushalmi / Rambam an hour before and after. Learning in tallis and tefillin and saying Ashrei/Lamnatzeach/Uva LeTzion on rising are not in these sources (the Rav's account of Rav's beis medrash). Rambam mentions no learning.
- **fn20 (Berachos 9b–10a)** — **CORRECTED** (body): HTML had "our nineteenth perek is, in the older count, the twentieth" and "perek כ'"; correct is our twentieth = the nineteenth in the older count. **VERIFIED**: 9b — David said the verse only after eighteen chapters; the objection that there are nineteen is answered by counting chapters 1 and 2 as one; 10a — "happy is … happy is" opens and closes the unit. (Attribution of the 18-chapter count to "the Anshei Knesses HaGedolah" removed.)
- **fn21 (Tehillim 20:2)** — **VERIFIED**.
- **fn22 (Yerushalmi on יענך ה' ביום צרה)** — **UNCERTAIN**: not located; Yerushalmi Berachos 4:4 and 5:1 do not cite Ps 20:2 here. "Verify exact citation" working note replaced by a plain statement.
- **Callout (Gilyon HaShas, Berachos 4b)** — **CORRECTED**: attributed in HTML to the Ketzos HaChoshen (summary's error); the Rav said Rabbi Akiva Eger. **VERIFIED**: Gilyon HaShas on 4b: "שם בכל יום ג"פ. בהרא"ש ליתא ג"פ וכן בטור וברוקח סימן ש"ך איתא כל האומר תהלה לדוד בכל יום מובטח לו" (HTML now adds that Tur and Rokeach also lack "three times").
- **Not in HTML, checked for the Sefer Edition:** Menachos 99b — R. Yochanan in the name of R. Shimon bar Yochai: whoever recites Shema morning and evening has fulfilled "lo yamush"; forbidden to say so before amei haaretz (Rava disagrees) — VERIFIED. Bereishis 35:20 (Yaakov's matzevah over Rachel) — VERIFIED.
- **Other (non-Sefaria) corrections made in the HTML:** Hebrew date ז' → י״ז כסלו תשפ״ו (7 Dec 2025 = 17 Kislev 5786, computed; Chanukah 2025 begins eve of 14 Dec); אלי סנא "no, no" → אליסנה (= אלי הושענא / קהלי הושענא, as the Rav said); "זאל זיין מקובל" → מ'האט געפועלט אלעס גוט; "Last Shabbos" → "Yesterday, at סעודה שלישית"; "You correctly added" → "A congregant rightly raised"; Ps 107:32 quotation fixed; ברוך שאמר named; ר״י גאת added; Ketzos → R' Akiva Eger.
- **Total:** ~9 corrections to HTML (fn1 Mishnah locus; fn4 Moshe/Mei Marah attribution; fn6 spelling; fn7 mnemonic; fn13 attribution; chapter count; Gilyon author; Hebrew date; Elisana), ~14 verified, ~10 UNCERTAIN/not checkable. Sofer-over-Plaud: no Sofer .docx exists for this date; the clearer bilingual Plaud file (AUDIO-2025-12-07-11-11-51.txt) was authoritative over the garbled "Speaker 1" transcript and the summary. Modified: final MM/2025-12-07 — קריאת התורה, קדושה דסידרא, and למנצח מזמור לדוד.html

## 2026-11-01 — שיר של יום, אתה הראת, and the Origins of the Haftarah

- **fn1 (Mishnah Tamid 7:4)** — **VERIFIED**: daily psalms; Shabbos Ps 92.
- **fn2 (Magen Avraham OC 132; Aruch HaShulchan OC 132)** — **UNCERTAIN**: MA 132 (seif katan ~4) as retrieved says our custom is shir shel yom after Shacharis *and* after Musaf, more nuanced than the Rav's summary; AH 132 refers to siman 133, Musaf-song question not found. Rav's attribution kept as his.
- **fn3 (Magen Avraham OC 132; Masechet Soferim)** — **VERIFIED**: "שא"א שירה אחר תמיד של בין הערבים". Soferim chapter on Musaf songs **UNCERTAIN** (fetch failed).
- **fn4 (Nitra; Young Israel of Woodmere, Rabbi Billet)** — **UNCERTAIN**: oral communal history.
- **fn5 (Or Zarua, purchase of hotzaas sefer Torah)** — **UNCERTAIN**: not located.
- **fn6 (Chida, ninth month)** — **UNCERTAIN**: not located; no sefer title supplied.
- **fn7 (Masechet Soferim; Zohar for Brich Shmei)** — **VERIFIED** (partly): Soferim 14:8 has a long series of verses (Ashrei yoshvei veisecha; Ein kamocha), no Atah Hareita.
- **fn8 (Or Zarua, Akiva/Akiva; Tehillim 97:11)** — **VERIFIED**: verse; last letters spell ר-ע-ק-י-ב-ה (computed). Dream story in Or Zarua's introduction **UNCERTAIN**.
- **fn9 (gittin spellings; R. Moshe Langer)** — **UNCERTAIN**: not checkable.
- **fn10 (Or Zarua, Rhineland)** — **UNCERTAIN**.
- **fn11 (Shibbolei HaLeket; four families exiled to Rome)** — **UNCERTAIN**: author's name hesitant in recording; legend not located.
- **fn12 (Tur OC 281; Devarim 4:35)** — **VERIFIED**: Tur Hebrew "ומנהג בספרד לומר אתה הראת קודם ס"ת לפי שנאמר על קבלת התורה והיא ניתנה בשבת"; Devarim 4:35 verified. (Plaud summary's "Tur Siman 281" confirmed; Tur 282 does not have it.)
- **fn13 (Bamidbar 10:35)** — **VERIFIED**.
- **fn14 (Vayikra Rabbah/Kohelet Rabbah; vows)** — **CORRECTED**: "Gemara in Nedarim" — not found in Nedarim 22a; the statement is Shabbos 32b (wife dies — R. Natan; children die — Rabbi Yehuda HaNasi / R. Elazar br. R. Shimon). Midrashim **UNCERTAIN**.
- **fn15 (Beis Yosef, Avkas Rochel)** — **UNCERTAIN**: not retrieved.
- **fn16 (Rashi, Sefer HaPardes)** — **UNCERTAIN**: not located.
- **fn17 (Menachos 99b)** — **CORRECTED**: Rav said daf צ; passage is 99b. **VERIFIED**: R. Yochanan in the name of R. Shimon bar Yochai; forbidden before amei haaretz.
- **fn18 (Rema, Sos Asis for chasan; Isaiah 61:10)** — **UNCERTAIN**: Rema glosses on SA OC 282/284 do not mention it; Isaiah 61:10 verified as the verse.
- **fn19 (haftaros for Rambam and Rav Sherira)** — **UNCERTAIN**; flag: Rambam yahrzeit is 20 Tevet (Rav said "Shevat", forgot), died in Egypt (Rav said Eretz Yisrael).
- **fn20 (Avudraham; Levush; SA OC 284)** — **VERIFIED** (Rema OC 284: "ודוקא בשבת בעינן כ"א פסוקים ג' ג' פסוקים לכל א' מן הקרואים"); Avudraham and Levush **UNCERTAIN**. Plaud's "Rav Drum" = אבודרהם.
- **fn21 (Sefer HaTishbi; Elijah Levita; Münster)** — **UNCERTAIN**: not fetched; cardinal's name forgotten by Rav, none supplied.
- **fn22 (Igros Moshe; Sanhedrin 59a)** — **VERIFIED**: Sanhedrin 59a. Igros Moshe **UNCERTAIN**.
- **fn23 (Benjamin of Tudela)** — **UNCERTAIN**.
- **fn24 (Megillah 23a; Levush on Barchu)** — **VERIFIED**: 3 guards + 5 + 7 officers (Esther 1:14); ≥3 verses/21 total. Levush **UNCERTAIN**.
- **fn25 (Magen Avraham, Machar Chodesh)** — **UNCERTAIN**.
- **Total:** 2 corrections (Nedarim→Shabbos 32b; Menachos 90→99b), ~9 verified (fully/partly), ~14 UNCERTAIN/not checkable. Sofer-over-Plaud: אבודרהם not "Rav Drum"; Shibbolei author hesitation; Langer not yet consulted. Flags: "חג כשר ושמח" at end of recording (odd, omitted); Hebrew date 21 Cheshvan 5787 is computed. Modified: final MM/2026-11-01 — שיר של יום, אתה הראת, and the Origins of the Haftarah — Or Zarua, Soferim, and the Greek Decree.html

## 2025-12-14 — The Light That Never Dims — Rabbi Ephrati on פרשת ויגש and חנוכה

- **fn1 (survivor's verse; originally Bereishis 48:16 "המלאך הגאל")** — **CORRECTED**: the recording has the survivor reciting Tehillim 116:8 in Hallel ("כי חלצת נפשי ממות את עיני מן דמעה את רגלי מדחי"). **VERIFIED** (Sefaria English: "You have delivered me from death, my eyes from tears, my feet from stumbling"). The angel verse and the summary's "Tehillim 137:16" are not in the recording.
- **fn2 (Bereishis 39:2, 39:3, 39:23)** — **VERIFIED**: 39:2 "a successful man"; 39:3 and 39:23 God lent success. **CORRECTED**: third quotation had spliced 39:21 and 39:23 (now "ואשר הוא עשה ה' מצליח"); note now says the phrase איש מצליח is only in 39:2.
- **fn3 (Rashi on Bereishis 39:3; Tanchuma Vayeshev 8; Bereishis Rabbah 86:5)** — **VERIFIED**: Rashi cites Tanchuma Vayeshev 8 (name of Heaven familiar in his mouth); Tanchuma has the whispering, Potiphar's suspicion, Yosef's prayer for favor. **CORRECTED**: BR cite label ("פ"ו ה'") fixed to 86:5; BR has only the whispering, not the wording about the Name. Body/notes: "ברוך השם" replaced by אם ירצה ה' / בעזרת ה' / "thank You, Hashem" (Plaud).
- **fn4 (hostage tunnel footage)** — **CORRECTED**: "preserved in IDF and family-released archives" unsupported; footage broadcast 11 Dec 2025 on Channel 12 Uvda after IDF obtained it (Times of Israel); six named; killed in Rafah tunnel 29 Aug 2024. Press-report facts, not Sefaria. Body: "ten months after October 7" for the lighting **CORRECTED** to eighty days into captivity (Plaud; press); ten months applies to the killing. Calendar check (Chanukah 2023 ≈ day 62) **UNCERTAIN**.
- **fn5 (Posner photograph, Kiel)** — **CORRECTED**: removed invented German wording, "5694", lifespan 1890–1962, "eighth night", "preserved at Yad Vashem" (it is loaned by the Posner family estate); body "1932/1933" → "1932". **UNCERTAIN**: year (Yad Vashem page: Chanukah 1931, inscription 1932; other reports 1932), which night, Friday, Nazi HQ across the street (not confirmed; building hung with Nazi flags).
- **Body (Hersh's remark)** — **CORRECTED** to Plaud wording "אתם יודעים אתם מכירים את התמונה הזאת עם הדגל הנאצי והמנורה הנגדית? שמע ישראל"; speaker identified as Hersh Goldberg-Polin per Times of Israel.
- **Body (survivor)** — **CORRECTED**: "on that ראש השנה" → "that רשע ימח שמו"; "beat" → "slapped"; age/year hedged (ten or eight; 1939/1943/1944); lead and opening reframed as a guest drasha at Young Israel of Woodmere (not "our usual sugya of תפילה"; no "transformed my understanding of Chanukah").
- **Total:** 13 corrections applied to the HTML, 5 verified (Tehillim 116:8; Bereishis 39:2–3, 39:23; Rashi/Tanchuma; Rafah/6 hostages), ~6 UNCERTAIN (Kiel year/night/HQ; eighty-day count; pirsumei nisa; Hebrew date 24 Kislev 5786 computed; names of hosts; closing "השם מלך"). Sofer-over-Plaud: no Sofer .docx exists; the bilingual Plaud file (AUDIO-2025-12-14-13-13-45.txt) was authoritative over the garbled "Speaker 1" transcript and the summary. Modified: final MM/2025-12-14 — The Light That Never Dims — Rabbi Ephrati on פרשת ויגש and חנוכה.html

## 2025-12-28 — קדושה דסידרא, ובא לציון, and שיר של יום

- **fn1 (Berachos 9b–10a; 28b)** — **CORRECTED**: HTML cited Berachos 28b and Megillah 17b for the 18 chapters; the chapters are Berachos 9b (David said the verse only after 18 chapters; ch. 1–2 counted as one — **VERIFIED**). 28b gives other reasons (Ps 29, Shema, vertebrae); Megillah 17b dropped.
- **fn2 (Pirkei DeRabbi Eliezer)** — **UNCERTAIN**: not located.
- **fn3 (Midrash Tehillim 20)** — **UNCERTAIN**: as retrieved, a parable of a mother crying with her daughter in labor (applied to God), not the Rav's "how did you get here" consolation. Note added.
- **fn4 (Niddah 31b; Vayikra 12)** — **VERIFIED**: R. Shimon bar Yochai, oath in labor not to be with her husband.
- **fn5 (Berachos 3b)** — **VERIFIED**: lyre, "your nation requires sustenance," "go and sustain one another," "go and spread out against the troop"; Philistines not named; David reciting Ps 20 for parnassah is the Rav's reading (note added).
- **fn6 (Eichah 1:15)** — **CORRECTED** (inflated note): tefillin/study prohibitions not in the recording; removed. Verse **VERIFIED**.
- **fn7 (Ramban Shemos 13:16; Chovos HaLevavos)** — **CORRECTED**: 13:16 treats hidden miracles, not effort/trust; locus now "not given in the shiur." Rav's Ramban claim **UNCERTAIN**.
- **fn8 (Gen 47:23; "Sefer HaMekudashim")** — **CORRECTED**: Rav said "the holy books" (ספרים הקדושים), not a title; הא = ראשי תיבות הכנסת אורחים (garbled "(the ק of)" removed). Verse and speaker (Yosef) **VERIFIED**.
- **fn9 (Sotah 49a)** — **VERIFIED**: no day without a greater curse; kedushah desidra and yehei shmei rabba of aggadah.
- **fn10 (Devarim 28:67)** — **CORRECTED**: verse order was reversed (בבקר תאמר מי יתן ערב ובערב תאמר מי יתן בקר).
- **fn11 (Rashi on Sotah 49a)** — **UNCERTAIN**: Rashi text not retrieved.
- **fn12 (Rav Natronai to Lucena)** — **UNCERTAIN**: not located.
- **fn13 (Rambam Tefillah)** — **CORRECTED**: locus was "9:17" (nonexistent); halakhos 5–6 of ch. 9 treat Uva LeTzion, verses of kedushah and Targum; body hedged ("it seems," per the Rav); "Verify" working note removed.
- **fn14 (Tur / SA OC 132)** — **VERIFIED**: Tur cites Rav Tzemach (individual should not), then individual may; SA 132:1 gloss allows. Mishnah Berurah "codifies" claim removed (not said).
- **fn15 (Arizal, Shaar HaKavanos)** — **UNCERTAIN**.
- **fn16 (Sefer HaPardes)** — **CORRECTED/UNCERTAIN**: removed "of Vitry," dates, "Babylonia," "scholarly debate" (not said); author per Rav: Rabbeinu Nosson or Simcha. Text not located on Sefaria.
- **fn17 (Chagigah 14b)** — **VERIFIED**.
- **fn18 (Rambam Melachim 11:14; Yeshu)** — **CORRECTED**: "הי"ד" does not exist; label now ch. 11 (uncensored editions). Passage **UNCERTAIN** (Sefaria 11:4 as retrieved lacks it).
- **fn19 (Gittin 57a; Yaavetz)** — **VERIFIED** (Yeshu / Onkelos, Gittin 57a); "Lechem Shamayim" attribution removed (no locus given). Yaavetz **UNCERTAIN**.
- **fn20 (Beis Yosef OC 496 → Beitzah 4b)** — **CORRECTED**: Rav said "Gemara in Beitzah daf dalet" (summary heard Beis Yosef). **VERIFIED**: Beitzah 4b, keep the custom of your fathers "because at times the monarchy will issue decrees."
- **fn21 (Avudraham in Beis Yosef OC 132)** — **UNCERTAIN**: fetch failed.
- **fn22 (Mishnah Tamid 7:4)** — **VERIFIED**: Ps 24, 48, 82, 94, 81, 93, 92.
- **fn23 (Arachin 11a)** — **CORRECTED**: quoted "אין אומרים שירה אלא ביום" and Divrei HaYamim derivation not found; Arachin 11a has R. Elazar (song by day, as the blood) and R. Yonatan (only over the wine). Rav's delayed-libation account is his.
- **fn24 (Ramban Shemos 20:8)** — **VERIFIED**: counting toward Shabbos; remember Shabbos every day. "Ramban's additions to the Rambam's count (Hasagos)" removed (not said); body now neutral.
- **fn25 (Ramban; Zohar)** — **CORRECTED**: Zohar was never cited (mishearing of "avodah zarah"); removed. Names-of-days content **VERIFIED** in Ramban.
- **Non-Sefaria corrections in the HTML:** Hebrew date כ״ח טבת → ח׳ טבת תשפ״ו (28 Dec 2025 computed = 8 Tevet 5786); Ezra's yahrtzeit is tomorrow (9 Tevet), not today; "יום הילולא" → יומא דפגרא; carriage story attributed to a congregant (Lubavitcher) and reworded; "Roman authorities" → "the authorities"; Kaddish/Barchu → קדוש קדוש קדוש / ברוך כבוד ה׳ ממקומו; "recited קדיש and קדושה" → קדושה; "At Maariv we add לכו נרננה" → at the end of Wednesday's song; "Not so גלייך" removed.
- **Omitted from HTML, restored in Sefer Edition only, as Open Question:** digression on the date of the Nishmas-composer disciple's yahrtzeit (SA OC 580 lists 8 and 9 Tevet — **VERIFIED**; the rest **UNCERTAIN**).
- **Total:** 13 corrections applied to the HTML (date, Ezra yahrtzeit, verse order, fn1, fn6, fn7, fn8, fn13, fn20/Beitzah, fn23, Zohar/fn25, Lechu Neranenah, decree wording), ~10 verified, ~14 UNCERTAIN/not checkable. Sofer-over-Plaud: no Sofer .docx exists; the bilingual Plaud file (AUDIO-2025-12-28-13-16-19.txt) was authoritative over the garbled "Speaker 1" transcript and the summary. Modified: final MM/2025-12-28 — קדושה דסידרא, ובא לציון, and שיר של יום.html

## 2026-01-01 — בית חוניו and the Possibility of Bringing קרבנות Today

- **fn1 (Mishnah Menachos 13:10)** — **VERIFIED**: vow of an olah must be offered in Jerusalem; offered at Chonyo's house not fulfilled unless the vow named it; kohanim who served at Chonyo's house may not serve in Jerusalem. Gemara 109b–110a not separately retrieved.
- **fn2 (Rambam Maaseh HaKorbanos 18; Devarim 12:13–14)** — **VERIFIED** (Devarim 12:13–14); Rambam ch. 18 **UNCERTAIN** (fetch failed).
- **fn3 (Yeshayah 19:19)** — **VERIFIED**: "an altar to the Lord inside the land of Egypt."
- **fn4 (Yoma 69b; Sanhedrin 64a)** — **VERIFIED** (Yoma 69b: prayer, yetzer hara of idolatry handed over, fiery lion cub from the Holy of Holies; retrieved text says "they/the Sages"). Sanhedrin 64a **UNCERTAIN**.
- **fn5 (Rambam, Peirush HaMishnayos Menachos 13:10)** — **VERIFIED**: Chonyo dressed elder brother Shimi in women's-type garment, false accusation, fled to Alexandria, Kavtzar (Copts), not idolatry but violation of the chosen place, stood 200 years.
- **fn6 (Tosafos Menachos 109b)** — **UNCERTAIN**: not retrieved.
- **fn7 (Toras Chaim)** — **CORRECTED**: HTML had "ר' חיים בן שמואל שור, 1572–1632, Lublin/Belz" (and body "רב חיים שור"); recording: ר' אברהם חיים שור; Jewish Encyclopedia: died Belz 1632, rabbi Satanow/Belz, Toras Chaim (Lublin 1624). Birth year unconfirmed, dropped; "verify siman" working note replaced. Passage itself **UNCERTAIN**.
- **fn8 (Yoma 38a; Yerushalmi Yoma 3:9)** — **VERIFIED** (Yoma 38a: Alexandrian craftsmen failed at the bread and at the incense). Yerushalmi **UNCERTAIN**; the note's claim that the Mishnah "records this as a shevach" not checked.
- **fn9 (Divrei Shaul)** — **UNCERTAIN**: not retrieved; author dates unchecked.
- **fn10 (Targum Sheni, Esther 1)** — **UNCERTAIN**: retrieved text (Esther 1:2, 1:2–3) has Shlomo's letter/bird/Queen of Sheba, no artisans from Alexandria.
- **fn11 (Drishas Tzion; Kalischer)** — **CORRECTED** (body): "talmid of the Vizhnitzer rebbe" → talmid of R' Akiva Eiger (recording; Wikipedia adds R' Yaakov of Lissa); place "Lyssa" → Lyck, 1862 (Rav said 1861). Note's "and the Chasam Sofer" removed; Rothschild/Montefiore correspondence unverified.
- **fn12 (Chasam Sofer YD 236, OC 203)** — **UNCERTAIN**: not retrieved.
- **fn13 (Rambam Hilchos Beis HaBechirah 6:14–16; Ra'avad)** — **VERIFIED**: 6:14 sanctified for its time and for the future; 6:15 offer without a house, kodshei kodashim in ruined courtyard; 6:16 Lev 26:31, sanctity remains. **CORRECTED** (body, two places): "at the beginning of Hilchos Beis HaBechirah" → "in … (פרק ו')" for the Rambam's permission to offer; (the place of the altar at 2:1 is correct).
- **fn14 (Vayikra 26:31; Megillah 28a)** — **VERIFIED**: Megillah 28a derives from "sanctuaries" after "desolate" that sanctity remains (said of synagogues).
- **fn15 (Mishpat Kohen simanim 91–94)** — **UNCERTAIN**: not retrieved.
- **fn16 (letter to Kalischer)** — **CORRECTED** (heading, body, note): attributed in HTML to R' Yitzchak Elchanan Spektor (summary error; b. 1817, younger than Kalischer b. 1795); recording: R' Akiva Eiger. Also "Gutmacher of Grodno" → Greiditz, and a student of Akiva Eiger (not of Spektor). Letter itself **UNCERTAIN**.
- **fn17 (Kaftor VaFerach; Ishtori Haparchi)** — **CORRECTED**: body "end of the 1200s" → early 1300s (Ishtori 1280–1355, Kaftor written 1322); "student of the Rosh" hedged (not firmly established). R' Boruch testimony **UNCERTAIN**.
- **fn18 (Disputation of Paris; Rabbeinu Yechiel)** — **VERIFIED** (partly): Disputation 1240; Yechiel d. c. 1268 Acre (disputed); Smak = Isaac of Corbeil his son-in-law. Burning date "June 17, 1242" **UNCERTAIN** (sources vary; Rav said two years later); Mordechai as son-in-law, student of R' Yehudah HeChasid, Rindfleisch — Rav's reports, **UNCERTAIN**.
- **fn19 (Chesronos HaShas)** — **UNCERTAIN**: not checked.
- **fn20 (Pesachim 77a–79a; Rambam on dechuyah)** — **VERIFIED** (partly): hutrah (R' Yehudah) vs dechuyah (R' Shimon). Rambam's ruling and "Rosh and others hutrah" **UNCERTAIN**. **CORRECTED** (body): "רבי אשתורי writes הותרה" → R' Kalischer (recording).
- **fn21 (Radzyner techeiles)** — **UNCERTAIN**: background not from the shiur. **CORRECTED** (body): "show me techeiles" attributed to R' Avraham David Auerbach → R' Akiva Eiger; "הרב שירא שולר rejects his rebbe" → R' Kalischer.
- **fn22 (Avodah Tamah)** — **UNCERTAIN**: author given only as "Rav Chaim Nosson"; "Dembitzer" unverified; working note remains.
- **fn23 (Yam shel Shlomo)**, **fn24 (Yaavetz)** — **UNCERTAIN**: not retrieved; Lechem Shamayim citation not accepted.
- **fn25 (Rambam Hilchos Melachim 11:1)** — **VERIFIED**: Messiah rebuilds Temple, gathers dispersed, sacrifices restored.
- **Not in numbered notes:** Rambam Beis HaBechirah 2:1 — **VERIFIED** (precise, unchangeable place of the altar).
- **Other (non-Sefaria) corrections made in the HTML:** body "רב חיים זנוויל" and "רבי שמעון סופר writes to his son-in-law (the כבוד)" → R' Chaim Sonnenfeld wrote to R' Shimon Sofer, grandson of the Chasam Sofer; the Chasam Sofer wrote to his father-in-law R' Akiva Eiger; "רבי טנדלר also held…" → "Others of this type also hold…" (not in recording).
- **Total:** 14 body corrections plus footnote rewrites (fn7, fn11, fn16, fn17) in the final-MM HTML — about 10 substantive corrections (Kalischer's teacher; Torat Chaim author; Elchanan→Akiva Eiger; Gutmacher/Greiditz; Auerbach→Akiva Eiger; Shira Shuler→Kalischer; Ishtori hutrah→Kalischer; Sonnenfeld/Shimon Sofer/Chasam Sofer; Ishtori century; Tendler), ~10 verified, ~14 UNCERTAIN/not checkable. Sofer-over-Plaud: no Sofer .docx exists for this date; the bilingual Plaud file (AUDIO-2026-01-01-11-23-54.txt) was authoritative over the garbled transcript and the summary. Hebrew date 12 Tevet 5786 is computed. Modified: final MM/2026-01-01 — בית חוניו and the Possibility of Bringing קרבנות Today.html (original backed up at ~/tmpbuild/backup/2026-01-01-final-MM-original.html)

---

## 2026-02-08 — The Three פרשיות, הודו, and שיר השירים

- **fn1 (Shabbos 105b)** — **VERIFIED** (partly): Rabbi Chiyya bar Abba in the name of Rabbi Yochanan: "if one of the brothers dies"; the continuation about a chaburah was cut off in the retrieval. Moed Katan cross-reference **UNCERTAIN** (not checked). Editor's gloss on aravus/cheshbon hanefesh removed.
- **fn2 (Sefer HaYirah, Rabbeinu Yonah; Devarim 10:12–13)** — **VERIFIED** (Devarim 10:12–13: "what does the Lord your God demand of you? Only this: to revere…"). Sefer HaYirah passage **UNCERTAIN**. **CORRECTED** (body and note): "a minhag in Jerusalem that became a takanah" → Rabbeinu Yonah calls the daily recital a segulah for yiras shamayim (summary/Sofer garble of "yiras shamayim" as "Yerushalayim").
- **fn3 (Siddur HaYaavetz)** — **UNCERTAIN**: story as the lecturer reports; passage not located; editorial gloss on its influence removed.
- **fn4 (Devarim 30:1–10)** — **VERIFIED** (30:1–2). Ramban/Rambam command-vs-promise comparison **UNCERTAIN**, marked as editor's background. **CORRECTED**: "daily recital was instituted by R' Moshe ben Machir and others" removed (not said).
- **fn5 (Seder HaYom)** — **CORRECTED** (body and note): R' Moshe ben Machir teaches that one saying Parshas HaTeshuvah should have in mind that all the resha'im do teshuvah (not "strengthens resolve for teshuvah through the year"); internal note "file 50, fn 1; file 51" removed. Passage **UNCERTAIN**.
- **fn6 (Bava Kamma 92a)** — **VERIFIED**: Rava asks Rabba bar Mari for the source; Job 42:10. **CORRECTED**: Bereishis Rabbah 52:5 reference removed (passage retrieved there does not mention it); bracketed self-correction rewritten.
- **fn7 (Berachos 33b; Maharsha)** — **VERIFIED**: Rabbi Chanina, "everything is in the hands of Heaven except fear of Heaven," linked in the Gemara to Devarim 10:12. **CORRECTED** (note): Maharsha reasoning restated as the lecturer gave it ("I want fear and awe of You"; He has no choice), replacing the editor's "closeness" gloss. Maharsha passage **UNCERTAIN**.
- **fn8 (Shemos 16; Rimanover; Satmar Rebbe)** — **UNCERTAIN**: Tuesday-of-Beshalach segulah and Satmar remark as the lecturer reports; Rimanover dates (1745–1815) not retrieved.
- **fn9 (Shulchan Aruch OC 1:5)** — **VERIFIED** (partly): Sefaria Hebrew "טוב לומר פ' העקדה ופ' המן ועשרת הדברות…"; the text does not itself give the parnassah segulah. **CORRECTED** (body and note): daily-recital segulah and the lost Yerushalmi now attributed to the lecturer's report of the Beis Yosef/Tur (**UNCERTAIN**, not retrieved).
- **fn10 (Tashbetz Katan)** — **CORRECTED** (body and note): acronym is תשובות שמשון בר צדוק (not "תלמיד שמשון בר צדוק"); the Maharam's students include the הגהות מיימוניות (not the אגודה). "ואני ערב" passage **UNCERTAIN**.
- **fn11 (Shemos 16:18)** — **VERIFIED**: "anyone who had gathered much had no excess, and anyone who had gathered little had no deficiency."
- **fn12 (Chovos HaLevavos, Shaar HaBitachon)** — **UNCERTAIN**: not retrieved.
- **fn13 (Tehillim 107; Berachos 54b)** — **VERIFIED**: four who must give thanks (seafarers, desert travelers, one recovered from illness, one released from prison), Rav Yehuda in the name of Rav; Hebrew opening "ארבעה צריכין להודות: יורדי הים, הולכי מדברות". **CORRECTED** (note): "recited universally" → "almost every" nusach Sefard shul, as the lecturer said.
- **fn14 (Maor Einayim)** — **UNCERTAIN**: passage not retrieved. **CORRECTED** (note): claim that it records the journey, storm and rescue removed (lecturer: it records that the Besht instituted Hodu; the story is legend).
- **fn15 (Shabbos 14a)** — **CORRECTED** (body and note): Sefaria Hebrew, Rav Mesharshiya: "…היו מצניעין אוכלין דתרומה אצל ספר תורה… כיון דקחזו דקאתו לידי פסידא גזרו ביה רבנן טומאה" — loss (פסידא), no mention of mice (the rats are the lecturer's/traditional telling, marked); the tumah of the hands has a separate reason, "מפני שהידים עסקניות הן". Earlier Hebrew "quotation" and "one of the eighteen decrees" removed (not matching).
- **fn16 (Mishnah Yadayim 3:5)** — **VERIFIED**: R' Akiva, "Far be it! … for all the writings are holy but the Song of Songs is the holy of holies"; Hebrew opening "אמר רבי עקיבא, חס ושלום" and close "ושיר השירים קדש קדשים" retrieved. **CORRECTED** (body): "כל כתבי הקודש" → "כל הכתובים" (Mishnah wording).
- **fn17 (Alshich on Shir HaShirim)** — **UNCERTAIN**: not retrieved. **CORRECTED** (body, non-Sefaria): "the אבן עזרא in his הקדמה explains" → the אלשיך הקדוש (recording).
- **fn18 (Shaar HaKavanos; the Ari's custom)** — **UNCERTAIN**: citation of Shaar HaKavanos is the earlier text's, hedged.
- **fn19 (Sheilas Yaavetz)** — **UNCERTAIN**: responsum not retrieved; siman "ח"א ק"ע", "(1735)" and "Jewish Historical Museum (Amsterdam)" not supported by the recording and hedged/removed.
- **fn20 (Shemos 20:4; Avodah Zarah 43b)** — **VERIFIED**: Exodus 20:4; AZ 43b: human face forbidden as made in God's image; protruding signet figure the concern, sunken permitted. Photography remark (attributed to R' Yehonasan Eybeschutz, d. 1764) flagged as presumably about portraits. **CORRECTED** (body, non-Sefaria): "שו״ת יעריות שלמה in שו״ת יונת אלם" → יערות דבש of ר' יהונתן אייבשיץ.
- **fn21 (Maaseh Rokeach; R' Eliezer Rokeach)** — **UNCERTAIN**: where the 117 calculation is printed, dates (lecturer: late 1600s – 1741) and Amsterdam years not checked; "buried in Tzfat" → place of burial unknown (lecturer); "(1735–1740)" → about six years.
- **fn22 (Zohar, Noach)** — **UNCERTAIN**: not retrieved; folio "62b" and Tikkunei Zohar cross-reference from the earlier text, unverified; hour-and-a-half figure hedged as the lecturer's "I believe."
- **fn23 (Sanhedrin 21b; Devarim 17:16–17; Melachim I 11)** — **VERIFIED** (partly): Devarim 17:16–17 (horses, wives, silver and gold); Sanhedrin 21b Hebrew "אני ארבה ולא אסור" (wives) and "אני ארבה ולא אשיב" (horses); silver and gold quoted but no such statement of Shlomo's. **CORRECTED** (note): "violation of all three" → two found in the Gemara; the third lav and 39 lashes per lav are the lecturer's/Rokeach's. Melachim I 11 not retrieved.
- **Other (non-Sefaria) corrections made in the HTML:** body "מנהג ירושלים/תקנה" → segulah for yiras shamayim (fn2); "עודל" and "אברהם השמש" → "אדל" and "ר' הירש משורת"; "חכמי ישראל struggled" → the אחרונים take strong issue; the Gra's klaf/bracha sentence restated per the recording; "מקרני ראמים עד ביצי כינים" placed in שומע תפילה as the lecturer says, not פסוקי דזמרה.
- **Total:** 34 text edits plus rewrites of fn1, fn15, fn16 in the final-MM HTML — about 14 substantive corrections (Jerusalem minhag; Seder HaYom; Tashbetz acronym; Hagahos Maimoniyos; Adel/Hirsh Mesharet; Alshich; Yaaros Devash; Acharonim; Shabbos 14a; Mishnah wording; Sanhedrin 21b; Bereishis Rabbah; Shulchan Aruch 1:5; Hodu "universally"), ~9 verified (fully or partly), ~11 UNCERTAIN/not checkable. Sofer-over-Plaud: no Sofer .docx exists for this date; the bilingual Plaud file (AUDIO-2026-02-08-10-47-59.txt) was authoritative over the garbled Sofer-style transcript and the summary. Hebrew date 21 Shevat 5786 is computed. Modified: final MM/2026-02-08 — The Three פרשיות, הודו, and שיר השירים.html (original backed up at ~/tmpbuild/backup/2026-02-08-final-MM-original.html)

---

## 2026-03-01 — Customs and Tefillot of ליל שבת — אנא בכח, כגוונא, and במה מדליקין

- **fn1 (שם בן מ״ב; היכלות רבתי, ספר הבהיר)** — **CORRECTED** (body + note): HTML said "seven verses, each opening with one of the seven words of the Name"; Ana Becoach has seven lines of six words (42 words), the initials are the Name (siddur text, not a Sefaria item). Added Rav's ברוך שם כבוד מלכותו / recited quietly. Removed unsupported "Arizal's institution" and "seven kolos = seven brachos" symmetry (not in recording). Background works cited in the note **UNCERTAIN**.
- **fn2 (ר' נחוניא בן הקנה)** — **UNCERTAIN**: attribution is the Rav's "perhaps"; not checked; Berachos 28b pointer not retrieved.
- **fn3 (Kiddushin 71a; Chagigah 11b)** — **VERIFIED** (Kiddushin 71a:13: 42-letter Name "may be transmitted only to one who is discreet, and humble…"). **CORRECTED** (body + note): HTML claimed the gemara there says the world was created through the Name ("בו נברא העולם") and cited "ע״א ע״א"; that is not in the passage. Creation link now attributed as the Rav gave it: Mishnah Chagigah 11b (**VERIFIED**: "nor may one expound the act of Creation … before two or more") + Tosafos + Aruch HaShulchan suggestion — Tosafos on Chagigah 11b (segments 1:1, 2:1) and Aruch HaShulchan OC 261/262/270 **not located**.
- **fn4 (Shulchan Aruch OC 262 + Rema)** — **CORRECTED**: Shulchan Aruch OC 262:1 (Sefaria) concerns setting the table, not standing; replaced with **VERIFIED** Aruch HaShulchan OC 262 ("ובחרוז האחרון עומדים וחוזרים פנינו כלפי הפתח", cites "בואו ונצא לקראת שבת המלכה") and **VERIFIED** Shabbat 119a:2 (R' Chanina / R' Yannai). Removed "three steps" and "Ari's nusach" (not in recording); stricter custom = Chabad (Syrians suggested from the room).
- **fn5 (SA OC 668; MB on 262)** — **CORRECTED**: SA OC 668:1 is Shemini Atzeret, not Shabbos-on-Yom-Tov; MB not verified. Replaced with **VERIFIED** Tur OC 270 (Hebrew): Ashkenazim do not say Bameh Madlikin when Yom Tov falls on Erev Shabbos "מפני שאין יכולין לומר עשרתם". Source for omitting Lecha Dodi **UNCERTAIN**. Body also corrected: the Rav was not persuaded by the "Yom Tov already holy" reason (pressed that Shabbos' kedushah is higher) — HTML had it reversed.
- **fn6 (Mishnah Shabbos 2)** — **VERIFIED** (Mishnah Shabbat 2:7: "three things a person must say in his home on Shabbat eve at nightfall"). **CORRECTED** (body + note): HTML said the closing mishnah concerns eruv tavshilin and the קביעות of the meal; recording: עישרתם / עירבתם / הדליקו את הנר. "5-7 minutes" retained as the Rav's.
- **fn7 (Tur OC 270 in the name of the Geonim)** — **CORRECTED**: Tur OC 270 (Sefaria Hebrew) gives only "לפי שיש בה דין הדלקה וג' דברים…", not the latecomers reason. Attribution changed to רב נחשון גאון (recording); Gaonic text **UNCERTAIN**. Custom placed after קדיש at end of davening (Rav Amram/Rav Nachshon).
- **fn8 (Abudraham; "brought in the Tur")** — **CORRECTED**: reminder reason attributed in the recording to מחזור ויטרי and other Rishonim; Abudraham proposed moving it before Maariv. **VERIFIED** Beis Yosef OC 270: "ויותר נכון לאומרו קודם כמנהג בני ספרד…"; after Maariv "אין בידו לתקן מעתה". Abudraham/Machzor Vitry texts **UNCERTAIN**. (Rav's "Yosef Kohen Abudraham" is a slip; author is David.)
- **fn9 (Beis Yosef OC 270 — Karaite reason)** — **CORRECTED**: Beis Yosef text retrieved has no Karaite reason; attribution removed (recording: "some Rishonim", unnamed). Rishonic source **UNCERTAIN**. **VERIFIED** Exodus 35:3 ("You shall kindle no fire throughout your settlements on the sabbath day"). Also **CORRECTED** the Anan narrative in the body (Rav's account: Bostanai family, jail, became Resh Galusa; historians say passed over for his brother — flagged).
- **fn10 (Anan ben David; "Sherira Gaon and Hai Gaon")** — **UNCERTAIN**: not retrieved; unsupported responsa pointer replaced with the Rav's details (Chaninai Gaon d. 770, Karaite shuls in Ashdod/Old City, grave on Har HaZeisim), unchecked.
- **fn11 (Zohar Terumah 135a)** — **UNCERTAIN**: Sefaria Zohar, Terumah retrieved in English (Soncino) opened at the Terumah verse; passage not located. **CORRECTED** (body + note): removed invented description ("unification of sefirot", "disconnect from weekday language", closing phrase ואיהו רזא דאחד); recording says כל שולטני רוגזין and elevation of Shabbos.
- **fn12 (Baal Shem Tov)** — **CORRECTED**: removed anachronistic "Arizal's siddur as edited by Besht's talmidim / siddur of the Baal HaTanya"; Rav's "no source before the Besht" given as his claim, **UNCERTAIN**.
- **fn13 (Piaseczner Rebbe)** — **CORRECTED**: Rav's source is חובת התלמידים, not בני מחשבה טובה; invented guidance ("after Kabbalas Shabbos but before Maariv… not whispered") replaced by the Rav's (joy/love, נחת רוח). Biography enriched (1943; son, daughter-in-law, sister-in-law d. 1939; Warsaw yeshiva). Passage **UNCERTAIN**.
- **fn14 (Chayei Adam)** — **UNCERTAIN**: Chayei Adam 31 (Sefaria) is on Torah reading and does not mention Bameh Madlikin; claim that he is the first source is the Rav's. **CORRECTED** (body): Section VI Sefardi placement (HTML "after Maariv") vs **VERIFIED** Shulchan Aruch OC 270:1 "The Sefaradim say it before Ma'ariv" ; Gra "regarded as illegitimate" restated as the Rav's theory.
- **Other (non-Sefaria) corrections in HTML:** "ברוך הוא" subsection replaced by the Rav's actual question on ולימא ברכו (the "baruch hu" issue came from an error in the Plaud summary); Yom Tov "shiur pressed" reversed; bowing rationale ("Shechinah behind him") replaced by the Rav's; lead's Arizal claim removed.
- **Total:** ~20 corrections in the final-MM HTML (42 text replacements); 9 VERIFIED (Kiddushin 71a:13, Chagigah 11b mishnah, Aruch HaShulchan OC 262, Shabbat 119a, Mishnah Shabbat 2:7, Tur OC 270, Beis Yosef OC 270, SA OC 270:1, Exodus 35:3); ~9 UNCERTAIN/not located. Transcript: bilingual Sofer-style .txt (no .docx) was authoritative over Plaud transcript/summary. Hebrew date 12 Adar 5786 is computed. Modified: final MM/2026-03-01 — Customs and Tefillot of ליל שבת — אנא בכח, כגוונא, and במה מדליקין.html (original backed up at ~/tmpbuild/backup/2026-03-01-final-MM-original.html)

---

## 2026-03-18 — Preparing and Leading the פסח Seder (Guest שיעור, Rabbi Yechiel Spero)

- **fn1 (Rosh Hashanah 2a; "Chida, Rosh Kol Pesach")** — **CORRECTED** (body and note): HTML/summary attributed "the whole year is in the seder" to the Chida's ראש כל פסח; the bilingual recording has an audience member supply "I believe that's from the Imrei Chaim" (אמרי חיים). Chida claim and "kabbalistic underpinning" removed; the Imrei Chaim work/passage **UNCERTAIN**. Rosh Hashanah 2a **VERIFIED** (1 Nisan New Year for kings and festivals) but not the speaker's source.
- **fn2 (Shemos 13:8)** — **VERIFIED**: "And you shall tell your son on that day" (the Mishnah's own citation); summary's locator 12:26 not used. Internal cross-reference "see file 58 fn 10" removed.
- **fn3 (Mishnah Pesachim 10:5; Rambam Chametz UMatzah 7:6)** — **VERIFIED**: Mishnah, each generation must view itself as having left Egypt (cites Ex 13:8); Rambam's text reads להראות ("present himself"), the Talmud (Pesachim 116b) and the Haggadah read לראות. **CORRECTED**: unsupported claim that the Chida and others read the Rambam as an obligation to act it out removed, replaced by the 116b/Haggadah variant.
- **fn4 (Shulchan Aruch OC 472, 475; gram/ml figures)** — OC 472:9 **VERIFIED** (four cups, a revi'is each; larger cup may be shared; dissent: drink most). OC 475, the matzah gram figures and ~75 ml/2.5 oz figures **UNCERTAIN** (not from the shiur; speaker gave only "about 3.3 ounces"); not edited in the HTML (inconsistent with body), dropped in the Sefer Edition.
- **fn5 (Pesachim 116a, "כדי שישאלו")** — **VERIFIED** (partly): dipping twice is to prompt the children to ask. The quoted phrase and the list of irregularities **UNCERTAIN**.
- **fn6 (Mishnah Pesachim 10:5; Rambam 7:6)** — **VERIFIED** (see fn3); duplicates fn3.
- **fn7 (Shemos 7:10–12; Shabbos 97a)** — Ex 7:12 **VERIFIED** (Aaron's rod swallowed their rods). **CORRECTED**: Shabbos 97a has R' Elazar, "a miracle within a miracle; it was Aaron's staff, not his serpent, that swallowed the others"; HTML's claim that the staff, restored, still contained the swallowed staffs not in the Gemara, replaced. (Body also corrected from recording: inscription is דצ"ך עד"ש באח"ב on Moshe's staff, not מטה אהרן.)
- **fn8 (Shemos Rabbah 22:1; Tanna DeVei Eliyahu)** — **UNCERTAIN**: babies-as-bricks passage not found in Shemos Rabbah ch. 1 on Sefaria; chapter 22 and TDE not checked. Not edited in the HTML; the speaker says only "the Midrash says"; Sefer Edition gives no locator.
- **fn9 (Shemos 15; "Shiras HaYam")** — **CORRECTED** (body, props list and note): the recording has the family sing הודו לה' כי טוב ("thank you Hashem"), not שירת הים; Psalms 136:1 **VERIFIED** ("Praise God, who is good, whose steadfast love is eternal"); kabbalistic remark removed. Exodus 15:1 verified as the Song at the Sea (background only).
- **fn10 (Shulchan Aruch OC 472:9; Mishnah Berurah)** — OC 472:9 **VERIFIED** (see fn4); the rov revi'is "most poskim" claim and the Mishnah Berurah **UNCERTAIN** (cup size is a revi'is; rov applies to drinking a larger cup).
- **fn11 (Shemos 20:2; Devarim 5:6)** — **VERIFIED**: both read "the house of bondage". "Many מפרשים" claim **UNCERTAIN**.
- **fn12 (שפת חיים, R' Chaim Friedlander)** — **UNCERTAIN**: bilingual recording has שפת אמת (Sfas Emes), the Sofer text "sifse chaim", summary שפת חיים; author identification is the HTML's, not the speaker's. Hedge added to fn12.
- **fn13 (Haggadah, "כל המרבה")** — Bnei Brak account **VERIFIED** (Sefaria Story of the Five Rabbis: sages reclined in Bnei Brak, told of the exodus all night until their students announced the time of morning Shema); the line itself not on that page. **CORRECTED**: "immediately following the four sons" removed (not confirmed) and "the מדרש goes on to recount" changed to "the הגדה."
- **fn14 (awesomepesach.com)** — **CORRECTED**: "Amazon-affiliate" and "updated annually" not in the recording; replaced with links to Amazon, no pressure.
- **Other (non-Sefaria) corrections made in the HTML (from the bilingual recording):** lead "best known for his books" removed; "my older son Amir" → "my son Amir, or my older children as they grow up"; Keep Focus card is "at עבדים היינו" not "at דיינו"; "bribing you this one time" → "once a year"; "שאלות לשמה" → the rewards are שלא לשמה; frog bought at שבועות time, not חנוכה; the anecdote of the mother who left at 10 PM is the speaker's own mother (first seder with her in ~15 years; leaving her boss after 30 years); staff inscription.
- **Omissions restored in the Sefer Edition only:** the Targum ("show your child"), the sheloshim anecdote (wife's brother, 18, Frisch), the ADD haggadah, Chad Gadya pictures, the snake stick, the TSA plastic knife, Rabbi Willig on the doorposts, the haggadah line on the afikoman.
- **Total:** 7 substantive body corrections plus note rewrites (fn1, fn3, fn7, fn9, fn13, fn14); ~9 verified (Ex 13:8; Mishnah 10:5; Rambam 7:6; Ex 7:12; Shabbos 97a content; Pesachim 116a in part; SA 472:9; Ex 20:2/Deut 5:6; Ps 136:1; Bnei Brak account; RH 2a); ~9 UNCERTAIN/not checkable. Sofer-over-Plaud: no Sofer .docx exists for this date; the bilingual Plaud file (AUDIO-2026-03-18-23-11-46.txt) was authoritative over the Sofer .txt and the summary. Hebrew date 29 Adar 5786 is computed. Modified: final MM/2026-03-18 — Preparing and Leading the פסח Seder — Rabbi Yechiel Spero (Guest שיעור at Rabbi Ephrati's Shul).html (original backed up at ~/tmpbuild/backup/2026-03-18-final-MM-original.html)

---

## 2026-11-15 — ברכות ההפטרה, יקום פורקן, and the מי שברך — False Prophets, the Exilarch, and the Tosafos Yom Tov

- **fn1 (yahrzeits: Maharsha, Rav Baruch Ber, Rav Aharon Kotler)** — **UNCERTAIN**: not a Sefaria matter. Sofer.ai and Plaud transcript both have מהרש״א; the Plaud summary's "Maharshal" is wrong and was not followed.
- **fn2 (Mishnah Megillah ch. 4)** — **VERIFIED** (partly): 4:3 (haftarah needs ten) and 4:5 (המפטיר בנביא). Blessing texts are not in the Mishnah.
- **fn3 (Soferim 13:9–14, 14:1; Tur OC 284; Avudraham)** — **VERIFIED**: Soferim 14:1 "כדי לקיים ברכת שבע כנגד ז׳ קוראים"; Tur 284 "ותקנו למפטיר ז׳ ברכות כנגד ז׳ שקראו בתורה". Five blessings = five books is **UNCERTAIN** (not in the Tur text retrieved; Avudraham not retrieved).
- **fn4 (Miami Beach shtiebel, Parshas HaMan)** — **UNCERTAIN**: oral history. Sofer has "Krasna", Plaud has "Kerestir"; Kerestir used and flagged.
- **fn5 (Rambam Tefillah 12:15; Kesef Mishneh)** — **VERIFIED**: "אשר בחר בנביאים טובים כלומר לאפוקי נביאי השקר"; one blessing before, four after.
- **fn6 (Iggeres Teiman)** — **VERIFIED**: the letter to Yemen about a man claiming to be the Messiah.
- **fn7 (Hamburger, משיחי השקר ומתנגדיהם; Rashba teshuvah)** — **UNCERTAIN**: not on Sefaria.
- **fn8 (Levush, אמת = Torah)** — **UNCERTAIN**: not retrieved.
- **fn9 (Taanis 9a)** — **VERIFIED**: R' Yochanan, "מי איכא מידי דכתיבי בכתובי דלא רמיזי באורייתא". Note: the Gemara speaks of Kesuvim, and the Rav applies it to Nevi'im.
- **fn10 (Sanhedrin 100b; Mishnah Sanhedrin 10:1)** — **VERIFIED**: Rav Yosef forbids Ben Sira but teaches its good parts; R' Akiva on ספרים החיצונים.
- **fn11 (Megillah 14a)** — **VERIFIED**: prophets double the number who left Egypt; only prophecy needed for generations was written.
- **fn12 (Shrine of the Book, Isaiah Scroll, Essenes)** — **UNCERTAIN**: the Rav's report; not checkable on Sefaria.
- **fn13 (Soferim 13:9, הבוחר בתורה ובמשה עבדו)** — **VERIFIED**.
- **fn14 (Tosafos Pesachim 104b; Soferim 13:10–11; Berachos 46)** — **VERIFIED**: Tos. 104b ד״ה חוץ מברכה הסמוכה לחברתה, "ויש הפסק במחזורים... ונראה דכולה ברכה אחת היא... לפי שהיו רגילים כל הציבור להפסיק שם ולומר שבח"; Soferim 13:10 "ומיד עומדין העם ואומרים נאמן אתה". Tosafos says מחזורים, not siddurim. Berachos 46a parallel **UNCERTAIN**: Tosafos 46a (ד״ה כל הברכות) as retrieved has no reference to the haftarah.
- **fn15 (Machzor Vitry; Avudraham on amen)** — **UNCERTAIN**: not retrieved.
- **fn16 (רחם על ציון / תנקום נקם; Soferim 13:12)** — **UNCERTAIN**: Soferim 13:12 (Vilna) reads "ולעלובת נפש תושיע", with no תנקום. The censorship claim is the Rav's and is not located.
- **fn17 (Sotah 47a; Sanhedrin 43a; cf. 107b)** — **VERIFIED**: Yehoshua ben Perachya/Yeshu (Sotah 47a, Sanhedrin 107b); "On Passover Eve they hung..." (Sanhedrin 43a). Sofer has Sanhedrin מ״ג; the Plaud summary's "107" is the parallel and was not used.
- **fn18 (SA OC 284:4; Mishnah Megillah 4:5; Or Avraham / Tosafos Rid)** — **VERIFIED**: "קטן יכול להפטיר"; Mishnah 4:5 on a minor maftir. Soferim's word תינוק was not found in chapters 12–14. Or Avraham is **UNCERTAIN**.
- **fn19 (Darkei Moshe, ברוך הוא וברוך שמו)** — **UNCERTAIN**: not in Darkei Moshe OC 124 as retrieved.
- **fn20 (Sotah 33a; MB 101:15–19)** — **VERIFIED**: Rav Yehuda / R' Yochanan, angels do not attend to Aramaic; MB 101:19 "מה דאומרים יקום פורקן ובריך שמיה בצבור".
- **fn21 (Sanhedrin 5a; Tosafos ד״ה דהכא שבט והתם מחוקק)** — **CORRECTED**: the Rav said daf ו׳; the Gemara ("אלו ראשי גליות שבבבל שרודין את ישראל בשבט") and the Tosafos ("ראש גולה מזכרים ונשיא שבא״י מנקבות", citing the Yerushalmi) are on 5a. "House of David" is the Rav's gloss. Rashi 5a has nothing on this.
- **fn22 (Russian siddur, Tsar)** — **UNCERTAIN**: private item. The Rav was unsure of the Tsar's number and the empress's name.
- **fn23 (MB 101:19; Sha'ar Ephraim)** — **VERIFIED** for MB: "אם מתפלל בביתו אין יכול לאמר שום יקום פורקן". Sha'ar Ephraim is **UNCERTAIN**.
- **fn24 (Sefer Chassidim, mazikim on Shabbos)** — **UNCERTAIN**: not located. SA OC 288 was checked and has no explicit ban on sadness (fasting/weeping only).
- **fn25 (Pesachim 112b)** — **CORRECTED** (detail): the Rav said "Wednesday nights"; the Gemara's לילי רביעיות is Tuesday night (Sefaria: "neither on Tuesday nights nor on Shabbat nights"). The Shabbos night part is **VERIFIED**.
- **fn26 (Berachos 6b, אגרא דכלה / דפרקא)** — **VERIFIED**: R' Zeira (פרקא) and Abaye (כלה).
- **fn27 (Rema OC 284:7, Yekum Purkan)** — **VERIFIED**: "ונוהגים לומר יקום פורקן ואין בזה משום איסור תחינה בשבת". The two reasons are the Rav's; MB 284 has no comment on this.
- **fn28 (Rema OC 284:7, העוסקים בצרכי צבור)** — **VERIFIED**. The Gaonic origin is **UNCERTAIN**.
- **fn29 (Tosafos Yom Tov biography; holy-miser legend)** — **UNCERTAIN**: not checkable.
- **fn30 (Megillas Eivah)** — **UNCERTAIN**: not retrieved.
- **fn31 (Be'er HaGolah YD 334, cheramim)** — **UNCERTAIN**: not retrieved.
- **fn32 (Berachos 3a)** — **VERIFIED**: "shakes His head and says: Happy is the king who is thus praised in his house."
- **fn33 (Tosafos Yom Tov's Mi Sheberach; Emunas Yisrael)** — **UNCERTAIN**: not on Sefaria. The author of Emunas Yisrael is not named.
- **Total:** 33 footnotes. 17 VERIFIED (fully or partly: fn2, 3, 5, 6, 9, 10, 11, 13, 14, 17, 18, 20, 23, 26, 27, 28, 32; fn2, 3, 14, 18, 23, 28 only partly), 2 CORRECTED (fn21 Sanhedrin 6→5a with Tosafos wording; fn25 Wednesday→Tuesday night), 14 UNCERTAIN/not checkable (fn1, 4, 7, 8, 12, 15, 16, 19, 22, 24, 29, 30, 31, 33). Sofer-over-Plaud: Maharsha (not Maharshal); Sanhedrin 43 (not 107); "Habiba" not "Aviva" (name omitted in the text); Krasna/Kerestir flagged. Hebrew date 5 Kislev 5787 is computed. Created: final MM/2026-11-15 — ברכות ההפטרה, יקום פורקן, and the מי שברך — False Prophets, the Exilarch, and the Tosafos Yom Tov.html (+ .docx)
- **Post-review fixes (from the Shiur Review, checked against the Sofer transcript):** two-blessing/amen exchange restored (ברכה הסמוכה לחברתה); shtiebel name per Sofer (Krasna; Plaud has Kerastir/Kerestir — uncertain); Bavel/חו"ל exchange re-attributed; "גם טוב" restored in the Tosafos Yom Tov's closing; Tosafos Yom Tov dates 1578/9–1654; Tsar left unnamed (no Nicholas III); Megillas Eivah attribution hedged; chuppah line and 'cue' / בל תוסיף attributions corrected. Mirrored in the Hebrew twin.

---

## 2026-01-04 — פיטום הקטרת

- **fn1 (סדור שער השמים, של"ה)** — **UNCERTAIN**: Shaar HaShamayim plea not checked. **CORRECTED** (body): the Shelah's teacher is the מהר"ם מלובלין per the bilingual recording (summary/HTML had "מהר"ל of Lublin").
- **fn2 (Zohar II Vayakhel 218b; III 224b)** — **UNCERTAIN**: Zohar passages not retrieved.
- **fn3 (Kaf HaChaim OC 132)** — **UNCERTAIN**: not checked. Related **VERIFIED**: Rema, Shulchan Arukh OC 132:2 ("some write" it should be said from the written text, "ולא בעל פה").
- **fn4 (Yoma 26a; HTML body "Yoma 44a")** — **VERIFIED** (Yoma 26a: Mishnah, only priests new to the incense take part in the lottery; Gemara, "because it brings wealth"). **CORRECTED** (body): Rav's "דף מ"ד" kept as his citation, passage given as 26a; Yoma 44a (Sefaria) is about the incense's atonement for slander, not the lottery.
- **fn5 (Taanit 27b; Megillah 31b)** — **VERIFIED** (Taanit 27b "I will ascribe them credit as though they had sacrificed them"; Megillah 31b "I will deem it as if they sacrificed an offering"; added Menachot 110a, Reish Lakish). **CORRECTED**: the Hebrew quotation "בזמן שבית המקדש קיים…" is not the wording of these passages; removed.
- **fn6 (Numbers 17:11-13)** — **VERIFIED** (17:11-13; 14,700 at 17:14, ref extended).
- **fn7 (Shabbat 89a)** — **VERIFIED** (89a: angels' questions incl. jealousy, parents, business; "even the Angel of Death gave him something", Num 17:12). **CORRECTED**: dialogue opens at 88b ("what is one born of a woman doing here among us", "Grasp My throne of glory"); ref now 88b–89a; the word "secret" is the shiur's. Body: added "is there jealousy among you".
- **fn8 (Seder Rav Amram Gaon)** — **UNCERTAIN**: not checked.
- **fn9 (Beit Yosef OC 132, Mahari Abuhav)** — **CORRECTED**: discussion is in Beit Yosef OC **133** (Sefaria Hebrew, VERIFIED): "רבינו הגדול מהר"י א[בוהב]" says to recite only from a written text lest a spice be omitted; BY answers liability is for the actual burning / entering without need (Rashi), not for omission in recitation; omission custom quoted from Orchos Chaim (Baal Halachos). "Only במזיד" not in passage (Rav's). Body: "his great teacher"/"his own רבי" → "this great רבי… רבינו הגדול" (BY b. 1488 was not his student); bracketed clarification added.
- **fn10 (Keritot 6a; Rambam Klei HaMikdash 2)** — **VERIFIED** (Keritot 6a: "חיסר אחת מכל סממניה – חייב מיתה"). Rambam **UNCERTAIN**.
- **fn11 (Rema OC end of 132)** — **CORRECTED**: SA OC 132:2 Rema reads "ולכן נהגו שלא לאומרו בחול" (hurry to work, may skip a spice), not "ולכן נמנעו במדינות אלו לאמרה"; i.e., omitted on weekdays only. Unverified Mishnah Berurah remark removed. Body: siman 132; weekday wording added; Maharash = R' Shalom of Wiener Neustadt (not "מוינא"); niggun ואני בבואי מפדן (not "ואני בעב ימי פדון").
- **fn12 (Shulchan Arukh OC 132, Mechaber)** — **CORRECTED** (body + note): SA 132:2 has no ruling by the Mechaber to print Pitum after davening; the recording credits the של"ה. Heading and paragraph re-attributed.
- **fn13 (Taz OC 132)** — **VERIFIED** (Turei Zahav OC 132: "התפלה היא במקום הקרבת איברים"; "אין לך דבר קודם לתמיד של שחר אלא קטורת"). **CORRECTED** (body + note): Taz's own practice is "לומר פרשת קטורת קודם ברוך שאמר", not "before שמונה עשרה". Yaavetz **UNCERTAIN**.
- **fn14 (Meir Nesivim)** — **UNCERTAIN**: not checked.
- **fn15 (Ribak)** — **CORRECTED** (body + note): recording has "ריב"א יקר" = R' Yehudah ben Yakar; "ריב"ק (רבינו יצחק בן קיימי)" was a Plaud-summary error. Body adds the Rav's קוה אל ה' / אין קדוש כה' framing. Passage **UNCERTAIN**.
- **fn16 (Rambam, Hilchos Tefillah)** — **UNCERTAIN**: Rambam's Order of Prayer could not be read on Sefaria.
- **fn17 (Sefer Raziel HaMalach)** — **UNCERTAIN**: not checkable on Sefaria. **CORRECTED** (body): X-cross stringency is the Steipler's, as related by R' Chaim Kanievsky.
- **fn18 (Meiri Berachos 46a; Biur Halachah 46)** — **CORRECTED** (body + note): recording attributes the 100-berachos reason to the מחזור ויטרי; Meiri/Biur Halachah references unsupported, removed. Machzor Vitry **UNCERTAIN**. "No time on weekdays" reason restated as the Rav's (BY/Mahari Abuhav), noted as parallel to the Rema on Pitum.
- **fn19 (Maharia Assad, siman 1; Niddah 73a)** — **VERIFIED** (Niddah 73a: "Anyone who studies halakhot every day… Do not read halikhot but halakhot"). **CORRECTED** (body): restored Rav's point "לו = ל"ו" (36 tractates with Gemara); work named יהודה יעלה. Teshuvah **UNCERTAIN**.
- **fn20 (Berachos 64a; Nazir 66b; Yoma 87b; Tamid 33b; Isaiah 54:13)** — **VERIFIED** Berakhot 64a, Nazir 66b, Yevamot 122b, Keritot 28b all close with "Torah scholars increase peace in the world" (Isa 54:13). **CORRECTED** (body + note): Yoma 87b and Tamid 33b do not contain it; mnemonic בני"ך = ברכות, נזיר, יבמות, כריתות (recording).
- **Other (non-Sefaria) corrections in HTML (from the bilingual recording):** invented name of the Rav's father ("ר' אריה יהודה הכהן", from the Plaud summary's misreading of "הריני כפרת משכבו") removed; Asher midrash: "letters of אשר = משנה" → Gen 49:20 שמנה = משנה (**VERIFIED** verse; source מדרש תלפיות per Rav); סיכום "גמרא in יומא" → Taanit 2a (**VERIFIED**: service of the heart = prayer); Zevachim "begins Monday January 12" → siyum next Monday; Anim Zemiros "שטיקעלע commotion"/kiddush line replaced by the Rav's account; colophon notes the Sefaria check.
- **Total:** 39 text replacements in the final-MM HTML (25 body, 13 notes rewritten, 1 colophon); 14 VERIFIED (Yoma 26a, Taanit 27b, Megillah 31b, Menachot 110a, Num 17:11-14, Shabbat 88b–89a, Keritot 6a, Beit Yosef OC 133, SA OC 132:2 Rema, Taz OC 132, Niddah 73a, Berakhot 64a/Nazir 66b/Yevamot 122b/Keritot 28b, Gen 49:20, Taanit 2a); ~11 UNCERTAIN/not located (Zohar, Kaf HaChaim, Shaar HaShamayim, Rav Amram, Meir Nesivim, R' Yehudah b. Yakar, Rambam, Raziel, Machzor Vitry, Yehudah Ya'aleh, Midrash Talpiyos). Transcript: bilingual AUDIO-2026-01-04-13-04-20.txt authoritative over the Plaud transcript and summary (nearly every HTML error traced to the summary). Hebrew date 15 Teves 5786 is computed. Modified: final MM/2026-01-04 — פיטום הקטרת.html (original backed up at ~/tmpbuild/bf_2026-01-04/2026-01-04-final-MM-original.html)

---

## 2026-01-11 — תפילת עלינו לשבח

- **fn1 (Seder Rav Amram; Rav Saadyah Gaon)** — **UNCERTAIN**: not on Sefaria/not checked; the Rav's claim (no daily Aleinu) retained as his.
- **fn2 (Rambam, Seder HaTefillah, end of Sefer Ahavah)** — **UNCERTAIN**: Sefaria text could not be retrieved; draft's "appears only in his Rosh HaShanah Malchuyos" unchecked.
- **fn3 (SA OC 132)** — **VERIFIED** / **CORRECTED** (body + note): SA OC 132:2 — the Mechaber's two seifim end with קדושה דסדרא; "ואומרים אחר סיום התפלה עלינו לשבח מעומד" is the Rema's (citing the Kol Bo, not the Tur), as are the pause before ואנחנו כורעים [Tur], Kaddish Yasom and פטום הקטורת. Draft credited אין כאלוקינו/פיטום הקטרת/קדיש to the Mechaber.
- **fn4–fn5 (Machzor Vitry; Rokeach; Orchos Chaim; Pirkei DeRabbi Eliezer)** — **UNCERTAIN**: not checked; the Rav says the PRE passage is absent from printed editions.
- **fn6 (PRE on standing)** — **UNCERTAIN**: note-academic flag stands.
- **fn7 (Maaseh Rav / Halichos Shlomo on bowing)** — **UNCERTAIN**: not checked. (Megillah 22b, Levi's kidah, **VERIFIED** and added in the Sefer Edition.)
- **fn8 (MB "65:14"; "61:28")** — **CORRECTED**: SA OC 65:2 **VERIFIED** ("קרא ק"ש ונכנס לב"ה ומצא צבור שקורין ק"ש צריך לקרות עמהם"); MB 65:9 **VERIFIED** ("וה"ה שאר דבר שהצבור אומרים כגון תהלה לדוד או עלינו קורא עמהם שכן דרך ארץ"). Removed invented reasons ("segulah of three daily recitals", etc.). Rav cited siman 66; Magen Avraham/Machatzis HaShekel not checked.
- **fn9 (Yehoshua 6)** — **VERIFIED** (6:4 seven priests with seven ram's horns; 6:15; 6:20; 6:26 curse). **CORRECTED** (body): "six or seven" kohanim → seven. Added Berachos 54b (**VERIFIED**: the wall of Jericho "swallowed up in its place").
- **fn10 (Sanhedrin)** — **VERIFIED** Mishnah Sanhedrin 6:2 (Achan: "אמנה אנכי חטאתי"; whoever confesses has a share in the World to Come) and Yehoshua 7:19–21 (בני שים נא כבוד; אדרת שנער). **CORRECTED** (body): "דף מ״ה" → "פרק ו׳, דף מ״ג ע״ב–מ״ד" (Rav said מ״ד).
- **fn11 (Chida, forward and backward)** — **UNCERTAIN**: not located; guessed works left as unverified.
- **fn12 (Bamidbar 13:16; "Targum Onkelos")** — Bamidbar 13:16 **VERIFIED**. **CORRECTED** (body + note): humility is in Targum Yonasan ("וכדי חמא משה ענוותנותיה", **VERIFIED**; it is Moshe who sees); Onkelos checked, no mention of humility (error from Plaud summary; primary transcript says תרגום יונתן).
- **fn13 (Apter Rav, Ohev Yisrael)** — **UNCERTAIN**: not checked.
- **fn14 (Seder HaYom)** — **UNCERTAIN**: not checked.
- **fn15 ("Netziv, Haamek She'alah/Davar")** — **CORRECTED** (body + note): recording credits the objection to the "מקור חיים" ("from the נתיבות"); Netziv came from the Plaud summary. Identity of the Mekor Chaim **UNCERTAIN**.
- **fn16 (The Making of a Gadol)** — **UNCERTAIN** (not checked). **CORRECTED** (body + note, from primary transcript): "רב שאול הלוי בעלסקי" → "רב ישראל הלוי בעלסקי" (Plaud files have "Shaul" — flagged as open question); internal "see fn 1 of file 49" removed.
- **fn17 (gematria)** — **CORRECTED** (body + note): primary has וריק (6+200+10+100 = 316 = ישו) and original nusach "לאל לא יושיע" (30+1+30+30+1 = 92 = מחמד); draft had ריק/אל לא and its note declared the Rav's figures wrong. Arithmetic checked.
- **fn18 (YD "159" + Taz)** — **CORRECTED** (body + note): Taz YD 179 s.k. 5 **VERIFIED** ("דכיון דמזכיר שם שמים על הרקיקה הוי בזיון … ועל כן אין להקשות ממה שנוהגין ברקיקה קודם ואנחנו כורעים"); YD 159 is Hilchos Ribbis. Removed unsupported "central discussion in Bach OC 132".
- **fn19 (Maharil, Sefer Minhagim)** — **UNCERTAIN**: not checked.
- **fn20 (Maaseh Rav, כסא כבודו)** — **VERIFIED** ("בעלינו הנוסח וכסא כבודו בשמים כו'"); printed note on יקרו = 316 **not located** (arithmetic 316 checked).
- **fn21 (Bach "OC 132")** — **CORRECTED** (body + note): Bach OC 133 **VERIFIED** ("הטעם הוא לתקוע בלבנו קודם שנפטרים לבתינו יחוד מלכות שמים"; business with the nations, "לא נפנה לבבינו אל האלילים"); Tur OC 133 **VERIFIED** ("ואומר עלינו לשבח…"). Removed claim that the Bach is the basis of the Rema's psak (anachronistic) and that the ascent rationale is the Bach's (it is the Rav's elaboration).
- **fn22 ("חמשה סידורי תפילה")** — **CORRECTED** (body + note): recording attributes saying Aleinu once (not between Mincha and Maariv) to the חתם סופר, with the MB citing the Arizal for saying it after every tefillah; Kol Bo for no Aleinu after Shabbos Shacharis; Skver/Vizhnitz say it. "Chamishah Siddurei Tefillah" came from the Plaud summary. Sources **UNCERTAIN**.
- **Total:** ~12 corrections in the final-MM HTML (27 text replacements: 16 body, 11 notes rewritten — fn3, 8, 9, 10, 12, 15, 16, 17, 18, 21, 22); 15 VERIFIED (SA OC 132:2 Rema; SA OC 65:2; MB 65:9; Yehoshua 6:4/15/20/26; Yehoshua 7:19–21; Mishnah Sanhedrin 6:2; Bamidbar 13:16; Targum Yonasan Bamidbar 13:16; Taz YD 179:5; Tur OC 133; Bach OC 133; Maaseh Rav; Megillah 22b; Berachos 54b); ~12 UNCERTAIN/not checked. Transcript: bilingual Sofer-style AUDIO-2026-01-11-14-37-49.txt authoritative over the Plaud transcript and summary (most draft errors traced to the summary). Hebrew date 22 Teves 5786 is computed. Modified: final MM/2026-01-11 — תפילת עלינו לשבח.html (original backed up at ~/tmpbuild/bf_2026-01-11/finalMM-original.html)

---

## 2026-02-01 — עלינו לשבח, אל תירא, and the שש זכירות

- **fn1 (סידורי תימן; Mitchell First, Hakirah 2011)** — **UNCERTAIN**: not a Sefaria item; article not checked. **CORRECTED** (body): the example word "תכן שבת רצה קרבנותיה / לאל אשר שבת" was invented; the Rav's example is כוננו ידיך (the שירה). "Written extensively / most manuscripts" reduced to the Rav's report (Yemenite siddurim only; the Rav has never seen a כף). "וולומבסקי" → Willemasky.
- **fn2 (ב"ח או"ח קל"ב; חתם סופר; משנה ברורה)** — **VERIFIED** Mishnah Berurah 132:7 (no עלינו after מנחה when מעריב is said close to it; מגן גבורים citing סדר היום). **CORRECTED** (note): the Bach on OC 132 on Sefaria mentions עלינו only in passing and does not give the "descent to the world / leaving shul" reasoning; Chasam Sofer **UNCERTAIN**. Body: "I have not been to a shul that omits it" corrected (participant: Breuer's do).
- **fn3 (ספר הנצחון)** — **UNCERTAIN** (not checked). **CORRECTED** (body): the "Rishonim … ימח שמו וזכרו" claim (from the Plaud summary) removed; the ע-spelling answer restored to R' Yom Tov Lipmann in the debate; added Rav Kamenetsky → Rav Yisrael Belsky, the מוחמד allusion, Rav Tzadok HaKohen.
- **fn4 (Rokeach)** — **UNCERTAIN**.
- **fn5 (Friedrich I, 1703)** — **UNCERTAIN**; unsupported "building on the 1399 statutes of the Holy Roman Empire" removed.
- **fn6 ("יושבי שלו")** — **CORRECTED** (body + note): primary transcript has רב יוסף בער סולובייצ'יק ("Yoshvei Shalu" is the Plaud summary's mis-hearing of "Yosef Ber"); invented supporting sources (סדר היום, בית יוסף) removed; written source **UNCERTAIN**.
- **fn7 (Maharil; ט"ז יו"ד קנ"ט)** — **CORRECTED**: Shulchan Arukh YD 159 (Sefaria) concerns lending at interest; siman removed. Maharil/Taz **UNCERTAIN**. Body: "contemporary פוסקים discouraged it" (not in recording) removed; Chabad and Vizhnitz.
- **fn8 (R' Ephraim of Bonn, 1171)** — **UNCERTAIN** (chronicle not on Sefaria). Body hedged: "in the era of the Crusades"; city not recalled by the Rav (usually Blois).
- **fn9 (MB "קונטרס אחרון" 132)** — **CORRECTED**: **VERIFIED** Mishnah Berurah 132:8 (regular commentary, no Kuntres Acharon): say עלינו באימה וביראה, the heavenly host hears, and the פמליא של מעלה answers "אשרי העם שככה לו" — not "ברוך הוא וברוך שמו" (the Rav's recollection, noted in body).
- **fn10 (Rav Hai Gaon)** — **UNCERTAIN**.
- **fn11 (Proverbs 3:25)** — **VERIFIED**.
- **fn12 (Isaiah 8:10)** — **VERIFIED**.
- **fn13 (Isaiah 46:4; 46:7)** — **VERIFIED**.
- **fn14 (Taz OC 132)** — **VERIFIED** ("עוד אני נוהג לומר בכל יום בשעה שאומר הש"ץ שים שלום ג' פסוקי' אלו"). **CORRECTED**: the Taz found the custom in Provence (פרובינצ'), not "France".
- **fn15 (Kitzur Shelah)** — **UNCERTAIN**; internal cross-reference "file 46, fn 9" removed.
- **fn16 (Esther Rabbah 7:13; Bava Batra 12b)** — **VERIFIED** (Mordechai and the three children; BB 12b:3 R' Yochanan, prophecy given to fools and children). Rav said "Bava Basra daf 10".
- **fn17 (שש זכירות)** — **VERIFIED** Deuteronomy 9:7 (Egel), Micah 6:5 (Balak, among the Chida's additions), Deut 8:18 (quoted by the Rav as another). **CORRECTED** (body list): sixth item "The מן" → חטא העגל (Rav's self-correction).
- **fn18 (Shaar HaKavanos / Arizal)** — **UNCERTAIN**; body "the Arizal brings only four" hedged — the Rav gives it via the Chida.
- **fn19 (Eruvin 53b–54a)** — **VERIFIED** (53b:25; 54a:1). **CORRECTED**: garbled quotation ("בריה דר' אלעזר … היה לומד בלחישה") replaced with the Gemara's text.
- **fn20 (Rambam Talmud Torah 3:12; Eruvin 54a)** — **VERIFIED** (study aloud is retained; 54a:3 "למוציאיהם בפה").
- **fn21 (Chemdas Yamim)** — **UNCERTAIN**. **CORRECTED** (body + note): "רבינו יונה טייב brings לדוד" is a Plaud-summary mis-hearing of "רבים וטובים say it"; removed.
- **fn22 (Minchas Elazar)** — **UNCERTAIN**. **CORRECTED** (body + note): invented "his grandfather, the מנחת ברוך" removed; the Rav was addressing a participant, grandson of the Munkatcher Rav; Shem Shlomo claim removed.
- **fn23 (Rambam, Perek Chelek)** — **VERIFIED** (Rambam on Mishnah Sanhedrin 10:1: thirteen principles; one who rejects one leaves the category of Israel).
- **fn24 (Maharshal; "ר' משה מתוטוטש/מתת"ש")** — **CORRECTED**: R' Moshe Mat, author of מטה משה (primary transcript); ים של שלמה citation not from the shiur; passage **UNCERTAIN**.
- **fn25 (Berakhot 12a)** — **VERIFIED** (12a:5, abolished "due to the grievance of the heretics"); Yerushalmi not checked.
- **fn26 (Rambam Teshuvah 3:6–8)** — **VERIFIED**.
- **fn27 (R' Dovid Cohen, "מסעת כפי")** — **CORRECTED**: title משאת כפי (Sofer text); "now in Lakewood" is Plaud-only, hedged. **UNCERTAIN** (not checked).
- **fn28 (SA OC 307:16)** — **VERIFIED** ("כגון ספר עמנואל"; forbidden on weekdays too; Rema more lenient for Hebrew works). Quoted Hebrew in note is a paraphrase (flagged).
- **fn29 (Nefesh HaRav)** — **UNCERTAIN**; **CORRECTED**: the unsupported list of three titles (נפש הרב, בעקבי הצאן, דברי הרב) replaced with the Rav's "three volumes, Nefesh HaRav is one". Body: the Pope/white-yarmulke line is a participant's quip, not Rav Soloveitchik's; the Rav's "full disclosure" restored.
- **fn30 (Ramban Deut 12:30)** — **VERIFIED** (not to worship Hashem in the manner the nations worship their gods).
- **Other (non-Sefaria) corrections in HTML:** bris reason (the Rav: "I do not know"; suggestions are participants', incl. ר' יוסי); "last week" → two weeks ago for the gematria; colophon notes the Sefaria check.
- **Total:** 41 text replacements in the final-MM HTML (24 body, 17 notes) plus 12 verification annotations; 18 VERIFIED (MB 132:7, MB 132:8, Taz OC 132, Prov 3:25, Isa 8:10, Isa 46:4/7, Esther Rabbah 7:13, Bava Batra 12b, Deut 9:7, Micah 6:5, Deut 8:18, Eruvin 53b–54a, Rambam TT 3:12, Rambam Perek Chelek, Berakhot 12a, Rambam Teshuvah 3:6–8, SA OC 307:16, Ramban Deut 12:30); ~14 UNCERTAIN/not located. Transcript: the bilingual Sofer-style AUDIO-2026-02-01-10-50-01.txt was authoritative over the Plaud transcript and summary (the summary was the source of most errors). Hebrew date 14 Shevat 5786 is computed. Modified: final MM/2026-02-01 — עלינו לשבח, אל תירא, and the שש זכירות.html (original backed up at ~/tmpbuild/bf_2026-02-01/2026-02-01-final-MM-original.html)

---

## 2026-02-22 — קבלת שבת — History and Mystical Practice

- **fn1 (Shabbos 119a)** — **VERIFIED** ("רבי חנינא מיעטף וקאי אפניא דמעלי שבתא, אמר: בואו ונצא לקראת שבת המלכה"; "רבי ינאי ... ואמר: בואי כלה, בואי כלה"). **CORRECTED** (body + note): added the parallel the Rav cited, Bava Kamma 32b — **VERIFIED** ("בואו ונצא לקראת כלה מלכתא").
- **fn2 (Rambam Shabbos 30:2)** — **VERIFIED** (washing, מתעטף בציצית, יושב בכובד ראש, "חכמים הראשונים" gathering students on ערב שבת). **CORRECTED** (body + note): the Rambam does not name R' Chanina and R' Yannai, as the draft claimed.
- **fn3 (Pri Etz Chaim, Shaar HaShabbos)** — **UNCERTAIN**: the שער השבת exists on Sefaria (index checked); content on Kabbalas Shabbos not checked.
- **fn4 (R' Yosef Taitatzak)** — **UNCERTAIN** (biographical; not a Sefaria item). Transcript spelling טאיטאצאק.
- **fn5 (Lecha Dodi, c. 1540; "first printed Salonika 1584")** — **UNCERTAIN**: 1584 is the Rav's; "Salonika" not from the shiur and not checked.
- **fn6 (Magen Avraham OC 68)** — **VERIFIED** ("האר"י ז"ל לא היה אומר פיוטים ופזמונים אלא מה שסדרו הראשונים"). Note added that the Rav's source was Rav Chaim Vital (not located).
- **fn7 (Manos HaLevi, "ונציה ש״ה (1585)")** — **CORRECTED** (note): ש״ה = 1545, inconsistent with 1585; Hebrew year removed, date marked not verified; garble "עדה דרבנן" removed. Body: "פורים מתנה" → משלוח מנות (transcript). Date **UNCERTAIN**.
- **fn8 (Tehillim 95–99, 29)** — **VERIFIED** as references (standard). Weekday correspondence is Plaud-summary only, not in the primary transcript (flagged in review, not changed in final MM).
- **fn9 (Tehillim 29, seven קולות)** — **VERIFIED** (קול ה' ×7: vv. 3, 4×2, 5, 7, 8, 9). **CORRECTED** (body + note): the correspondence to the seven Shabbos berachos is Talmudic — Berakhot 29a **VERIFIED** ("הני שבע דשבתא כנגד מי? אמר רבי חלפתא בן שאול: כנגד שבעה קולות שאמר דוד על המים"), not a "kabbalistic reading"; unsupported "custom to stand" (Plaud summary) replaced with the Rav's eyes-closed practice.
- **fn10 (Beitzah 16a)** — **VERIFIED** (Resh Lakish, "נשמה יתירה נותן הקב"ה באדם ערב שבת ולמוצאי שבת נוטלין אותה הימנו"). **CORRECTED** (note): the Gemara does not link it to בשמים at Havdalah.
- **fn11 (Tikkunei Zohar; EH 61–62 for three בואי כלה)** — **CORRECTED** (note): the Rav attributes the three calls and the marriage stages to Rav Chaim Vital; Tikkunei Zohar / EH references removed as unsupported; RCV source **UNCERTAIN**. Noted that the Gemara has R' Yannai say בואי כלה twice.
- **fn12 (Rashi Bereishis 2:2; Bereishis Rabbah 11:8)** — **CORRECTED** (body + note): Rashi on Gen 2:2 checked — does not contain the בן זוג Midrash; source is Bereishis Rabbah 11:8 **VERIFIED** (R' Shimon bar Yochai: "לכולן יש בן זוג ולי אין בן זוג"; "כנסת ישראל היא בן זוגך"). Hebrew quotations corrected; garble "the יד וזרוע of הקב״ה chose us" removed.
- **fn13 (Rema OC 262, turning)** — **CORRECTED** (callout + note): SA/Rema OC 262 checked — no mention of turning; source is Mishnah Berurah 262:10 **VERIFIED** ("שמהפכין פניהם לצד מערב" at בואי בשלום; some go out to the courtyard). Label "Halachic Hash" → "Halachic Note".
- **fn14 (Sefer HaBahir "§§55–57 Margalioth")** — **CORRECTED** (body + note): Ramban on Exodus 20:8 **VERIFIED** ("ספר הבהיר אות קפב"; "הזכירה ביום והשמירה בלילה"); Sefer HaBahir 182 **VERIFIED** ("זכור לזכר ושמור לכלה" — no day/night; that is the Ramban's reading). Body now credits the Ramban; invented Friday-night/day kiddush parallel replaced with the Rav's acrostic peshat.
- **fn15 (Bereishis Rabbah 22:13; PdRE 19; "Rashi on Tehillim 92")** — **CORRECTED** (body + note): Pirkei DeRabbi Eliezer 19 **VERIFIED** ("בא יום השבת ונעשה סנגור לאדם הראשון"; "ובזכות יום השבת נצל אדם מדינה של גיהנם"; "התחיל משורר ומזמר ליום השבת"); Bereishis Rabbah 22:13 **VERIFIED** but in the Kayin/teshuvah setting; Rashi on Psalms 92:1 checked — does not mention Adam.
- **fn16 (Kesubos 17a "מצוה לשמח חתן וכלה")** — **CORRECTED** (body + note): phrase not on 17a; sugya opens 16b "כיצד מרקדין לפני הכלה" **VERIFIED**; 17a R' Yehudah bar Ilai "בד של הדס" **VERIFIED**.
- **fn17 (SA OC 261:2, plag; "third stanza")** — **CORRECTED** (body + note): the plag permission is the Rema 261:2 **VERIFIED**; Rema 261:4 **VERIFIED** (Mizmor Shir = עניית ברכו); MB 261:31 **VERIFIED** (Lecha Dodi's close "הוי קבלת שבת ממש"); MB 261:21 **VERIFIED** (women accept with candle-lighting). "Third stanza" → final stanza.
- **fn18 (SA 261; MB 261:21 for "Good Shabbos")** — **CORRECTED** (body + note): MB 261:21 concerns women's candle-lighting, not the greeting; the Rav's source is R' Akiva Eiger (location **UNCERTAIN**); the draft had reversed the rule (the concern is that after plag "Gut Shabbos" may constitute acceptance); R' Avraham Weissman's "gutten Erev Shabbos" restored.
- **fn19 (SA OC 306; "SA 327")** — **CORRECTED** (body + note): SA OC 306:8 **VERIFIED** ("הרהור בעסקיו מותר ... מצוה שלא יחשוב בהם כלל ויהא בעיניו כאלו כל מלאכתו עשויה"); speech is 307:1 **VERIFIED** ("ודבר דבר שלא יהא דבורך של שבת כדבורך של חול"); 327 is סיכה (checked) — removed.
- **fn20 (חיי אדם in the name of ר' אייזיק הדרשן; "בחיגא")** — **CORRECTED** (body + note, from primary transcript): the source is the אליה רבה of R' Eliyahu Shapira (Sefaria: Eliyah Rabbah on SA OC exists), in the name of R' Itzik HaDarshan; the sign is ויגש (ויהיה ג' שבט / backward שלג גדול יהיה), not "בחיגא". Siman **UNCERTAIN**.
- **Other (non-Sefaria) corrections in HTML:** callout "structuring of לחיים moments" → adoption of לכה דודי (Plaud "L'chaim"); colophon notes the Sefaria check.
- **Total:** 39 text replacements in the final-MM HTML (15 body/callout, 24 notes); 22 VERIFIED (Shabbat 119a, Bava Kamma 32b, Rambam Shabbat 30:2, Magen Avraham 68, Psalms 29, Berakhot 29a, Beitzah 16a, Bereshit Rabbah 11:8, MB 262:10, Ramban Ex 20:8, Sefer HaBahir 182, PdRE 19, Bereshit Rabbah 22:13, Ketubot 16b, Ketubot 17a, Rema 261:2, Rema 261:4, MB 261:21, MB 261:31, SA OC 306:8, SA OC 307:1, Psalms 19:6/Rashi Ex 19:17 for the Sefer Edition); checked-and-negative: Rashi Gen 2:2, SA/Rema OC 262, Rashi Ps 92:1, SA OC 327:1; ~9 UNCERTAIN/not located (Pri Etz Chaim content, Taitatzak, 1584 printing, Manos HaLevi date, RCV on three בואי כלה, R' Akiva Eiger, Eliyah Rabbah siman, Rambam teshuvah on Mizmor Shir, Midrash on Hashem's Shabbos garments). Transcript: the bilingual Sofer-style "02-22 Lecture_ Kabbalas Shabbos History and Mystical Practice.txt" was authoritative over the Plaud transcript and summary. Hebrew date 5 Adar 5786 is computed. Modified: final MM/2026-02-22 — קבלת שבת — History and Mystical Practice.html (original backed up at ~/tmpbuild/bf_2026-02-22/finalMM-original.html)

---

## 2026-03-08 — תפילת מעריב של חול

- **fn1 (Berakhot 27b–28a)** — **VERIFIED** (27b: the student, Rabbi Yehoshua left standing, Chutzpit told to stop; 28a: "אותו תלמיד רבי שמעון בן יוחאי הוה", eighteen rows of hair turned white). Annotated in the note; body unchanged.
- **fn2 (Rambam Tefillah 1:6; "שלחן ערוך או״ח רל״ה")** — **CORRECTED** (body + note): the HTML said "the הלכה is that we follow רבן גמליאל, מעריב is חובה". Berakhot 27b **VERIFIED**: Abaye rules חובה, Rava רשות; the recording: "רוב פסקן like רבא that מעריב is רשות … but we're מקבל it as חובה". Rambam Tefillah 1:6 **VERIFIED** (not obligatory like שחרית/מנחה; all Israel accepted it as obligatory). SA OC 235 and its claimed "implications" (תשלומין, סמיכת גאולה) removed (not from the shiur). Section V "like the principle of אינו מצווה ועושה" (invented) replaced with Reb Chaim Brisker's חובה על הגברא / חפצא (recording); summary corrected.
- **fn3 (יע״ל קג״ם)** — **VERIFIED** Bava Metzia 22b (mnemonic only; individual case locations not checked). Internal cross-reference "See file 44, fn 16" removed. Body: the expansion of קג״ם as "קמיצה, גלילה, מערכה" (from the Plaud summary's "קמץ גליל מערכה") replaced with the Rav's אביי הוה מסדר סדר המערכה; source restored as the רמ״ע מפאנו (recording); **UNCERTAIN**.
- **fn4 (Rabbeinu Gershom, Bava Batra 22)** — **VERIFIED** (partly): Rabbeinu Gershom on BB 22a, on "אדמגרמיתו גרמי בי אביי": "לפי שאביי לא למד כל כך". The gemilus-chasadim link and "this is why הלכה כרבא" are not in the gloss; marked as the Rav's reading.
- **fn5 (בבא מציעא ל״ג ע״ב; "רבא קרי לי גרמא דעצם")** — **CORRECTED**: BM 33b (Sefaria) has nothing on Abaye/Rava; the passage is **VERIFIED** at Bava Batra 22a (the Rav's own locator), where Rav Adda bar Abba says it; invented Aramaic quotation removed; body notes the Gemara's speaker.
- **fn6 (I Samuel 2:27–36; Rosh Hashanah 18a)** — **VERIFIED** (RH 18a: Rabbah 40, Abaye 60; I Sam 2:31–33 "no elder in your house"). **CORRECTED** (note): the prophecy is delivered by an איש האלקים (2:27) and confirmed to Shmuel (3:11–14), not Shmuel's own curse. Body: Abaye's name "an endearment meaning 'my father'" (invented) → ר״ת אשר בך ירוחם יתום — **VERIFIED** Maharsha (Chidushei Agadot) on Kiddushin 31b citing Sefer Yuchasin; Kiddushin 31b **VERIFIED** (Abaye orphaned, like R' Yochanan).
- **fn7 (Rabbeinu Chananel, נדרים נ״ה; cf. הוריות י״ד)** — **CORRECTED**: recording has "רבנו חננאל … יומא דף נ״ג" (Plaud summary: "נדרים דף נ״ג"); **VERIFIED** Rabbeinu Chananel on Yoma 53b: "וי״א שתהיה בכל הלכה כרבא". Horayos cross-reference removed. Body blessing "תהא רישא כולא כרעא" (garbled) → "יהא רעוא דתרום רישך אכולה כרכא" (**VERIFIED** Yoma 53b).
- **fn8 (קידושין ל״ב; cf. סנהדרין ק״ד)** — **CORRECTED** → Yoma 53a–b (**VERIFIED**: Rava walking backward, legs bruised, threshold bloodied); added Shabbat 88a (**VERIFIED**: Rava's bleeding fingers; a heretic, not "Tzeduki").
- **fn9 (Berakhot 26b)** — **VERIFIED**.
- **fn10 (ברכות כ״ז ע״א; תוספות ב׳ ע״א)** — **CORRECTED** → Berakhot 26b (**VERIFIED**: limbs and fats burned all night; תפלת הערב אין לה קבע). Unsupported Tosafos claim removed.
- **fn11 (ברכות ב׳ ע״ב – ד׳ ע״א)** — **CORRECTED** → Berakhot 4b (**VERIFIED**: comes from the field, reads/studies, then Shema and prayer).
- **fn12 (שלטי גיבורים; ריא״ז)** — **UNCERTAIN** (not checkable on Sefaria). **CORRECTED** (body + note): grandfather is the רי״ד (תוספות רי״ד), not "ר״י"; claims about the Riaz on סמיכה גאולה לתפילה removed. Body: the Riaz rode a gondola himself (recording).
- **fn13 (שו״ת רשב״א ח״א תקמ״ח)** — **UNCERTAIN**: Sefaria's Teshuvot haRashba part I ends at 413; locator not checkable. Editorial "Verify …" instruction removed; Abulafia anecdote marked as the Rav's report. Body "known for his נובלות" corrected.
- **fn14 (חידושי הריטב״א, ברכות ד׳ ע״ב)** — **CORRECTED** (body + note): recording attributes the ruling to the ריא״ז (via שלטי גיבורים), and the requirement is to daven מתוך דברי תורה, not to have said ברכות התורה. Ritva on Berakhot 4b (Sefaria) checked: applies "אם רגיל לקרות קורא" to Ashrei/morning, does not say this. Riaz passage **UNCERTAIN**. ("Ritva" came from the Plaud summary.)
- **fn15 (Psalms 134)** — **VERIFIED** (134:1–2). **CORRECTED** (body + note): nuschaos were reversed — recording: נוסח ספרד says שיר המעלות; נוסח אשכנז begins with והוא רחום (no שיר המעלות, no קדיש) because Minchah and Maariv were said together (the Rav: "I think the אליהו רבה writes it" — **UNCERTAIN**). Invented "Torah said in קדושה דסידרא" reason removed.
- **fn16 (Yerushalmi Berakhot 5:1)** — **VERIFIED** (partly): R' Yochanan, Ps 46:12 and 84:13 "should never leave your lips". Ps 20:10 and "three times each" are not in the passage (the Rav's practice). "Verify exact citation" instruction removed.
- **fn17 (Psalms 78:38)** — **VERIFIED**; 13 words counting maqaf-joined words separately (10 by spaces).
- **fn18 (זוהר ויחי רכ״ד ע״א; cf. תרומה)** — **CORRECTED**/**UNCERTAIN**: recording cites the Zohar in פרשת תרומה; Vayechi locator (not from shiur) removed; passage not located. Body: three angels attributed to the Zohar (as the Rishonim bring it), not "the ראשונים say".
- **fn19 (שו״ת מהרי״ק, cited in SA OC 237)** — **CORRECTED** (body + note): recording has the טור, הלכות מעריב סימן רל״ז, which the Rav traced to מחזור ויטרי ("Maharik" is a Plaud-summary error). **VERIFIED** Tur OC 237: "ויש אומרים לפי שנהגו ללקות ערבית לאחר שחטאו כל היום … לכך נהגו לומר אחר המלקות והוא רחום", "י״ג תיבות … ט״ל תיבות כמנין המלקות"; first reason (no Tamid at night to atone) noted. SA OC 237 (Sefaria) does not mention והוא רחום or מלקות. Machzor Vitry **UNCERTAIN**. Lead "manuscripts dating back to רש״י's son-in-law" corrected.
- **fn20 (Deut 25:3; Mishnah Makkot 3:10; Makkot 22b)** — **VERIFIED**; added Mishnah Makkot 3:14 (**VERIFIED**: reader concludes with והוא רחום). **CORRECTED** (note): 39 derived from "במספר ארבעים", not "לא יסיף's safeguard".
- **fn21 (שלחן גבוה, R' Yosef Molcho)** — **UNCERTAIN** (not checked). **CORRECTED**: the emendation concerns the טור's text, not "the מהרי״ק … carried into the printed שלחן ערוך"; body adds that he is alone and the אחרונים read the Tur literally (recording).
- **Other (non-Sefaria) corrections in HTML:** sponsor "the Klaus family … their יארצייט" → niftar named, ר' יונה נפתלי בן ר' שמשון ע״ה (family name inconsistent across recordings: Claman / Klap / Klaus — dropped); "the Brisker Rav" → ר' חיים בריסקער; subtitle "Three Words" → "Thirty-Nine Words"; colophon notes the Sefaria check.
- **Total:** 54 text replacements in the final-MM HTML (34 body/header/colophon, 16 notes rewritten — fn2, 4, 5, 6, 7, 8, 10, 11, 13, 14, 15, 16, 17, 18, 19, 20, 21 — and 4 note annotations); ~25 VERIFIED (Berakhot 27b, 28a, 26b, 4b; Rambam Tefillah 1:6; BM 22b; BB 22a; Rabbeinu Gershom BB 22a; RH 18a; I Sam 2:27–33; Kiddushin 31b; Maharsha Kiddushin 31b; Yoma 53a, 53b; Rabbeinu Chananel Yoma 53b; Shabbat 88a; Ps 134; Yerushalmi Berakhot 5:1; Ps 78:38; Tur OC 237; Deut 25:3; Mishnah Makkot 3:10, 3:14; Makkot 22b); ~12 UNCERTAIN/not located (Riaz/Shiltei Gibborim ×3, Rashba responsum, Zohar Terumah, Eliyahu Rabbah, Machzor Vitry, Shulchan Gavoah, Rama MiFano, Reb Chaim ×2, Bartenura). Transcript: the bilingual Sofer-style AUDIO-2026-03-08-11-05-25.txt was authoritative over the Plaud transcript and summary (the summary was the source of the Ritva, Maharik, Nedarim, Bava Metzia 33, "קמץ גליל מערכה" and "רבי בריסקער" errors). Hebrew date 19 Adar 5786 is computed. Modified: final MM/2026-03-08 — תפילת מעריב של חול.html (original backed up at ~/tmpbuild/bf_2026-03-08/2026-03-08-final-MM-original.html)

---

## 2026-03-15 — הגדה של פסח — The Foundation of Jewish Transmission

- **fn1 (closing פיוטים; Prague 1590; חיד"א "סנסן ליאיר")** — **UNCERTAIN**: historical claims not on Sefaria, not checked. **CORRECTED** (note): unsupported Chida/"סנסן ליאיר" reference removed; rest marked unverified. Body: "כנסת הגדולה, רב, then תנאים" → אנשי כנסת הגדולה "perhaps" (stray "רב" removed).
- **fn2 ("זוהר חלק ב' מ' ע"א"; "the קבלה")** — **CORRECTED** (body + note): primary transcript has the פסוק בדמייך חיי (לשון רבים) and "חז"ל say דם פסח ודם מילה" ("kabbalah" is the Plaud transcript). **VERIFIED** Yechezkel 16:6 (בדמיך חיי twice); Mechilta, Pischa 5 (מצות פסח ומצות מילה); Shemos Rabbah 17:3 (בדם פסח ובדם מילה). Zohar reference **UNCERTAIN** (not located). Quotation "ואומר לך" → ואמר לך.
- **fn3 (Mechilta Bo parsha 5; cf. Shemos Rabbah 17:3)** — **CORRECTED**: neither contains the smell of the Korban Pesach; **VERIFIED** Shemos Rabbah 19:5 (ריחו הולך מהלך ארבעים יום; אם אין אתם נמולין אין אתם אוכלין; נתערב דם הפסח בדם המילה). Unrecognised term "מצות מילת פסחים" removed.
- **fn4 (Shemos 12:48; Rambam KP 5)** — **VERIFIED** (וכל ערל לא יאכל בו; Rambam Korban Pesach 5:5, מילת עצמו מעכבתו מלעשות פסח).
- **fn5 (Melachim I 19:10, 14; Pirkei DeRabbi Eliezer)** — **VERIFIED** (ואותר אני לבדי in both verses). **CORRECTED** (note): PRE 29 **VERIFIED** for Eliyahu's zeal and presence at every ברית מילה, but it does not mention the סדר (draft said "every ברית מילה and every סדר"). Body: unnamed "One פירוש" restored to the מהר"ם חגיז (primary transcript; source **UNCERTAIN**).
- **fn6 (Shmuel I 15:29)** — **VERIFIED**.
- **fn7 (Pesachim 109a; "Pesachim 114b קליות ואגוזים")** — **CORRECTED**: 114b concerns מרור/חרוסת; **VERIFIED** 109a has both חוטפין מצות בלילי פסחים בשביל תינוקות שלא ישנו and מחלק קליות ואגוזין לתינוקות; draft quotation "מחטפינן מצות" replaced with the Gemara's text.
- **fn8 (Maharal, Gevuros Hashem ch. 4 and 61)** — **CORRECTED**: ch. 4 is on why the servitude was in Egypt; **VERIFIED** ch. 61 (freedom בעצם; דבר מקרי לא יבטל דבר עצמי). Body: added בכל דור ודור חייב אדם לראות את עצמו (**VERIFIED** Mishnah Pesachim 116b) and אנכי ה' אלקיך אשר הוצאתיך, both quoted by the Rav.
- **fn9 (Haggadah, בכל דור ודור עומדים עלינו; "built on Tehillim 124:6–8")** — Liturgy **UNCERTAIN** (not fetched). **CORRECTED**: Tehillim 124:6 **VERIFIED** but "built on" claim and "widely cited in Chassidic and mussar literature" removed; typo "הברוך" fixed. Body: "Long before שפוך חמתך" is a mis-hearing of "Before Shwekey came around" (primary); והיא שעמדה restored.
- **fn10 (four "והגדת לבנך")** — **CORRECTED** (body + note): **VERIFIED** Shemos 13:8 is the only one of the four verses with והגדת; Shemos 13:14 and Devarim 6:20 open כי ישאלך בנך, Shemos 12:26 כי יאמרו אליכם בניכם. Mechilta, Pischa 18 and Yerushalmi Pesachim 10:4 **VERIFIED** (ארבעה בנים).
- **fn11 (חתם סופר על הגדה; תורת משה)** — **CORRECTED** (body + note + h3): no Chasam Sofer in the recording ("ווארט חזקאל … א כאפ, א קשיא, א תירוץ"; Plaud "Chatschul"); attribution came from the Plaud summary; removed.
- **fn12 ("Pesachim 116b; 36b")** — **CORRECTED**: בשעה שמצה ומרור מונחים לפניך is the Mechilta, Pischa 17 (**VERIFIED**: בשעה שהמצה ומרור מונחים לפניך על השלחן), not the Gemara; לחם שעונין עליו דברים הרבה **VERIFIED** at Pesachim 36a (Shmuel) and 115b (baraita), not 36b; Pesachim 116a הוא שואל לעצמו **VERIFIED**; 116b בעבור זה **VERIFIED**. Body: "מנחים" → מונחים; "Some ראשונים" → אחרונים; added Rav Shlomo Zalman Auerbach (primary; **UNCERTAIN**), שלוחו של אדם כמותו vs Kiddushin 41a מצוה בו יותר מבשלוחו (**VERIFIED**), women (MB 473:64 **VERIFIED** גם נשים חייבות … ובאמירת הגדה; MB 472:44 **VERIFIED**), למען תספר באזני בנך (Shemos 10:2 **VERIFIED**).
- **fn13 (Minchas Asher)** — **UNCERTAIN** (not on Sefaria). Body: "According to a מדרש" → ברב עם הדרת מלך (Mishlei 14:28 **VERIFIED**); שומע כעונה restored.
- **fn14 (Abudraham on הא לחמא עניא)** — **UNCERTAIN** (not fetched). **CORRECTED** (note): "and חד גדיא" removed (contradicted fn1). Body: "parts of the זוהר … in Aramaic" corrected (Rav set aside בריך שמיה as Zohar).
- **Other (non-Sefaria) corrections in HTML:** "Reb Shmuel Sneed" → unnamed "חשוב guests" (primary: Rabbi Tzaddok Lehman/Rabbi Lifshitz; Plaud: Shmuel Schneid — unresolved); "The Rav זצ״ל said" → speaker's own remark; Steipler story: Rav Chaim Kanievsky's denial and אל תהי ברכת הדיוט קלה בעיניך (Megillah 15a **VERIFIED**); "ninety minutes" → six or seven minutes; Zachary Olsen/Webberman → Zechariah Olson/Weberman; Gutenberg c. 1440; בן חמש למקרא (Avos 5:21 **VERIFIED**); father's sip from Eliyahu's cup; Chacham Ovadia's matzah-on-a-stick (draft "act out עבדים היינו"); seder date "April 12-13" (2025's) → April 1–2 (5786); colophon notes the Sefaria check.
- **Total:** 28 text replacements in the final-MM HTML (26 body, 1 note-1 edit, 1 colophon) plus 13 notes rewritten (fn2–fn14); 31 VERIFIED (Megillah 15a, Avos 5:21, Bava Basra 14b, Yechezkel 16:6, Mechilta Pischa 5/17/18, Shemos Rabbah 17:3 & 19:5, Shemos 12:48, Rambam KP 5:5, Melachim I 19:10/14, PRE 29, Shmuel I 15:29, Pesachim 36a/109a/115b/116a/116b, Gevuros Hashem 61, Shemos 13:8/13:14/12:26/10:2, Devarim 6:20, Yerushalmi Pesachim 10:4, Kiddushin 41a, MB 472:44 & 473:64, Mishlei 14:28, Tehillim 124:6); ~12 UNCERTAIN/not located (Zohar, Maharam Chagiz, Minchas Asher, Abudraham, RSZA, closing piyutim history, Italian printing statistic, Haggadah liturgy, Shemos 32:26, Pesachim 108b, Rema OC 430, Glass House/Budapest). Transcript: bilingual Sofer-style AUDIO-2026-03-15-12-43-20.txt authoritative over the Plaud transcript and summary (summary was the source of the Chasam Sofer, "the Rav זצ״ל", "Sneed", "according to a מדרש"; Plaud transcript of "kabbalah" and "an hour and a half"). Hebrew date 26 Adar 5786 is computed. Modified: final MM/2026-03-15 — הגדה של פסח — The Foundation of Jewish Transmission.html (original backed up at ~/tmpbuild/bf_2026-03-15/finalMM-original.html)

---

## 2026-11-22 — שבת מברכים and ברכת החודש — Hillel's Calendar, the Prayer of Rav, and a Typesetter's Zayin

- **fn1 (dedication; Bas Ayin yahrzeit)** — **UNCERTAIN**: not a Sefaria matter. Hebrew date 12 Kislev 5787 is computed.
- **fn2 (Mishnah RH 2:6–7)** — **VERIFIED**: 2:6 "כיצד בודקין את העדים"; 2:7 "ראש בית דין אומר מקודש וכל העם עונין אחריו מקודש מקודש" (Bavli 24a); 2:5 Beis Ya'azek; 1:3 messengers. **CORRECTED** (detail): 2:2–4 are the beacon fires (משואות), not messengers; note reworded.
- **fn3 (Beitzah 4b; Rambam KH 5:5)** — **VERIFIED**: "הזהרו במנהג אבותיכם בידיכם"; Rambam 5:5, Sages ordained that the Diaspora keep the custom.
- **fn4 (Sanhedrin 13b–14a, R' Yehudah ben Bava)** — **CORRECTED** (wording): 13b reads "שאילמלא הוא נשתכחו דיני קנסות מישראל", not "אלמלא ר' יהודה בן בבא בטלו"; quotation fixed. Ordination and death on 14a **VERIFIED**. Identification with the Rav's "famous story" **UNCERTAIN** (editor's).
- **fn5 (Rambam KH 5:1–3)** — **VERIFIED**: sighting only with a Sanhedrin in Eretz Yisrael, otherwise the fixed calendar; 5:3 adopted when no established court remained.
- **fn6 (Hillel II; Sefer HaIbbur)** — **UNCERTAIN**: Sefer HaIbbur not on Sefaria. Aruch HaShulchan OC 417:7 calls him "הלל הנשיא, נכד נכדו של רבינו הקדוש", supporting the Rav's self-correction.
- **fn7 (Aruch HaShulchan on Hillel's status)** — **CORRECTED** (location): Aruch HaShulchan OC 417:7, not HeAsid: "וביטול הסנהדרין והסמיכות"; "עיקר סמיכתינו על חשבונם של הלל הנשיא, והחכמים הסמוכים שהיו בימיו". Short citation and note rewritten. HeAsid not checked.
- **fn8 (dating Hillel II)** — **UNCERTAIN**: not a Sefaria matter.
- **fn9 (Seder Rav Amram Gaon)** — **UNCERTAIN**: not on Sefaria.
- **fn10 (Ramban, Hasagos SHM Aseh 153)** — **VERIFIED**: "תקן חשבון העבור הוא קדוש חדשים ועיבור שנים הראויים להתעבר לפי מנינו עד שיבוא אליהו". Rambam SHM Aseh 153 (residents of Eretz Yisrael) **VERIFIED**.
- **fn11 (RH 25b; "Sanhedrin 10b")** — **CORRECTED**: the baraisa "ואין מקדשין את החודש אלא ביום ואם קידשוהו בלילה אינו מקודש" is Sanhedrin **11b** (10b is the number of judges); short citation fixed. RH 25b ("מה משפט ביום") and Rambam KH 2:8 **VERIFIED**.
- **fn12 (SA OC 417:1)** — **VERIFIED**.
- **fn13 ("this Wednesday Rosh Chodesh")** — **CORRECTED** (calendar, computed; not Sefaria): Rosh Chodesh Teves 5787 is Thu–Fri 10–11 Dec 2026 (note had Wed–Thu 9–10 Dec); Rosh Chodesh Kislev was Tue–Wed 10–11 Nov (note had Wed 11 Nov). Remark still **UNCERTAIN**, kept as spoken.
- **fn14 (takanah of the Geonim)** — **UNCERTAIN** (Geonic origin). Reminder function **VERIFIED**: Magen Avraham 417 (citing Yereim); Aruch HaShulchan 417:8 "להודיע לכל אימתי ראש חודש".
- **fn15 (Machzor Vitry, night of Rosh Chodesh)** — **UNCERTAIN**: Machzor Vitry, Laws of Rosh Chodesh (סי׳ רכז–רלג) checked; not found. לששון ולשמחה appears only in the Rosh Chodesh Amidah (סי׳ רלב).
- **fn16 (congregant's formula)** — **UNCERTAIN**: oral.
- **fn17 (Chabad custom)** — **UNCERTAIN**: not a Sefaria matter.
- **fn18 (Magen Avraham 417, standing)** — **VERIFIED**: "נהגו לעמוד בשעת אמירת ר"ח ביום פלוני דוגמת קידוש החודש שהי' מעומד" (s"k 1 per R' Akiva Eiger); same in MB 417:1 and Aruch HaShulchan 417:8.
- **fn19 (Rabbi Akiva Eiger; RH 25)** — **CORRECTED** (detail + body): RAE on OC 417: "בער אנכי ולא ידעתי היכן מצינו דקידוש החדש היא מעומד ואדרבה ברפ"ג דר"ה משמע שהיה מיושב" = Mishnah on RH 25b ("יעמדו השנים ויושיבו"). The printed gloss has only the question; the answer "Beis Din sat, everyone else stood" is the Rav's. Body reworded to "The Rav answers, in Rabbi Akiva Eiger's name"; note quotes the gloss. Tehillim 82:1 **VERIFIED**.
- **fn20 (Minhagim of Worms)** — **UNCERTAIN**: not on Sefaria.
- **fn21 (RH 16b; Rema 581:3)** — **VERIFIED**: "ותוקעין ומריעין כשהן עומדין כדי לערבב השטן"; Rema "ואין תוקעין בערב ראש השנה (מנהגים)"; MB 581:24 gives both reasons, the Satan one "במנהגים".
- **fn22 (RH 8a–b; בכסה)** — **VERIFIED** (partly): question 8a, answer 8b; Magen Avraham 417 and MB 417:1 give בכסה ליום חגנו as the hint, with no mention of the Satan. Rishonim with the Satan reason **UNCERTAIN**.
- **fn23 (MB 417:1; Sha'ar HaTziyun)** — **UNCERTAIN**: Sha'ar HaTziyun not on Sefaria; MB 417:1 has only the remez. Aruch HaShulchan 417:9 gives related reasons.
- **fn24 (Roman rite, not blessing Av)** — **VERIFIED** (partly): MB 417:1 "ויש מקומות שאין נוהגין לברך ר"ח אב משום שהוא חודש של פורעניות". Roman-rite attribution and the two shuls **UNCERTAIN**.
- **fn25 (Acharonim against omitting Av)** — **UNCERTAIN**: MB 417:1 records the custom without rejecting it.
- **fn26 (Chevron)** — **UNCERTAIN**: oral.
- **fn27 (double יראת שמים)** — **VERIFIED**: Berachos 16b has יראת חטא (7th) and אהבת תורה ויראת שמים (10th); no יראת שמים in the first.
- **fn28 (Eruvin 50b; Kesubos 8a)** — **VERIFIED**: "רב תנא הוא ופליג" on both.
- **fn29 (Berachos 16b, Rav's prayer)** — **VERIFIED**: on 16b (the Rav said ט״ז ע״א). **CORRECTED** (one word): "שתמלא לנו **את** כל משאלות לבנו". List of Amoraim **VERIFIED** (also Rava, Rav Sheshes).
- **fn30 (SA OC 122)** — **CORRECTED** (detail + note body): 122:2 "אין נכון לומר תחנונים קודם יהיו לרצון אלא אחר סיום י"ח מיד יאמר יהיו לרצון", may repeat after; note said "before or after".
- **fn31 (Aruch HaShulchan, יהי רצון on Shabbos)** — **VERIFIED**: OC 417:9 "תמיהני היאך מותר להתפלל בשבת תפילה חדשה"; "ומבקשים על פרנסה ושארי צרכים, ואיך מותר בשבת?"; "ואי איישר חילי אבטלנה". Short citation now 417:9. "Rip it out of the siddur" is the Rav's rendering.
- **fn32 (Yerushalmi Shabbos 15:3; SA OC 288:9)** — **CORRECTED**: "תני אסור לתבוע צרכיו בשבת" is the Yerushalmi (**VERIFIED**), not SA 288:9 (which is about crying out, except צרת המזונות). "בקושי התירו לנחם אבלים ולבקר חולים בשבת" is Bavli Shabbos 12b, R' Chanina; Yerushalmi has "מדוחק התירו לשאול שלום בשבת". Rashi Shemos 20:9 **VERIFIED**; "(from Mechilta)" dropped (Rashi marks it שם; not checked). Short and expanded rewritten.
- **fn33 (Tosafos, רעינו זונינו)** — **CORRECTED** (location): Tosafos Berachos **48b** ד"ה מתחיל בנחמה, citing the Yerushalmi: "טופס ברכות כך הוא". Yerushalmi Shabbos 15:3: R' Zeira to R' Chiya bar Abba, "רעינו פרנסינו... טופס ברכות כך הן" (**VERIFIED**).
- **fn34 (Minchas Elazar)** — **UNCERTAIN**: not on Sefaria.
- **fn35 (תפילת רבים; Bava Kamma 92a)** — **VERIFIED**: BK 92a, Rava. Acharonim **UNCERTAIN**.
- **fn36 (meforshim on בזכות תפילת רב)** — **UNCERTAIN**.
- **fn37 (Sanhedrin 42a; MB 215:14)** — **CORRECTED** (detail): Sanhedrin 42a **VERIFIED**. MB 215:14: "גדול בשעה שלומד הברכות בגמרא אומר בלא הזכרת השם"; note had implied the Name may be said. Posek **UNCERTAIN**.
- **fn38 (Berachos 3a)** — **VERIFIED**. Posek **UNCERTAIN**.
- **fn39 (typesetter theme)** — not a source; no flag.
- **fn40 (Ohev Yisrael, Bo)** — **VERIFIED**: comment 4, "וזהו אין אסתר מגדת היינו אין הלבנה מגדת ואומרת המולד שלה להחיצונים". The text is about concealing from the חיצונים; "not aloud" is the Rav's application. Note reworded.
- **fn41 (Esther 2:20; Megillah 13a)** — **CORRECTED** (wording): R' Nechemiah, "הדסה שמה, ולמה נקראת אסתר? שהיו אומות העולם קורין אותה על שום אסתהר"; Rashi "ירח יפה כלבנה". Greek etymology **UNCERTAIN**.
- **fn42 (where the molad is announced)** — **UNCERTAIN**: oral.
- **fn43 (Levush 417)** — **UNCERTAIN**: Levush OC not on Sefaria. Compare Aruch HaShulchan 417:9 "לסימן טוב ותקות הגאולה".
- **fn44 (Rambam Sanhedrin 4:11)** — **VERIFIED**: "...הרי אלו סמוכים"; "והדבר צריך הכרע".
- **fn45 (Sefardi order)** — **UNCERTAIN**.
- **fn46 (before Musaf)** — not a source; no flag.
- **fn47 (יחדשהו nusach)** — **UNCERTAIN**.
- **fn48 (ולגשמים בעתם)** — **UNCERTAIN**.
- **fn49 (Makkos 3:16)** — **VERIFIED** (Sefaria spells ומצוות).
- **Total:** 49 footnotes. 18 VERIFIED (fully or partly: fn2, 3, 5, 10, 12, 18, 21, 22, 24, 27, 28, 29, 31, 35, 38, 40, 44, 49), 10 CORRECTED (fn4 R' Yehudah ben Bava wording; fn7 Aruch HaShulchan HeAsid→OC 417:7; fn11 Sanhedrin 10b→11b; fn13 calendar dates; fn19 RAE answer is the Rav's (body reworded); fn30 SA 122:2 order; fn32 Yerushalmi/Bavli 12b/SA 288:9 sorted; fn33 Tosafos 48b ד"ה מתחיל בנחמה; fn37 MB 215:14 without the Name; fn41 Megillah 13a wording; plus one-word fixes in fn2, fn29 and fn40 reworded), 19 UNCERTAIN/not checkable (fn1, 6, 8, 9, 14, 15, 16, 17, 20, 23, 25, 26, 34, 36, 42, 43, 45, 47, 48), 2 not sources (fn39, 46). Not on Sefaria: Seder Rav Amram, Levush OC, Sha'ar HaTziyun, Sefer HaIbbur, Minchas Elazar, Worms minhagim. Body text changed in Section VI (Rabbi Akiva Eiger's answer attributed to the Rav). Hebrew date 12 Kislev 5787 is computed. Modified: final MM/2026-11-22 — שבת מברכים and ברכת החודש — Hillel's Calendar, the Prayer of Rav, and a Typesetter's Zayin.html (backup at ~/tmpbuild/wk1122/en-pre-sefaria.html).

---

## 2026-11-26 — הלכות חנוכה and פרסומי ניסא — The Rivash, the Talmidim of the Gra, and a Glass Box from Yerushalayim

- **fn1 (dedication; names)** — **UNCERTAIN**: not a Sefaria matter. The names differ between the two transcripts. Hebrew date 16 Kislev 5787 is computed.
- **fn2 (bris; Rav Tzadok HaKohen)** — **UNCERTAIN**: not a Sefaria matter.
- **fn3 (Pesachim 6a; SA OC 429:1; MB 429:1)** — **CORRECTED** (wording + body): the baraisa is on Pesachim 6a and the Moshe/Pesach Sheni source is on 6b. SA 429:1 reads "שואלים בהלכות פסח קודם לפסח שלשים יום", without ודורשין. MB 429:1 does not extend the thirty days to all festivals ("החיוב שלשים יום הוא רק בפסח"; "די באיזה ימים קודם"). Expanded note fixed; bracket added in the body.
- **fn4 (Pnei Yehoshua; R' Shlomo Kluger)** — **VERIFIED** (partly): Pnei Yehoshua Megillah 4a (on Rashi ד"ה שואלין ודורשין), "בחנוכה נמי מצוה לשאול ולדרוש מענינו של יום". It gives no thirty-day period for Chanukah. R' Shlomo Kluger not on Sefaria.
- **fn5 (Mishnah BK 6:6 / 62b)** — **VERIFIED**: "רבי יהודה אומר, בנר חנוכה פטור"; the Mishnah opens BK 62b.
- **fn6 (Shabbos 21b baraisa)** — **VERIFIED**: the baraisa and "עד שתכלה רגל מן השוק" are on 21b. "נר חנוכה עדיף משום פרסומי ניסא" is on 23b.
- **fn7 (Rashi/Tosafos 21b, courtyard)** — **CORRECTED** (detail): Tosafos "אבל אם יש חצר לפני הבית מצוה להניח על פתח חצר" **VERIFIED**. But Rashi (ד"ה מבחוץ) also says "ולא ברה"ר אלא בחצרו", whereas the note had Rashi at the house door. SA 671:5 (courtyard) **VERIFIED**.
- **fn8 (Shabbos 45a + Rashi; Gittin)** — **CORRECTED** (detail): Rashi 45a gives two explanations, "והם גזרו שלא להדליק" and "ביום חגם אין מניחין לדלוק אור אלא בבית ע"ז". Rashi 21b ד"ה הסכנה gives the festival reason. The Chabar taking away the lamp is Gittin 16b–17a ("שקלה לשרגא מקמייהו"), which matches the Rav. Expanded note tightened.
- **fn9 (SA OC 671:5)** — **VERIFIED**: "ובשעת הסכנה שאינו רשאי לקיים המצוה מניחו על שלחנו ודיו".
- **fn10 (public menorahs 1974/1979)** — **UNCERTAIN**: historical, not Sefaria.
- **fn11 (Rambam Chanukah 4:12)** — **VERIFIED**.
- **fn12 (Shabbos 21b; Rema 673:1)** — **CORRECTED** (detail): Rema 673:1 "ומיהו שמן זית מצוה מן המובחר" gives no reason. The reason "לפי שבו היה הנס" is Kol Bo 44, which the Rema cites. Expanded and short notes fixed. 21b **VERIFIED**; SA 671:2 not checked.
- **fn13 (sifrei machshavah)** — **UNCERTAIN**: no source named.
- **fn14 (היכרא לבני ביתו)** — **CORRECTED** (source): the phrase is not in Tosafos 21b. It is in Rema 671:7 ("אין היכר רק לבני הבית"), Kol Bo 44 ("וליכא היכרא אלא לבני הבית") and Rivash 111 ("פרסומי ניסא כי אם לבני ביתו לבד"). Expanded note fixed.
- **fn15 (news)** — **UNCERTAIN**: not Sefaria.
- **fn16 (Bondi story)** — **UNCERTAIN**: not Sefaria.
- **fn17 (Tarmuda'i + Rashi)** — **VERIFIED**: Rashi "שם אומה מלקטי עצים דקים ומתעכבין בשוק עד שהולכים בני השוק לבתיהם".
- **fn18 (Rivash)** — **VERIFIED**: Shu"t HaRivash 111, "וכיון שעתה שיד האומות תקפה עלינו". The teshuvah's question is about lighting in shul. Short citation now gives siman 111.
- **fn19 (Rav Yaakov Kamenetsky)** — **UNCERTAIN**: oral.
- **fn20 (Satmar Rav)** — **UNCERTAIN**: oral.
- **fn21 (Shmuel I 15:29)** — **VERIFIED**. Slogan attribution **UNCERTAIN**.
- **fn22 (Vayikra 18:3; YD 178:1)** — **VERIFIED**.
- **fn23 (Kol Bo 44)** — **VERIFIED**: "וכתבו מקצת הגאונים ז"ל דבזמן הזה שמדליקין מבפנים מפני חשש שמא יכבוה הגוים הדרים בינינו", brought in the name of Geonim. Kol Bo's provenance (Provence, not Germany) **UNCERTAIN**, historical.
- **fn24 (Rema 671:7)** — **CORRECTED** (wording + body): the Rema reads "ומיהו בזמן הזה שכולו מדליקין בפנים ואין היכר לבני רשות הרבים כלל"; "נהגו כל ישראל בכל מקום" is the Rav's paraphrase. Bracket with the Rema's words added in the body.
- **fn25 (Or Zarua; Ittur)** — **CORRECTED** (location + body): Or Zarua Hilchos Chanukah is vol. 2, simanim 321–328. In 323 he writes "והאידנא דליכא סכנה לא ידענא מאי טעמא אין אנו מדליקין בחצירות", with no כיון שנהגו (simanim 321–324 checked). Bracket added in the body. Ittur **UNCERTAIN**.
- **fn26 (SA OC 670:1; half hour)** — **CORRECTED** (detail): 670:1 "ונוהגות הנשים שלא לעשות מלאכה בעוד שהנרות דולקות". The half hour is MB 670:4 ("כחצי שעה"). Expanded note fixed; the Rema was not checked.
- **fn27 (Gra's talmidim aliyah)** — **UNCERTAIN**: historical.
- **fn28 (Rema OC 128:44)** — **VERIFIED**: "נהגו בכל מדינות אלו שאין נושאין כפים אלא בי"ט". The Gra attribution **UNCERTAIN**.
- **fn29 (Perushim lighting outdoors)** — **UNCERTAIN**.
- **fn30 (Maharil Diskin, Chazon Ish, Brisker Rav)** — **UNCERTAIN**: biographical.
- **fn31 (Shabbos 22a; Menachos 43b)** — **VERIFIED**. Arizal **UNCERTAIN**.
- **fn32 (Rav Ehrenberg)** — **UNCERTAIN**: Dvar Yehoshua is not on Sefaria.
- **fn33 (משעת הסכנה ואילך)** — **CORRECTED** (wording + body): not in Shabbos 21b ("ובשעת הסכנה מניחה על שלחנו ודיו"). Kesubos 3b reads "ומסכנה ואילך", not "משעת הסכנה ואילך". Short and expanded notes fixed; bracket added in the body.
- **fn34 (congregant's objection)** — **UNCERTAIN**: garbled.
- **fn35 (Mishnah Kesubos 1:1)** — **VERIFIED**.
- **fn36 (Kesubos 3b)** — **CORRECTED** (wording): Rabbah, "דאמרי: בתולה הנשאת ביום הרביעי תיבעל להגמון תחילה" (no גזרו). "ומסכנה ואילך נהגו העם לכנוס בשלישי, ולא מיחו בידם חכמים". Short and expanded notes fixed.
- **fn37 (Rav Elyashiv)** — **UNCERTAIN**.
- **fn38 (Beitzah 4b; Orchos Chaim)** — **VERIFIED**: "זימנין דגזרו המלכות גזירה ואתי לאקלקולי". Bracket added after the Rav's "דילמא אתי מלכות". Orchos Chaim **UNCERTAIN**.
- **fn39 (Rav Elyashiv vs Rav Ehrenberg)** — **UNCERTAIN**.
- **fn40 (Rav Asher Weiss lighting both)** — **UNCERTAIN**: congregant's report.
- **fn41 (Aruch HaShulchan, climate)** — **VERIFIED** (location supplied): AH OC 671:24, "ימי סגריר, גשם ושלג ורוחות חזקים". Short citation now 671:24.
- **fn42 (Ritva via Aruch HaShulchan)** — **CORRECTED** (attribution + body): AH 671 (all se'ifim) does not cite the Ritva. 671:24 says that although there is no danger it is almost impossible "אם לא להסגירם בזכוכית. וכולי האי לא אטרחוהו רבנן". Bracket added in the body. Ritva could not be fetched.
- **fn43 (Yaavetz)** — **VERIFIED**: She'ilas Yaavetz I:149, lighting in a glass lantern because of wind, with proof from the עששית; "וגם טורח רב יש בדבר והוצאה מרובה". "לא רצו להטריח" is a paraphrase (cf. AH "לא אטרחוהו רבנן").
- **fn44 (Shabbos 23a עששית)** — **VERIFIED**.
- **fn45 (Sukkah 26a; Minchas Asher)** — **VERIFIED**: "מצטער פטור מן הסוכה". Minchas Asher **UNCERTAIN**, not on Sefaria.
- **fn46 (AH, glass)** — **VERIFIED**: 671:24 "דבזה לא יהיה היכר למצוה כל כך". Tinted-glass Acharonim **UNCERTAIN**.
- **fn47 (Tosefta, Darkhei Emori)** — **CORRECTED** (detail + body): Tosefta Shabbos 7:10 (Sefaria), "והנותנת ברזא בין האפרוחים … אם מפני הרעמים ואם מפני הברק הרי זה מותר". It speaks of chicks only, not rods on homes or coops. Bracket added in the body. Shabbos 67b has no such case.
- **fn48 (Vayikra 19:32; YD 244)** — **VERIFIED**: 244:1 rising before a chacham and a שיבה; 244:2 "משיגיע לתוך ארבע אמותיו"; Kiddushin 33a, ארבע אמות.
- **fn49 (Kiddush Levanah through a window)** — **CORRECTED** (location): MB 426:21 (not 426:13) says not under a roof, and through a window only if one cannot go out; Rema 426:4 "ואין מקדשין הלבנה תחת הגג". Maharshal **UNCERTAIN**, not cited there.
- **fn50 (Tiferes Yisrael; Rogatchover)** — **UNCERTAIN**.
- **fn51 (SA OC 139:3)** — **VERIFIED** (partly): "אסור לקרות אפי' אות אחת שלא מן הכתב" (blind reader). The consensus on glasses **UNCERTAIN**.
- **fn52 (Shabbos 22a–23a; SA 675:1)** — **CORRECTED** (detail): 22a above twenty amos פסולה, 22b הדליקה בפנים והוציאה, and 23a הדלקה עושה מצוה are **VERIFIED**. SA 675:1 has inside→outside and holding it, but no twenty amos. Expanded note fixed; the lowering case is the Rav's application.
- **fn53 (Maharil Diskin's box)** — **UNCERTAIN**: no written source.
- **fn54 (Chasam Sofer?)** — **UNCERTAIN**: garbled.
- **fn55 (Avos 5:5; Yoma 21b)** — **VERIFIED**: "ולא נצחה הרוח את עמוד העשן"; Yoma 21b, the five things absent in the second Temple.
- **fn56 (Munkatcher and Herzl)** — **UNCERTAIN**: oral.
- **fn57 (Rav Teichtal)** — **UNCERTAIN** (historical): the Rav said he died in 1944; conventionally January 1945 (Shevat 5705). Eim HaBanim Semeichah was printed in Budapest in 1943. Not a Sefaria matter; body unchanged.
- **fn58 (descendants; R' Brandsdorfer)** — **UNCERTAIN**.
- **fn59 (Mishneh Sachir)** — **UNCERTAIN**: not on Sefaria.
- **fn60 (Or Zarua, demographics)** — **UNCERTAIN**: not in Or Zarua II:321–324.
- **fn61 (Eichah Rabbah; Yerushalmi Sukkah 5:1)** — **VERIFIED**: Eichah Rabbah 1:45, טרכינוס (Trajan), born "בליל תשעה באב", and the English edition has "the baby died on Hanukkah". Yerushalmi Sukkah 5:1 has a son born on 9 Av and a daughter who died on Chanukah, "והדליקו נירות". Bracket "[the Midrash names Trajan]" added after the Rav's "Adrianus".
- **fn62 (Bnei Yissaschar; Sfas Emes)** — **UNCERTAIN**: no maamar given; not checked.
- **fn63 (Rebbe Reb Bunim)** — **UNCERTAIN**: oral.
- **fn64 (Sfas Emes / Kozhnitzer Maggid)** — **UNCERTAIN**: no location.
- **Total:** 64 footnotes.
  - 23 VERIFIED (fully or partly): fn4, 5, 6, 9, 11, 17, 18, 21, 22, 23, 28, 31, 35, 38, 41, 43, 44, 45, 46, 48, 51, 55, 61.
  - 14 CORRECTED:
    - fn3 SA 429:1 wording and MB 429:1 (body bracket)
    - fn7 Rashi also says courtyard
    - fn8 Rashi 45a/21b, Gittin
    - fn12 olive-oil reason is the Kol Bo's
    - fn14 היכרא לבני ביתו is not Tosafos
    - fn24 Rema 671:7 wording (body bracket)
    - fn25 Or Zarua II:323 "לא ידענא" (body bracket)
    - fn26 half hour is MB 670:4
    - fn33 משעת הסכנה ואילך → Kesubos "ומסכנה ואילך" (body bracket)
    - fn36 Kesubos 3b wording
    - fn42 AH does not cite the Ritva (body bracket)
    - fn47 Tosefta 7:10, chicks only (body bracket)
    - fn49 MB 426:21
    - fn52 SA 675:1 has no twenty amos
  - 27 UNCERTAIN/not checkable: fn1, 2, 10, 13, 15, 16, 19, 20, 27, 29, 30, 32, 34, 37, 39, 40, 50, 53, 54, 56, 57, 58, 59, 60, 62, 63, 64.
  - Not on Sefaria or not reachable: Shu"t R' Shlomo Kluger, Ittur, Dvar Yehoshua, Mishneh Sachir, Minchas Asher, Ritva on Shabbos (fetch error).
  - Body text changed: 8 bracketed clarifications (fn3, 24, 25, 33, 38, 42, 47, 61). The Rav's words are kept.
  - Short citations updated: fn12, 18, 33, 36, 41, 46, 47, 49.
  - Modified: final MM/2026-11-26 — הלכות חנוכה and פרסומי ניסא — The Rivash, the Talmidim of the Gra, and a Glass Box from Yerushalayim.html (backup at ~/tmpbuild/wk1126/en-pre-sefaria.html).

---

## 2026-03-22 — The Significance of the Seder — Ground Brick in חרוסת, the Algerian מרור, and a שאלה in ירושלים

- **fn1 (שיבולי הלקט, "treatment of סדר ליל פסח")** — **VERIFIED** Shibbolei HaLeket 218 (Buber ed.): ויש משימין בה מעט חומר או גרידת לבינה זכר לטיט; note now cites the siman and quotes it.
- **fn2 (Shemos 1:14)** — **VERIFIED**.
- **fn3 (מחזור בני רומי תרצ״ח)** — **UNCERTAIN** (not on Sefaria). **CORRECTED** (note): unsupported "affirmed by the Rabbinate of Rome … just before the racial laws" removed. Body: יפה עושים → יפה הן עושין (primary).
- **fn4 (Tashbetz)** — **CORRECTED** (note): claim that the תשב״ץ documents the מרור-throwing custom removed (the Rav cites him only for the community's stature); custom source **UNCERTAIN**.
- **fn5 (SA OC 171)** — **VERIFIED** 171:1 (ואין זורקים הפת משום בזיון אוכלים; כשם שאין זורקין את הפת …); added Berachos 50b (**VERIFIED**). Unsupported "derives from the ברכה … חסד" removed.
- **fn6 ("תענית כ' ע"ב; כתובות ק"ה ע"ב")** — **CORRECTED**: Taanis 24b (**VERIFIED**: Rav Yehuda, two people throwing bread back and forth; famine); 20b has no such story; "Rav Huna (some say Rav Yehuda)" removed; Kesubos 105b concerns judges' gifts, and "ענני שמים withheld" is invented, so removed. The Rav's Kesubos reference remains **UNCERTAIN**.
- **fn7 (Lonzano, שתי ידות / דרך חיים; Birkei Yosef)** — **UNCERTAIN** (Birkei Yosef fetch failed; gloss not located). Note rewritten; added Devarim 28:34 והיית משוגע (**VERIFIED**). Body: Lonzano "fifteenth century" → sixteenth; Chida "seventeenth century" → eighteenth (primary "1500s", "1700s"; the summary was the source of the error).
- **fn8 (Rema OC 552, "dip a hard-boiled egg or piece of bread")** — **CORRECTED**: **VERIFIED** 552:6 ויש מחמירים לטבל אחר אכילה פת באפר … ויגרס בחצץ (bread only; eggs as mourners' food are in 552:5).
- **fn9 (Chacham Tzvi "סימנים ק"כ-קי"ט")** — **CORRECTED** → siman 119 (**VERIFIED**: lettuce, not קרי״ן; a כזית of it is dangerous, ואין בו מצוה). Unsupported Yaavetz / RSZA "follow" removed; יצא שכרו בהפסדו marked as the Rav's paraphrase.
- **fn10 (Mishnah Pesachim 2:6; Pesachim 39a)** — **CORRECTED**: Mishnah order is חזרת, תמכא, חרחבינא, עולשין, מרור (**VERIFIED**); 39a has מצוה בחזרת and שתחילתו רך וסופו קשה (**VERIFIED**), not "תחילתו ימתיק וסופו ימרר". Body now gives the Rav's words, תחילתו מתוק וסופו מר.
- **fn11 (Rashbam 116a "ד"ה חרוסת", named from texture)** — **CORRECTED**: **VERIFIED** Rashbam ד״ה תבלין: בשמים שמטילין בחרוסת זכר לתבן (וחרס) שכותשין בו הדק זכר לטיט; Rashi: … זכר לתבן וחרוסת שכותשים בו הדק. Body paragraph rewritten to the Rashbam's words (as the Rav quoted them in the primary).
- **fn12 (Shir 8:5; Sotah 11b; "the סנהדרין debate")** — **VERIFIED** Shir 8:5, Sotah 11b (also Devarim 32:13 ויניקהו, **VERIFIED**). **CORRECTED**: the two opinions are Pesachim 116a (**VERIFIED** R' Levi זכר לתפוח, R' Yochanan זכר לטיט, Abaye צריך לקהוייה וצריך לסמוכיה), not Sanhedrin. Body "The גמרא in סנהדרין" → פסחים (קט״ז ע״א) (primary: "It's a גמרא in פסחים").
- **fn13 (Melechet Shlomo "examined ancient manuscripts")** — **CORRECTED** (note): **VERIFIED** Tosafos Yom Tov on Mishnah Pesachim 10:3 derives חרוסת מלשון חרס; Melechet Shlomo asked scholars who said לשון רש״י ז״ל מוטעה וצריך להגיה → וחרוסת שכותשין אותו הדק. He cites no manuscripts (the Rav's recollection is left in the body).
- **fn14 (Tzemach David)** — **UNCERTAIN** (not on Sefaria); "collaborated with … Kepler" removed.
- **fn15 (Mishnah Beitzah 1:1; "Beitzah 2a–7b")** — **VERIFIED** 1:1; **CORRECTED**: the Shabbos-then-Yom-Tov rule is Rabbah, 2b (**VERIFIED**), not the Mishnah (the Rav's slip, kept in the body and explained in the note).
- **fn16 (Beitzah 3b–4a, דבר שיש לו מתירין)** — **VERIFIED** 3b (not nullified even in a thousand).
- **fn17 (שו"ת שואל ציון)** — **CORRECTED** (body ×5 + h3 + note): primary has רב יהושע לייב דיסקין; "שואל ציון" was the Plaud summary's mishearing (Plaud transcript "If Shulev, this can"). Source **UNCERTAIN**. Body also "the פוסקים of ירושלים" → רב יהושע לייב דיסקין.
- **fn18 (Niddah 17a; Pesachim 112a)** — **VERIFIED** Niddah 17a (five things; רוח רעה שורה עליהן). **CORRECTED**: the draft's list ("mixed wine, meat unaccompanied by a chaperone") was replaced with the Gemara's; Pesachim 112a has no such passage and was removed. Body "נדה דף ל״ז" → י״ז (primary "דף יז"; ל״ז came from the summary).
- **fn19 (Mordechai; YD 102)** — **VERIFIED** YD 102:1 with gloss (food that would spoil before it becomes permitted is not יש לו מתירין; accepted). Mordechai **UNCERTAIN**.
- **fn20 (Shemos 12:42; Pesachim 109b)** — **VERIFIED** (ליל שמרים; Rav Nachman ליל המשומר ובא מן המזיקין). **CORRECTED**: "preserving the תשובה of the שואל ציון" removed. Body: "The Resolution — שולי צח" / "given in שולי צח" → answer given in a ספר in the name of רב אלישיב (primary; Plaud "Yashav … Shulay tzach"). The book is **UNCERTAIN**.
- **Other (non-Sefaria) corrections in the HTML:** the Algerians "would rinse the מרור" → did *not* rinse (primary, said twice); "Berel Wein, Rav Shalom" → Rabbi Berel Wein עליו השלום, plus שלשלת הקבלה and סדר הדורות; the colophon notes the Sefaria check.
- **Total:** 34 scripted replacements in the final-MM HTML: 15 body/heading edits (one of them the רשב״ם paragraph), 18 notes rewritten (fn1, 3–15, 17–20; fn2 and fn16 left as they were), and the colophon. 29 VERIFIED: Shibbolei HaLeket 218, Shemos 1:14, 12:42, Devarim 28:34, 32:13, Shir 8:5, SA OC 171:1, 552:6, YD 102:1, Berachos 50b, Taanis 24b, Pesachim 39a/109b/116a, Mishnah Pesachim 2:6, Rashbam and Rashi 116a, Tosafos Yom Tov and Melechet Shlomo on Pesachim 10:3, Sotah 11b, Mishnah Beitzah 1:1, Beitzah 2b/3b, Niddah 17a, Chacham Tzvi 119. Ten are UNCERTAIN or not located: Machzor Bnei Romi, Livorno, the Algerian Haggadah and Tashbetz for the custom, the Lonzano and Birkei Yosef, Tzemach David, Maharil Diskin, the Mordechai, the Rav Elyashiv source and "שולי צח", the Kesubos reference, and the Chacham Tzvi on kitniyos. Transcript: the bilingual Sofer-style AUDIO-2026-03-22-10-49-31.txt was taken as authoritative over the Plaud summary, which was the source of שואל ציון, "rinse", סנהדרין, the 17th/15th centuries and Niddah 37. Hebrew date 4 Nisan 5786 is computed. Modified: final MM/2026-03-22 — The Significance of the Seder — Ground Brick in חרוסת, the Algerian מרור, and a שאלה in ירושלים.html (original backed up at ~/tmpbuild/bf_2026-03-22/finalMM-original.html).

---

## 2026-04-12 — The Customs of Mourning During ספירת העומר — Rabbi Akiva's Students, the Crusades, and the Thirty-Three Days

- **fn1 (Yevamos 62b)** — **VERIFIED** (12,000 pairs; "מגבת עד אנטיפרס"; "מפני שלא נהגו כבוד זה לזה"; "תנא, כולם מתו מפסח ועד עצרת"; "אמר רב נחמן: אסכרה"; the five names). **CORRECTED** (note wording): "מגבת ועד" → מגבת עד; period quoted as the Gemara has it; the variant עד פרוס העצרת marked as not in our printed text (see fn16).
- **fn2 (Berachos 8a)** — **CORRECTED**: the 903 kinds of death are an anonymous baraita ("תניא נמי הכי"), not "תניא היה רבי מאיר אומר". **VERIFIED** the similes (כחיזרא בגבבא דעמרא; כמשחל בניתא מחלבא), now quoted.
- **fn3 (Tehillim 68:21)** — **VERIFIED** (למות תוצאות). The note already flagged that the Rav said Mishlei.
- **fn5 (Rif/Rambam/Rosh silent)** — **CORRECTED** (detail): the Rambam's laws of counting are in Temidin uMusafin 7:22 (**VERIFIED**, no mention of mourning), not "Hilchos Tefillah u'Nesias Kapayim". The silence of the Rif and Rosh is **UNCERTAIN** (not checked).
- **fn6 (Rav Natronai Gaon)** — **UNCERTAIN**: Tur and Beis Yosef OC 493 (**VERIFIED**) say "וכזה הורו הגאונים" without naming him; the responsum was not located.
- **fn7 (Taz OC 493)** — **VERIFIED**: s"k 2, "מחמת גזרת תתנ״ו שהיתה באשכנז בין פסח לעצר׳".
- **fn8, fn9 (Shum; Anonymous of Mainz)** — **UNCERTAIN**: historical, not on Sefaria.
- **fn10 (Av HaRachamim)** — **CORRECTED** (body + note): the exception is Shabbos Mevarchim, not Rosh Chodesh. **VERIFIED** Rema OC 284:7: not said "כשמברכין … מלבד בימי הספירה", "והולכין בכל זה אחר המנהג". "Verify in Mishnah Berurah" removed.
- **fn11 (Rabbeinu Yerucham, שעורה/סערה)** — **UNCERTAIN**: not located; not in Beis Yosef 493 (which cites him for the Geonim on marriage and Rav Hai on work).
- **fn12 (Mishnah RH 1:2)** — **VERIFIED** ("בארבעה פרקים העולם נדון, בפסח על התבואה").
- **fn13 (Ramban, Vayikra 23:36)** — **CORRECTED** (quotation): "כל מה שבין פסח לעצרת הוא כחול המועד" was a paraphrase; **VERIFIED** "והימים הספורים בינתים כחולו של מועד".
- **fn14 (Tosefta Shabbos 7)** — **VERIFIED** (Sefaria ch. 7): "המספק והמטפח והמרקד לשלהבת הרי זה מדרכי האמורי".
- **fn15 (Bechoros)** — **CORRECTED**: the quoted formula "כל היכא דתני 'פרוס' — חמיסר יומי" is not in the Gemara. **VERIFIED** Mishnah 57b (בפרס הפסח, בפרס העצרת, בפרס החג) and 58a: R' Yosei b. R' Yehudah "אין פרס פחות מחמשה עשר יום"; R' Abahu פרוס = פלגא of the 30 days. "= ל"ג בעומר precisely" corrected: fifteen back from Shavuos leaves 34 days (hence the Mechaber's ל"ד בבוקר). Short citation now 57b–58a.
- **fn16 ("the ערוך adopts this version")** — **CORRECTED** (body + note): the primary transcript has the **שלחן ערוך**; the lexicon-Aruch note was built on the summary's garble and is **UNCERTAIN**/removed. **VERIFIED** Beis Yosef OC 493, from a Midrash: "שמתו מפסח עד פרוס העצרת והוא ט"ו יום קודם העצרת"; also its 33-day count (49 less 7 Pesach, 7 Shabbos, 2 RC).
- **fn17 (SA/Rema OC 493)** — **CORRECTED**: the Rema does not permit switching year to year or attending others' weddings; he says (493:3) "שאין לנהוג היתר בשתיהן" and one city should not mix customs (לא תתגודדו) (**VERIFIED**). Switching and guests are Reb Moshe's (primary transcript); Igros Moshe **UNCERTAIN** (not on Sefaria). Mechaber detail: weddings until Lag BaOmer, haircuts until "יום ל"ד בבוקר" (**VERIFIED**); "לארס ולקדש שפיר דמי", "מי שקפץ וכנס אין עונשין אותו" (**VERIFIED** 493:1).
- **fn18 (Chasam Sofer OC 142)** — **UNCERTAIN** (Chasam Sofer responsa not reachable on Sefaria).
- **fn19 ("ביצ'ער קודנער")** — **CORRECTED** (heading, body, note): a mis-hearing of Rav Yitzchak Hutner (Chaim Berlin), per the primary transcript. Source **UNCERTAIN**.
- **fn20, fn21 (Igros Moshe; Shevet HaLevi)** — **UNCERTAIN** (not on Sefaria).
- **fn22 (Kovetz Halachos)** — **CORRECTED** (note): "Rabbi Daniel Kleinman … has published multiple volumes" removed; compiler given as the Rav named him; **UNCERTAIN**.
- **fn23 (Mishneh Sachir / Teichtal)** — **CORRECTED** (body ×2 + note): the Rav cited the Maharshag, R' Shimon Greenfeld of Semihaly (primary); the Teichtal attribution came from the summary's "שמחה יערוף". Source **UNCERTAIN** (not on Sefaria).
- **fn24 (Leket Yosher)** — **UNCERTAIN** (not on Sefaria).
- **Other (non-Sefaria) corrections in HTML:** switching/guest rulings and "the רמ״א flags one concern" → Reb Moshe / a participant (Plaud "Rameish/Ramoisha"); Maharam of Rothenburg restored by name, "and we regret it" removed; Reb Meshulam Igra "ראש תלמוד תורה" → the Tismenitzer; "I believe the מגן אברהם" → Reb Meshulam Igra or the Chasam Sofer; "שלשת ימי הגבלה" (×2) → בין המצרים; "the ראשונים' second variant" → the first (פרוס); XVII "week of ל״ג בעומר" → this week, before Rosh Chodesh Iyar; dedication "Shulman family לזכר their Zayde" (summary) → Reb Yanky לעילוי נשמת Reb Yona Ber ben Reb Yitzchak (primary); "at the הגדה" → Shabbos HaGadol; colophon notes the Sefaria check.
- **Total:** about 37 text replacements in the final-MM HTML (about 22 body, about 14 in notes, 1 colophon), with notes 15, 16, 19 and 23 rewritten. 20 VERIFIED (Yevamos 62b; Berachos 8a; Tehillim 68:21; Rambam Temidin uMusafin 7:22; Tur OC 493; Beis Yosef OC 493 (twice: פרוס and the 33 days); Taz 493:2; SA OC 493:1, 493:2, 493:3; Rema 284:7; Mishnah RH 1:2; Ramban Vayikra 23:36; Tosefta Shabbos 7; Bechoros 57b/58a). About 14 UNCERTAIN or not located (Rav Natronai's responsum, Rabbeinu Yerucham, Maharam, Chasam Sofer OC 142, Igros Moshe ×2, Shevet HaLevi, Minchas Yitzchak, Rav Hutner, Kovetz Halachos, Maharshag, Leket Yosher, Rashba on נשים זקנות, Biur HaGra/Magen Avraham, Rav Sherira). Transcript: the bilingual Sofer-style AUDIO-2026-04-12-10-52-57.txt (part 1, the Yevamos story; file is mojibake UTF-8-as-cp1252, decoded cleanly) and AUDIO-2026-04-12-10-53-20.txt (part 2, the body) are one shiur and both are authoritative over the Plaud transcripts and summaries. The summaries were the source of "Shulman", "ערוך" and "שמחה יערוף/משנה שכיר"; the Plaud transcript gave "Rameish/Ramoisha" and "B'itcho Kuttner". The Hebrew date 25 Nissan 5786 is computed. Modified: final MM/2026-04-12 — The Customs of Mourning During ספירת העומר.html (original backed up at ~/tmpbuild/bf_2026-04-12/orig_en.html).

---

## 2026-04-19 — The רוקח, ברכו, and ורחם

- **fn1 (Tur OC 232; "מדרש" that בית דין של מעלה receives "מלכות")** — **CORRECTED**: Tur 232 is on מנחה; **VERIFIED** Tur OC 237 (סדר תפלת ערבית אומר והוא רחום … ויש אומרים לפי שנהגו ללקות ערבית … ובמלקות מתכפר להם). Body: "מלכות" → מלקות received in shul (primary); "some אחרונים" call it a mistake for double מלקות in גהינום (**UNCERTAIN**, not located). Added four daily recitations and 13 words × 3 = 39 (Beis Yosef 237 **VERIFIED**; Tehillim 78:38 **VERIFIED**, 13 words counting maqaf pairs).
- **fn2 (זרע קודש, Ropshitz)** — **CORRECTED** (body ×3 + note): primary has "according to the זוהר הקדוש" ("Zerach Kodesh" is the Plaud transcript). Zohar passage **UNCERTAIN** (not located).
- **fn3 (Abudraham: missing nighttime קרבן)** — **CORRECTED**: **VERIFIED** Tur 237 (לפי שבשחרית ומנחה יש תמידין שמכפרין) and Beis Yosef 237 quoting the Kol Bo; the Rav attributed it to the Beis Yosef. Abudraham retained only for the ancient Sefardi Friday-night custom (**UNCERTAIN**, not fetched). "Daily sins" reason as the Rav's report of the Beis Yosef (**UNCERTAIN** in that form).
- **fn4 (שער הכוונות; "שם יוד כא ואו כא"; הוי״ה "spelled out" = 26)** — **CORRECTED** (body + list + note): primary: after והוא רחום comes ה' הושיעה המלך יעננו ביום קראנו (Tehillim 20:10 **VERIFIED**), initials יב״ק = 112 = אדנות 65 + הוי״ה 26 + אהי״ה 21. Shaar HaKavanos not in recording; removed.
- **fn5 (Shemos 35:3; Sanhedrin 65b)** — **VERIFIED** both (65b: Turnus Rufus's father's grave אין מעלה עשן בשבת). Added Rema OC 293:3 **VERIFIED** (ונוהגים לומר והוא רחום וברכו באריכות נועם כדי להוסיף מחול על הקודש, Or Zarua). Body: Friday night/Motzaei Shabbos conflation fixed — "נוסח ספרד do recite it Friday night" → ancient Sefardi custom per Abudraham, "I guess they don't today"; the "knob"/extra minute for the רשעים and תוספת שבת belong to drawing it out on מוצאי שבת, not to omitting it Friday night; Yom Kippur night added.
- **fn6 (Noam Megadim)** — **UNCERTAIN** (not on Sefaria); question reworded to what is audible; 72-minute exchange noted.
- **fn7 (Matteh Moshe)** — **UNCERTAIN** (not on Sefaria). Body: angel "החייל" → a חיה (primary); Rav's aside on lost Midrashim restored.
- **fn8 (Megillah 23b; Berachos 21b; SA OC 55)** — **VERIFIED** Megillah 23b (כל דבר שבקדושה לא יהא פחות מעשרה; ונקדשתי). Berachos 21b, SA 55 not fetched.
- **fn9 (MB 57:2; 54:13)** — **CORRECTED**: **VERIFIED** Mishnah Berurah 236:1 (after ברכו at Maariv not to speak … ובעו״ה הרבה אנשים נכשלין בזה). "איסור גמור" / "Rabbeinu Bachya on Terumah" **UNCERTAIN**.
- **fn10 (Mishnah Berachos 2:1)** — **CORRECTED** (body): body quotation "היה קורא בתורה והגיע זמן קריאת שמע, פוסק" is not the Mishnah; **VERIFIED** text היה קורא בתורה והגיע זמן המקרא, אם כוון לבו יצא … (greeting rules); "one even interrupts Torah study" moral removed.
- **fn11 (Bach OC 232; cf. 47)** — **CORRECTED** (body + note): primary: Barchu precedes אהבה רבה (not יוצר) which serves as ברכת התורה; at night אהבת עולם; aliyah parallel restored. **VERIFIED** SA OC 47:7 (ברכת אהבת עולם פוטרת ברכת התורה, if he learns immediately). Bach **UNCERTAIN** (not retrievable).
- **fn12 (Chida from Rav Hai Gaon; מורה באצבע; קשר גודל)** — **CORRECTED** (body + note): primary: ברכי יוסף, בדוק ומנוסה, whoever is מאריך in ברכו on מוצאי שבת has a successful week (draft: "answering ברכו … on weeknights"); Moreh Be'etzba/Kesher Gudal not in recording, removed. Birkei Yosef **UNCERTAIN** (fetch failed). Section moved into the Shabbos section (renumbered fn7).
- **fn13 (Rokeach)** — Body **CORRECTED**: "רוקח (ר-י-ק-ח) = 308" → רקח (ר-ק-ח) = 308 (רוקח = 314); "שלחן ערוך constantly cites" → בית יוסף; kitniyos "Latin cinnamomum" (Plaud hallucination) removed; "three steps before שמע ישראל" → before שמונה עשרה — **VERIFIED** SA OC 95:1 gloss (ילך לפניו ג׳ פסיעות … (רוקח)). Rokeach on kitniyos / "1170s" **UNCERTAIN** (conflicts with c. 1176 birth).
- **fn14 (R' Yehuda HaChassid)** — biographical, not checked. Body: "and his son-in-law" (Rav addressing a participant) removed; "roughly 1150–1250" replaced by the Rav's "look it up."
- **fn15 (Shaar HaGilgulim)** — **CORRECTED** (note): the Rav did not name the work; location **UNCERTAIN**. Body: "ספר הגלגולים" removed; Ramban as רבי of the רשב״א and negaim analysis restored.
- **fn16 (Maaseh Nissim)** — **UNCERTAIN** (not on Sefaria). Body **CORRECTED**: "תלמיד of the מהר״ל" → learned under R' Eliyahu Baal Shem, a talmid of the Maharal; name "יוסף הלוי מנתפח" → יפתח יוסף יוזפא הלוי מנצפ״ך; "ליקוטי שושנים" → לקט יושר; Rav first saw the story in R' Chaim Vital.
- **fn17 (Kabbalah maasis)** — added Tehillim 119:70 **VERIFIED** (טפש כחלב לבם). צדיק גוזר not checked.
- **fn18 (Sanhedrin 95a; Bereishis Rabbah on Chayei Sarah)** — **VERIFIED** Sanhedrin 95a (שלשה קפצה להם הארץ: אליעזר … יעקב … אבישי); Rashi Bereishis 28:17 **VERIFIED** (וקפצה לו הארץ); Bereishis Rabbah 59:11 does not have the phrase — **CORRECTED** (removed). Body: "סרוחים בסיני … animals carrying everything" → משארתם צררת בשמלתם carried on their shoulders though they had animals — Rashi Shemos 12:34 **VERIFIED** (אע״פ שבהמות הרבה הוליכו עמהם, מחבבים היו את המצוה); "he calls it in his ספרים a קפיצת הדרך" removed.
- **fn19 (Rokeach's tragedy)** — **UNCERTAIN** (not checked). Body: "began writing his חידושים על התורה" (sentence breaks off in recording) removed; 1196 added; Crusade question as the Rav's view.
- **Other (non-Sefaria) corrections in HTML:** lead "ר' יום טוב קמנצקי" + invented "לימוד this evening" → Rav Binyamin Kamenetzky (son of Rav Yaakov; Yeshiva of South Shore); dedication לע״נ אביגדור שלמה בן פנחס added; "ורחם" → והוא רחום throughout incl. h1/<title> (filename unchanged); section XIV: "gates of גן עדן open only after מעריב … next time you daven מעריב" → the Rokeach in the name of Rav Hai Gaon drew out והוא רחום aloud on מוצאי שבת; גהינום opens only after it; restored Bnei Yissaschar remark, "Amen" at kiddush, Ramban's inner circle, R' Shayale Kerestir saying, R' Yaakov Hillel, Brisk remark; סיכום rewritten; colophon notes the Sefaria check.
- **Total:** final-MM English body rewritten section by section (all 14 sections + סיכום) and all 19 notes rewritten; 7 citation locations corrected (Tur 232→237, MB 57/54→236:1, Shaar HaKavanos→Tehillim 20:10, Zera Kodesh→Zohar, Abudraham→Tur/BY 237, Bereishis Rabbah removed, Shaar HaGilgulim removed). 17 VERIFIED (Tur OC 237, Beis Yosef OC 237, Tehillim 78:38 / 20:10 / 119:70, Shemos 35:3, Sanhedrin 65b / 95a, Rema OC 293:3, Megillah 23b, MB 236:1, Mishnah Berachos 2:1, SA OC 47:7 / 95:1, Rashi Bereishis 28:17, Rashi Shemos 12:34); ~14 UNCERTAIN/not located (Zohar double fire, Noam Megadim, Matteh Moshe, Birkei Yosef, Bach, Abudraham, R' Chaim Vital's version and שימושא דשדי, Maaseh Nissim, Rokeach on kitniyos / matzos / long והוא רחום, Bnei Yissaschar, Rabbeinu Bachya, 1196 account). Transcript: bilingual AUDIO-2026-04-19-12-31-41.txt authoritative; the draft follows AUDIO-…-Summary.txt (source of יום טוב קמנצקי, the limud, מלכות, זרע קודש, יוד כא ואו כא, weeknight segulah); Plaud transcript source of "cinnamomum" and "three steps before Shema". Hebrew date 2 Iyar 5786 is computed. Modified: final MM/2026-04-19 — The רוקח, ברכו, and ורחם.html (original backed up at ~/tmpbuild/bf_2026-04-19/finalMM-original.html)

---

## 2026-11-29 — הדלקת נרות חנוכה on ערב שבת — The Terumas HaDeshen, the Taz, and the Arrow Still in Flight

- **fn1 (dedication; names)** — **UNCERTAIN**: not a Sefaria matter. The names and the yahrzeit should be confirmed with the sponsors.
- **fn2 (Yud-Tes Kislev; "KMH")** — **UNCERTAIN**: not a Sefaria matter.
- **fn3 (calendar)** — **VERIFIED** (pyluach): 29 Nov = 19 Kislev 5787; Fri 4 Dec = 24 Kislev; Fri 11 Dec = 1 Teves.
- **fn4 (Shabbos 22b–23a; SA 675:1)** — **VERIFIED**: the question and Rava's proofs are on 22b, the עששית on 22b–23a, and "מדקא מברכינן … שמע מינה הדלקה עושה מצוה" on 23a. SA 675:1 "הדלקה עושה מצוה ולא הנחה".
- **fn5 (Shabbos 21b; SA 672:1–2)** — **VERIFIED** (se'if detail): 672:1 "עם סוף שקיעתה" (and plag for one who is busy). The half hour is 672:2, "שהוא כמו חצי שעה". "Half an hour after tzeis" is MB 679:2.
- **fn6 (cross-reference to 26 Nov)** — **VERIFIED**: 26 Nov notes 52–53. Not a Sefaria matter.
- **fn7 (Shabbos 21a–b; SA 673:2)** — **CORRECTED** (detail): on 21a Rava says Rav Huna holds "כבתה זקוק לה". "כבתה אין זקוק לה" is Rav's, on 21b. There the Gemara answers "דאי לא אדליק מדליק / ואי נמי לשיעורה". Expanded note fixed.
- **fn8 (Lakewood / Rav Aharon Kotler)** — **UNCERTAIN**: oral. SA 672:1 **VERIFIED**.
- **fn9 (SA 679:1; MB 679)** — **VERIFIED** (partly): SA 679:1, with the Rema "ומברך עליהם … [ת"ה סי' ק"ב]". MB 679:2 has the oil until half an hour after tzeis and "נכון לכתחלה שיתפלל מנחה תחלה". The reason for Minchah first not checked.
- **fn10 (SA 673:2, Erev Shabbos)** — **VERIFIED**: explicit, "ואפילו כבתה בערב שבת קודם קבלת שבת … אינו זקוק לה".
- **fn11 (Terumas HaDeshen)** — **CORRECTED** (location): the source is TH I:102 (101 is about an אכסנאי). He brings the early berachah ("אע"ג דאכתי ליכא מצוה … חשיבא הכשר מצוה"), a proof from Rav, and kibbud av. Pidyon haben is in I:269. Short and expanded notes fixed.
- **fn12 (R' Yisrael Isserlein; 354)** — **VERIFIED** (partly): TH Part I ends at 354; Vayikra 6:3. Biography **UNCERTAIN**.
- **fn13 (Schöndlein)** — **UNCERTAIN**: biographical; the Rav's words kept.
- **fn14 (the Taz's cities, age)** — **UNCERTAIN**: biographical. The usual list is Potylicz, Posen, Ostroh, Lemberg (d. 1667, about 81). The existing body bracket is kept.
- **fn15 (Taz OC 673)** — **VERIFIED** (location supplied): s.k. 9. "ולא נתיישבו לי דברים אלו"; Maharshal "דזקוק להדליק שנית בע"ש ולא כמהרי"א"; "יחזור וידליק בלא ברכה דהרי כבר בירך בהיתר". Short citation now s.k. 9.
- **fn16 (Rema 673:2; MB 673)** — **CORRECTED** (wording + body): the Rema reads "ואם רוצה להחמיר על עצמו ולחזור ולהדליקה אין לברך עליה". MB 673:26 cites the Taz. MB 673:27 writes "והאחרונים כתבו דראוי להחמיר לחזור ולהדליקה בכל ענין ובפרט אם נכבה בע"ש", which is a proper stringency, not a flat ruling against the SA. Body bracket updated.
- **fn17 (SA 676:1)** — **VERIFIED**: "ואם לא בירך זמן בליל ראשון מברך בליל שני או כשיזכור".
- **fn18 (Shabbos 23a, מלא תסור)** — **VERIFIED**.
- **fn19 (MB 679, plag)** — **VERIFIED** (partly): MB 679:2 "ודוקא אחר פלג המנחה". The Rav's line **UNCERTAIN**.
- **fn20 (congregant's question)** — **UNCERTAIN**: Plaud only.
- **fn21 (ma'aseh/kiyum)** — **UNCERTAIN**: the framing is the Rav's. The Taz's stated reason is "כבר בירך בהיתר".
- **fn22 (Bamidbar 18:16; SA YD 305:11)** — **CORRECTED** (detail): SA says "אין פודין אותו בשבת … אלא ימתין עד יום א'". The reason "like a sale" is TH I:269, and the Rema there is about Chol HaMoed. Expanded note fixed.
- **fn23 (kinyan taking effect later)** — **UNCERTAIN**: no source given. Cf. Taz YD 305:13, "יהא בני פדוי לאחר ל'".
- **fn24 (Taz and Maharshal on pidyon)** — **CORRECTED** (attribution + body): Taz YD 305 s.k. 13 cites the Maharshal (Teshuvos 17), "יפדה ביום ו' … ויחול לאחר ל' יום", but concludes "ונוהגין העולם כדברי ת"ה". Applying the Taz's Chanukah ruling to pidyon is the Rav's step. Bracket added in the body.
- **fn25 (TH on pidyon; Rema YD 305:11)** — **CORRECTED** (location + body): the source is TH I:269. He brings "יש לדמות לנר חנוכה בע"ש" and rejects it: "ואע"ג דליכא השתא מצוה … אלא התם דלא אפשר בענין אחר". The Rema does not cite him; the Taz YD 305:13 does. Bracket added in the body.
- **fn26 (Pesachim 7b)** — **CORRECTED** (wording + body): the text is "כל המצות מברך עליהן עובר לעשייתן" (no כולן). The Rav said "סמוך לעשייתן", so a bracket is added.
- **fn27 (Berachos 35a)** — **VERIFIED**.
- **fn28 (no second berachah; Pri Megadim)** — **CORRECTED** (attribution + body): the ruling and the reason "כבר בירך בהיתר" are the Taz's (OC 673:9), cited in MB 673:26. The Pri Megadim (MB 673:27) is cited for "מותר לומר לחבירו שידליקם". Bracket added in the body.
- **fn29 (Shemos 22:5)** — **VERIFIED**.
- **fn30 (BK 22a)** — **CORRECTED** (detail): 22a **VERIFIED**. The claim that the Gemara asks whether R' Yochanan also holds ממונו was not found on 22a–23a and has been removed.
- **fn31 (Shemos 21:28–36)** — **VERIFIED**.
- **fn32 (Nimukei Yosef, Shabbos candles)** — **VERIFIED** (location supplied): NY BK 10a (Rif pages), "היכי שרינן עם חשיכה להדליק את הנרות והדלקתה הולכת ונגמרת בשבת". The answer is "כזורק החץ … באותה שעה נעשה הכל … ולא חשבינן ליה מעשה דמכאן ולהבא". Short citation updated.
- **fn33 (NY, one who lit and died)** — **VERIFIED** (location supplied): same place, "אילו מת … משתלם ניזק מאחריות נכסים דידיה … כמאן דאדליק מעיקרא משעת פשיעה". It speaks of his estate, not "heirs". Short citation updated.
- **fn34 (Rav Mordechai Stern's sefer)** — **UNCERTAIN**.
- **fn35 (Shabbos 23b; Rambam 4:14)** — **VERIFIED**.
- **fn36 (Plaud line)** — **UNCERTAIN**.
- **fn37 (SA 342:1; Rav Frank)** — **VERIFIED** (partly): 342:1 "והוא שיהא שם דבר מצוה או דוחק". Asking another after one accepted Shabbos is MB 673:27 (Pri Megadim). Rav Frank **UNCERTAIN**: Mikraei Kodesh is not on Sefaria.
- **fn38 (Kiddushin 41b)** — **VERIFIED**: BM 71b adds נמי. מעשה קוף **UNCERTAIN**.
- **fn39 (Menorah comparison)** — **UNCERTAIN**: Plaud only. Shemos 27:20 **VERIFIED**.
- **Total:** 39 footnotes.
  - 19 VERIFIED (fully or partly): fn3, 4, 5, 6, 9, 10, 12, 15, 17, 18, 19, 27, 29, 31, 32, 33, 35, 37, 38.
  - 9 CORRECTED:
    - fn7 21a is Rav Huna's view, 21b is Rav's
    - fn11 TH I:102
    - fn16 Rema wording; MB 673:27 "ראוי להחמיר" (body bracket)
    - fn22 SA YD 305:11 "ימתין עד יום א'"
    - fn24 Taz YD 305:13 follows TH; Maharshal Teshuvos 17 (body bracket)
    - fn25 TH I:269, "התם דלא אפשר בענין אחר" (body bracket)
    - fn26 Pesachim 7b wording (body bracket)
    - fn28 no-berachah is the Taz's own, not the Pri Megadim's (body bracket)
    - fn30 removed an unconfirmed claim
  - 11 UNCERTAIN/not checkable: fn1, 2, 8, 13, 14, 20, 21, 23, 34, 36, 39.
  - Not on Sefaria: Mikraei Kodesh (Rav Tzvi Pesach Frank), Maharshal's Teshuvos and Kitzur Dinim (cited only via the Taz).
  - Body text changed: 5 bracketed clarifications (fn24, 25, 26, 28 new; fn16 bracket rewritten). The Rav's words are kept.
  - Short citations updated: fn11, 15, 16, 24, 25, 26, 28, 32, 33.
  - Modified: final MM/2026-11-29 — הדלקת נרות חנוכה on ערב שבת — The Terumas HaDeshen, the Taz, and the Arrow Still in Flight.html (backup at ~/tmpbuild/wk1129/en-pre-sefaria.html).

---

## 2026-12-06 — נר איש וביתו: חובת הבית or חובת גברא? — The Rambam, the Ran, the Bach, and a Home That Becomes a Mikdash

- **fn1 (calendar)** — **VERIFIED** (arithmetic from 29 Nov = 19 Kislev 5787): 6 Dec 2026 = 26 Kislev, second day of Chanukah; third light tonight.
- **fn2 (mazel tov; Rav Tzvi / "Kvi", Avi, Rav Yosi)** — **UNCERTAIN**: not a Sefaria matter.
- **fn3 (Rabbi Zeira)** — **CORRECTED** (location): the Rav said "דף כ"א"; it is Shabbos 23a, "בתר דנסיבי איתתא … דקא מדלקי עלי בגו ביתאי". Short citation fixed; body keeps the Rav's words with a bracket "[the passage is on 23a]". Body brackets also added for fn34 ("[in fact 6b]") and fn39 ("[Hilchos Bi'as HaMikdash 9:7]").
- **fn4 (SA OC 677:1–3)** — **VERIFIED**: 677:1 "צריך לתת פרוטה לבעל הבית להשתתף עמו"; 677:3 "שמדליקין עליו בתוך ביתו … אם הוא במקום שאין בו ישראל מדליק בברכות"; Rema allows stringency with a berachah. Time-zone poskim not named by the Rav; none cited.
- **fn5 (Shabbos 21b–23b)** — **VERIFIED**.
- **fn6 (Shabbos 21b; Rema 671:2)** — **VERIFIED**: "מצות חנוכה נר איש וביתו. והמהדרין נר לכל אחד ואחד"; Rema "וי"א דכל אחד מבני הבית ידליק … וכן המנהג פשוט" (citing the Rambam).
- **fn7 (mezuzah; BM 101b)** — **VERIFIED**: "מזוזה חובת הדר היא" (Rav Mesharshya).
- **fn8 (names: Natan/Nachman, Shie, Avi Lief)** — **UNCERTAIN**: not a Sefaria matter.
- **fn9 (Rambam Chanukah 4:1, 4:11)** — **VERIFIED**: "מצותה שיהיה כל בית ובית מדליק נר אחד בין שהיו אנשי הבית מרובין"; 4:11 "אורח שמדליקין עליו בתוך ביתו אינו צריך להדליק".
- **fn10 (Chasam Sofer, Shabbos 21b)** — **VERIFIED**: Chiddushei Chasam Sofer Shabbos 21b, para. "והמהדרין": "אין כבודה לצאת בחוץ בר"ה לעתותי ערב ולהדליק בין האנשים"; "אין מן החסידות שתחמיר על עצמה". "כל כבודה בת מלך פנימה" (Tehillim 45:14) is the Rav's gloss, not in the Chasam Sofer.
- **fn11 (Rashi Bereishis 34:1)** — **VERIFIED**: "שאף היא יצאנית היתה"; "מלמד שהיתה" is the Rav's paraphrase.
- **fn12 (Bnei Brak / Ramat Gan library)** — **UNCERTAIN**: biographical.
- **fn13 (Dinah Midrash)** — **VERIFIED** (identification is the editor's): Pirkei d'Rabbi Eliezer 38:1, "הביא נערות משחקות חוצה לו מתופפות … ויצאה דינה לראות". The violin is not in the Midrash; noted.
- **fn14 (Serach bas Asher)** — **UNCERTAIN**: Sefer HaYashar not checked.
- **fn15 ("universal village")** — **UNCERTAIN**: editor's context (McLuhan).
- **fn16 (Ran on Rif Shabbos 10a)** — **VERIFIED**: "אורח אע"פ שאין לו בית … דלא תימא דין נר חנוכה כדין מזוזה"; Shabbos 23a "אמר רב ששת: אכסנאי חייב בנר חנוכה".
- **fn17 (Biur Halachah on the Rambam "like mezuzah")** — **UNCERTAIN**: Biur Halachah 677 checked; no mezuzah comparison or "אין לו בית" discussion found. Left open, not fabricated.
- **fn18 (Lebanon clip)** — **UNCERTAIN**.
- **fn19 (Rav Shlomo Zalman Auerbach, soldiers; Shabbos 23a הרואה)** — **UNCERTAIN** for RSZA (not on Sefaria, no location given); Shabbos 23a "הרואה נר של חנוכה צריך לברך"; "יום ראשון הרואה מברך שתים ומדליק מברך שלש" **VERIFIED**.
- **fn20 (Tosafos Sukkah 46a)** — **VERIFIED**: Tosafos 46a:8, "משום חביבות הנס וגם משום שיש כמה בני אדם שאין להם בתים". Noted that Tosafos joins the reasons with "וגם"; "two teirutzim" is the Rav's reading.
- **fn21 (Rambam 4:12; Maggid Mishneh)** — **VERIFIED**: "מצוה חביבה היא עד מאד … שואל או מוכר כסותו"; MM "שאפילו עני שבישראל לא יפחות מד' כוסות". "Yesterday" **UNCERTAIN**.
- **fn22 (SA 677; Biur Halachah "במקום שאוכל")** — **VERIFIED**: "אם הולך הוא וכל אנשי ביתו לבית אביו או חמיו בקביעות".
- **fn23 (listener's chiddush; Chasam Sofer 23a)** — **UNCERTAIN**: wording reconstructed; Chasam Sofer 23a para. 3 "משום חבוב הנס" located (editor's cross-reference).
- **fn24 (Bach/Taz; "מורי חמי")** — **UNCERTAIN**: exact formula not checked; Taz commonly writes "מו"ח ז"ל".
- **fn25 (Bach OC 676)** — **VERIFIED**: "מידי ברכת שהחיינו לא נפטר"; "המוטל על ממונו" vs "בחיוב על גופו". Noted that the Bach's distinction concerns the berachah, and the Rav's "two dinim of lighting" is a lomdish extension.
- **fn26 (Magen Avraham 676:2; MB 676:6–7)** — **VERIFIED**: MA quotes the Bach "דאשתו אינה פוטרת גופו אלא ביתו" and rejects it ("ול"נ פשוט"), proving from R' Zeira; MB 676:7 "אינו צריך לברך ברכת שהחיינו"; 676:6 "ספק ברכות להקל".
- **fn27 (time-zone conclusion)** — **UNCERTAIN**: the Rav's own reasoning; no posek cited.
- **fn28 (no berachah; ceiling)** — **UNCERTAIN**: see fn19.
- **fn29 (Chabad question)** — **UNCERTAIN**.
- **fn30 (RSZA derush)** — **UNCERTAIN**: source not given.
- **fn31 (Rashi Bamidbar 8:2)** — **VERIFIED**: "חלשה אז דעתו"; "חייך שלך גדולה משלהם שאתה מדליק ומטיב את הנרות".
- **fn32 (Ramban Bamidbar 8:2)** — **VERIFIED**: "חנוכת בני חשמונאי"; "אבל הנרות לעולם אל מול פני המנורה יאירו"; "שהיא נוהגת אף לאחר החורבן בגלותנו".
- **fn33 (Yanky Klouis / Klausov)** — **UNCERTAIN**.
- **fn34 (Berachos 6b)** — **CORRECTED** (location): the Rav said 6a; "כל אדם שיש בו יראת שמים דבריו נשמעין" is on 6b (R' Chelbo in the name of Rav Huna). "דברים היוצאים מן הלב" not Chazal; **UNCERTAIN** origin (R' Moshe ibn Ezra / Sefer HaYashar).
- **fn35 (Pesachim 96a)** — **VERIFIED**: "שלשה מזבחות היו שם: על המשקוף ועל שתי המזוזות" (Rav Yosef). The Rav's צ"ו correct.
- **fn36 (Biur Halachah 677 "ולהדליק בפ"ע")** — **VERIFIED** (partly): "ויהדר לשמוע הברכות ממי שחייב להדליק".
- **fn37 (SA 671:7 and Rema)** — **VERIFIED**: "ואין אדם יוצא בנרות של בית הכנסת … וצריך לחזור ולהדליק בביתו" (Rivash 111).
- **fn38 (husband home after wife lit)** — **UNCERTAIN**: open question; MB 676:7 and Rema 677:3 cross-references **VERIFIED**.
- **fn39 (Rambam Bi'as HaMikdash 9:7)** — **CORRECTED** (location): the Rav said "Hilchos Avodas HaMikdash"; it is Hilchos Bi'as HaMikdash 9:7, "וכן הדלקת הנרות כשרה בזרים לפיכך אם הטיב הכהן את הנרות והוציאן לחוץ מותר לזר להדליקן". Rav Chaim's piece **UNCERTAIN** (not on Sefaria).
- **Total:** 39 footnotes.
  - 20 VERIFIED (fully or partly): fn1, 4, 5, 6, 7, 9, 10, 11, 13, 16, 20, 21, 22, 25, 26, 31, 32, 35, 36, 37.
  - 3 CORRECTED: fn3 (Shabbos 21 → 23a), fn34 (Berachos 6a → 6b), fn39 (Avodas → Bi'as HaMikdash 9:7).
  - 16 UNCERTAIN/not checkable: fn2, 8, 12, 14, 15, 17, 18, 19, 23, 24, 27, 28, 29, 30, 33, 38.
  - Not on Sefaria / not found: Rav Shlomo Zalman Auerbach (soldiers; derush), Chiddushei R' Chaim HaLevi, the Biur Halachah the Rav referred to on the Rambam and mezuzah.
  - Search API returned "Unsupported HTTP method"; all checks by text fetch (Ran located as "Ran on Shabbat 10a").
  - Post-review (Shiur Review, transcript-confirmed): 5 corrections applied to EN+HE — fn9 completed with the second clause of Rambam 4:11 ("אין לו בית … צריך להדליק במקום שנתארח בו ומשתתף עמהן בשמן", **VERIFIED** on Sefaria); fn20 explains the Rav's "Tosafos holds like the Ran" vs. the household reading of its second reason; body: Shehecheyanu "כללי" clause restored to the Rav (X), "over the breakfast" removed (I), "חמורות" [unclear] restored (XI).
  - Built with corrections integrated into the first draft (the Rav's words kept; corrections in the notes). Modified: final MM/2026-12-06 — נר איש וביתו, חובת הבית or חובת גברא — The Rambam, the Ran, the Bach, and a Home That Becomes a Mikdash.html, and its Hebrew twin.

---

## 2026-04-26 — ברכת המעריב ערבים

- **fn1 (Mishnah Berachos 1:4)** — **VERIFIED** (two before/one after by day; two and two at night).
- **fn2 (ברכות ט״ו ע״א)** — **CORRECTED** (body + note): primary has "ברכות דף י״א" (ט״ו is from the AUDIO summary); **VERIFIED** Berachos 11b (יוצר אור ובורא חושך, Yeshayahu 45:7; Rava: כדי להזכיר מדת יום בלילה ומדת לילה ביום).
- **fn3 (Talmidei Rabbeinu Yonah)** — **UNCERTAIN** (Sefaria fetch failed).
- **fn4 (Chullin 87a)** — **VERIFIED**: the min's argument ("He who formed mountains did not create wind") from Amos 4:13; Rebbi answers ה' אלקי צבאות שמו. Note added that the Rav named the Yeshayahu verse; body clarified.
- **fn5 (Shaarei Teshuvah 236; "רוב העולם מערבבים ערבים")** — **CORRECTED/VERIFIED**: Shaarei Teshuvah OC 236:2: "מעריב ערבים בחכמה פותח שערים בתבונה ובזה רבים שנו ומעריבים ערבים", quoting an earlier work in the Arizal's name; he could not find it in Kisvei HaArizal and notes Pri Etz Chaim has the customary order (צ"ע). Body now shows the Arizal's division; the Rav's "מערבבים" kept as his gloss. Note's biography corrected: R' Chaim Mordechai Margaliyos (d. 1818) was the brother (not son) of R' Ephraim Zalman, not 18th century.
- **fn6 (Tur OC 236)** — **VERIFIED**: נוסח אשכנז … אל חי וקיים תמיד ימלוך עלינו לעולם ועד; "וכתב אחי ה"ר יחיאל ז"ל ויותר נכון נוסח ספרד כי אין זה מעין חתימה סמוך לחתימה"; "וליישב המנהג היה אומר א"א ז"ל שאנו מתפללין ה' ימלוך לעולם ועד" and that והיה לעת ערב יהיה אור (Zechariah 14:7) be fulfilled — קצת מעין חתימה. Spelling "וקים" → "וקיים" throughout (6×).
- **fn7 (Kiddushin 33b; Rambam Hil. Talmud Torah 5)** — **CORRECTED** (body + note): Rambam not in the recording, removed; the question is the Chida's (hilchos kibbud av); **VERIFIED** Kiddushin 33b (R' Yehoshua b. Levi) and SA YD 240:7 (אם האב תלמיד בנו כל אחד עומד מפני חבירו) with Rema "וכן עשה מהר"ם עם אביו" (= the participants' "Maharam").
- **fn8 (Chida, Rosh standing for R' Yechiel; "likely שם הגדולים; verify")** — **UNCERTAIN** (not located); note-academic reworded to what is audible.
- **fn9 (Mishnah Gittin 4:6; Gittin 45a)** — **VERIFIED**. Body: "the government would not have permitted" (Plaud mis-hearing) removed; Gaza "five hundred and six days" → "some five or six hundred days (not for ransom there)".
- **fn10 (Rindfleisch, "כ״ב ניסן … April 20 of this year")** — **CORRECTED** (body + note): primary "ז' אייר"; computed 20 April 1298 (Julian) = 7 Iyar 5058; shiur on 9 Iyar 5786. "V. Stollberg-Rilinger" and "Der Rintfleisch-Aufstand" (unverifiable) removed. Historical, not Sefaria.
- **fn11 (Tur YD hilchos aveilus; OC 539)** — **VERIFIED** Tur YD 380 (the Rav: סימן ש"פ): the Rosh, "ואני התרתי בביתי להלוות לעכו"ם … שאם לא ילוו להם ילכו לבתים אחרים". Siman added to body; OC 539 dropped.
- **fn12 (Berachos 49a — מעין החתימה)** — **CORRECTED**: **VERIFIED** Pesachim 104a (Shmuel: מעין חתימה סמוך לחתימתה); Berachos 49a has the sovereignty / two-themes rules, not this phrase.
- **fn13 (Bach OC 236)** — **UNCERTAIN** (Sefaria fetch failed); note-academic added.
- **fn14 (Zohar Vayetzei 147a; Bereishis Rabbah 68)** — **VERIFIED** Chullin 91b (דיוקנו של יעקב engraved on the Throne of Glory) and Bereishis Rabbah 68:12 ("whose likeness is etched on High"), added; Zohar location **UNCERTAIN**.
- **fn15 (R' Tzadok, Pri Tzaddik Vayetzei)** — **UNCERTAIN**: Pri Tzaddik Vayetzei 1 checked, not there; note-academic added.
- **fn16 (Yoma 28b)** — **VERIFIED** (even eruv tavshilin; the Rav said "Eruvin 63"); added Megillah 17a **VERIFIED** (14 years in בית עבר).
- **fn17 (Sanhedrin 56a–59b)** — **VERIFIED** (Noahide discussion begins 56a).
- **fn18 (Bereishis 28:11; Rashi; Chullin 91b)** — **CORRECTED** (note): source that Yaakov instituted Arvis is Berachos 26b (**VERIFIED**, ויפגע במקום), not Chullin; Rashi 28:17 and 28:12 **VERIFIED**; Chullin 91b **VERIFIED** (land contracted).
- **fn19 (Bereishis Rabbah 68:12–69:2; Pesikta; Yavan 101 rungs)** — **CORRECTED** (body + note): **VERIFIED** Vayikra Rabbah 29:2: Bavel 70, Madai 52, Yavan 180, Edom "did not know how many" (the Rav: "100, 101, whatever"); pasuk the Rav quoted is הנה אנכי עמך ושמרתיך (Bereishis 28:15), added; Pesikta parallel not checked.
- **Other body additions verified:** Berachos 27b (תפילת ערבית רשות, R' Yehoshua; Rava) and Berachos 12a / Tehillim 92:3 (no אמת ואמונה at night — לא יצא) — the latter replaces the draft's "the גמרא's harsh language about a yid who does not say ערבית".
- **Other (non-Sefaria) corrections in HTML:** "the מהר״ש in יום טוב ליפמן … פרק ה'" → the מהרש״ל in his ים של שלמה on Gittin (Yam Shel Shlomo location **UNCERTAIN**); Maharam's death 1293 and Alexander ben Shlomo Wimpfen (1307; Rav: "Wimpel") added; "the תקנה we discussed on שבת morning" → אב הרחמים; "the אשכנזי קהילה of Toledo" (summary + Plaud) → ספרדי, with the Rav's "first and last time the Sefardim took an Ashkenazi rav"; Rav's קרבנות answer for רשות and "very few נפקא מינות" restored (replacing "one of the very few halachic rulings classed this way"); Arizal's reading spelled out; colophon notes the Sefaria check and 9 Iyar 5786.
- **Total:** about 35 text replacements in the final-MM HTML (about 20 body, 14 notes rewritten — fn2, 4, 5, 6, 7, 8, 10, 11, 12, 13, 14, 15, 16, 18, 19 — 1 colophon). 6 citation locations corrected (Berachos 15a→11b, Berachos 49a→Pesachim 104a, Rambam TT→SA YD 240:7, Bereishis Rabbah 68–69→Vayikra Rabbah 29:2, Chullin→Berachos 26b for Yaakov instituting Arvis, YD aveilus→YD 380). 22 VERIFIED (Mishnah Berachos 1:4; Berachos 11b, 12a, 26b, 27b; Chullin 87a, 91b; Tur OC 236 (×3: nusach, R' Yechiel, the Rosh); Shaarei Teshuvah OC 236:2; Pesachim 104a; Kiddushin 33b; SA YD 240:7 + Rema; Mishnah Gittin 4:6 / Gittin 45a; Tur YD 380; Yoma 28b; Megillah 17a; Sanhedrin 56a; Bereishis Rabbah 68:12; Rashi Bereishis 28:12, 28:17; Vayikra Rabbah 29:2). ~8 UNCERTAIN/not located (Talmidei Rabbeinu Yonah, Chida's tradition, Bach 236, Zohar on Yaakov in the Merkavah, R' Tzadok, Yam Shel Shlomo, the Geonic nusach, the Brisker Rav). Transcript: bilingual AUDIO-2026-04-26-10-34-23.txt authoritative; the draft follows AUDIO-…-Summary.txt (source of ט״ו ע״א, כ״ב ניסן/April 20 2026, מהר״ש in יום טוב ליפמן, "harsh language", Yavan 101); the Plaud transcript is the source of "the government didn't let" and shares "Ashkenazi community of Toledo" with the summary. Hebrew date 9 Iyar 5786 and 7 Iyar 5058 = 20 April 1298 are computed. Modified: final MM/2026-04-26 — ברכת המעריב ערבים.html (original backed up at ~/tmpbuild/bak_2026-04-26.html)

---

## 2026-05-03 — אהבת עולם, אמת ואמונה, and השכיבנו

- **fn1 (Mishnah Berachos 1:4)** — **VERIFIED** (בשחר מברך שתים לפניה ואחת לאחריה ובערב שתים לפניה ושתים לאחריה).
- **fn2 (Berachos 11b, Shmuel / Rabbanan)** — **VERIFIED** (רב יהודה אמר שמואל אהבה רבה … ורבנן אמרי אהבת עולם, וכן הוא אומר ואהבת עולם אהבתיך).
- **fn3 (Yirmiyahu 31:2)** — **CORRECTED** (body + note) → Yirmiyahu 31:3 (מרחוק ה' נראה לי ואהבת עולם אהבתיך); 31:2 is כה אמר ה' מצא חן במדבר.
- **fn4 (Tosafos 11b ד״ה ולא פליגי)** — **CORRECTED** (body + note) → ד״ה ורבנן אמרי אהבת עולם (הלכך תקינו לומר בשחרית אהבה רבה ובערבית אהבת עולם, quoted in note). Tosafos name no Gaon; Mar Rav Sar Shalom as source **UNCERTAIN**.
- **fn5 (Rav Papa; BK 65b, BB 65a, Pesachim 114b, "Rama YD 246 s"k 26")** — **CORRECTED** (body + note): **VERIFIED** הלכך נימרינהו לתרוייהו in Rav Papa's name at Berachos 59a; on 11b the related הלכך לימרינהו לכולהו (anonymous). Unsupported cites removed; body "the גמרא records" → tradition (the Rav cited the Maharsha and Yam Shel Shlomo on Bava Kamma — **UNCERTAIN**, not located). "Yossi: if you have Bar-Ilan" note replaced.
- **fn6–fn8 (Mar Rav Sar Shalom; Rav Sherira and Rav Hai; Arizal / Pri Etz Chaim)** — **UNCERTAIN** (not on Sefaria / not located).
- **fn9 (Berachos 12a)** — **VERIFIED** (Rabba bar Chinena Sava in the name of Rav: כל שלא אמר אמת ויציב שחרית ואמת ואמונה ערבית לא יצא ידי חובתו).
- **fn10 (Rashi 12a ד״ה וחותם באמת ואמונה)** — **CORRECTED** → ד״ה כל מי; **VERIFIED** text (וברכת אמת ויציב כולה על חסד שעשה עם אבותינו … וברכת אמת ואמונה מדבר בה אף על העתידות … לגאלנו), quoted in note.
- **fn11, fn12, fn21, fn22 (Hanau, Yaavetz, Tzohar LaTeivah, Rosenthaliana)** — biographical/bibliographic, not on Sefaria; **UNCERTAIN**. Note 22: Wolf, Bibliotheca Hebraea vol. I (1715) predates the 1725 siddur and cannot describe the dispute — flagged in the note-academic; Rosenthaliana paper not located.
- **fn13 (MB 122:2; יהיו/נהיו in יהיו לרצון)** — **CORRECTED** (callout bullet + note): the recording's case is שהכל נהיה בדברו (Hanau present נִהְיֶה, MB quotes him per the Rav; Yaavetz/Chacham Tzvi past נִהְיָה, Alter Rebbe and Chabad). MB 204 checked on Sefaria — does not discuss it; MB location **UNCERTAIN**.
- **fn14 (Gra on יתגדל, Aramaic "קמץ", "dominant practice")** — **CORRECTED** (bullet + note): **VERIFIED** Mishnah Berurah 56:2 rules בצירי כי הוא עברי ולא תרגום (citing Beis Yosef) — Hanau's side; the Rav said he did not remember the Gra; the Gra's view **UNCERTAIN**. Aramaic vowel relabelled פתח.
- **fn15 (Abudraham), fn16 (HaMaspik; Nissim Dana edition), fn24 (Wincelberg, Feldheim)** — **UNCERTAIN** (not fetched / not on Sefaria).
- **fn17 (Rabbeinu Yonah על ברכות ד' ע״א מדפי הרי״ף)** — **CORRECTED** → Rabbeinu Yonah on the Rif, Berachos 2b (Sefaria: Rabbeinu Yonah on Berakhot 2b:4): **VERIFIED** שבשעה שעבר השם לנגוף את מצרים היו מפחדין ומתפללין לבורא; the Rav says תלמידי רבינו יונה.
- **fn18 (Berachos 4b, גאולה אריכתא)** — **VERIFIED** (כיון דתקינו רבנן השכיבנו כגאולה אריכתא דמיא).
- **fn19 (Rambam Sefer HaMitzvos Aseh 10; Bahag)** — **VERIFIED** Aseh 10 = לקרוא קריאת שמע ערבית ושחרית (does not itself discuss one vs. two). **CORRECTED** (body + note): Bahag is not in the recording → Rambam one mitzvah vs. Ramban and Chinuch two (Rav's recollection); Shaagas Aryeh vs. Tzlach; Menachos — **UNCERTAIN**.
- **fn20 (Bach OC 67)** — **CORRECTED** (body + note; "בח" → "ב״ח" throughout) → Bach OC 236: **VERIFIED** (אנו מצפים שיקיים לנו הבטחתו ואמונתו לגאלינו; כשם שגאל אותנו ממצרים כן יגאלנו). Bilingual transcript has "רבינו בחיי", Plaud "the Bach"; the source confirms the Bach.
- **fn23 (Or HaChaim on Shemos 12:42, ליל שמורים, "supernaturally illuminated")** — **CORRECTED** (body paragraph + note): **VERIFIED** Or HaChaim on Shemos 13:8 (כי הלילה ההוא יום יקרא לא לילה; ולילה כיום יאיר; ולא חש שתטעה לומר יום ממש). 12:42 is about five redemptions at night, no light. Tehillim 139:12 **VERIFIED**. Light on that night = the Zohar as cited by the Rav — **UNCERTAIN** (not located).
- **fn25 (Rav Chaim Kanievsky; pause after ואנוהו; אתנחתא under ואנוהו in Shemos 15:2)** — **CORRECTED** (callout bullet + note): Sefaria shows the אתנחתא of Shemos 15:2 on לישועה, not ואנוהו; the recording's anecdote is the pause after זה אלי ענו, before ואמרו ה' ימלוך (Hanau vs. Yaavetz; Satmar follow Hanau). Anecdote is the Rav's eyewitness recollection.
- **Also verified for the Sefer Edition:** Tur OC 236 (שלילה צריכה שימור מן המזיקין); Chagigah 16a (אוכלין ושותין כבהמה ופרין ורבין כבהמה); Shemos 12:22 (ואתם לא תצאו איש מפתח ביתו עד בקר); Shemos 11:7 (לא יחרץ כלב לשנו).
- **Other (non-Sefaria) corrections in HTML:** "The מאור שמש and אור שמח" → author of the משך חכמה and the אור שמח (recording); signature החותם כשמואל וכרבנן → כשמואל ורבנן; Wolf-1715 anachronism noted in fn22; colophon notes the Sefaria check. Section III vowel discussion (identical forms in the subhead, "קמץ under the מ") left as is in final MM and handled in the Sefer Edition.
- **Total:** 32 text replacements in the final-MM English HTML (body + notes 3, 4, 5, 10, 13, 14, 17, 19, 20, 22, 23, 25 + colophon); 8 citation corrections from Sefaria (Yirmiyahu 31:2→31:3, Tosafos ד״ה ולא פליגי→ורבנן אמרי אהבת עולם, Rashi ד״ה וחותם→כל מי, Bach OC 67→236, Rabbeinu Yonah 4a→Rif 2b, Or HaChaim Shemos 12:42→13:8, Gra/"dominant practice"→MB 56:2, אתנחתא under ואנוהו refuted) and 4 transcript corrections (יהיו לרצון→שהכל נהיה, ואנוהו→ענו ואמרו, Bahag→Ramban/Chinuch, Maor VaShemesh→Meshech Chochmah). 19 VERIFIED (Mishnah Berachos 1:4; Berachos 11b, 12a, 4b, 59a; Yirmiyahu 31:3; Tosafos 11b; Rashi 12a; Bach OC 236; Tur OC 236; Rabbeinu Yonah Rif 2b; Or HaChaim Shemos 13:8; Tehillim 139:12; MB 56:2; Shemos 15:2, 12:22, 11:7; Chagigah 16a; Sefer HaMitzvos Aseh 10); ~16 UNCERTAIN/not located (Mar Rav Sar Shalom / Mar Kohen Tzedek, Rav Sherira & Rav Hai, Arizal, Maharsha / Yam Shel Shlomo on Rav Papa, Rav Meir Simcha letter and "only machlokes", Ramban/Chinuch count, Shaagas Aryeh / Tzlach, MB on נהיה, Gra on Kaddish, Abudraham, HaMaspik / Wincelberg / Dana, Beis Yisrael, Zohar on ולילה כיום יאיר, Rosenthaliana paper, Hanau / Yaavetz bibliographic dates, Wolf 1715). Transcript: bilingual "WhatsApp Audio 2026-05-03 at 11.17.04 AM.txt" authoritative; no file dated 2026-05-03 Summary, but the Plaud pair misdated AUDIO-2006-05-03-10-23-15-transcript.txt / -Summary.txt is this shiur (summary headed "WhatsApp Audio 2026-05-03 at 11.17.04 AM") and was used as secondary. Hebrew date 16 Iyar 5786 is computed. Modified: final MM/2026-05-03 — אהבת עולם, אמת ואמונה, and השכיבנו.html (original backed up at ~/tmpbuild/bak_2026-05-03.html).

---

## 2026-05-10 — השכיבנו, גאולה אריכתא, and שמירת שבת

- **fn1 (Mishnah Berachos 1:4; Berachos 11a)** — **VERIFIED** ("בשחר מברך שתים לפניה ואחת לאחריה, ובערב … שתים לאחריה"). Added Yerushalmi Berachos 1:5 **VERIFIED** (R' Yose b. R' Avun / R' Yehoshua b. Levi: שבע ביום הללתיך as the reason for the Shema blessings); the Rav said "the Yerushalmi".
- **fn2 (Tehillim 119:164)** — **VERIFIED**. Tehillim 33:11 (עצת ה' לעולם תעמד) **VERIFIED**.
- **fn3, fn8, fn15 (Abudraham: ותקננו בעצה טובה; סוכת שלומך / Ruth; אבינו variant)** — **UNCERTAIN** (Abudraham not on Sefaria).
- **fn4 (Berachos 46a, ברכה הסמוכה לחברתה)** — **VERIFIED** (exceptions to "פותח בברוך וחותם בברוך": fruit, mitzvos, "a blessing juxtaposed to another"; context HaTov VeHaMeitiv).
- **fn5 (Berachos 4b)** — **CORRECTED** (quotation/location): "כל הסומך גאולה לתפילה אינו ניזוק כל היום כולו" is on 9b (R' Yosei ben Elyakim in the name of the holy community of Jerusalem, at sunrise; R' Zeira disputes) — **VERIFIED**. 4b **VERIFIED** for "איזהו בן העולם הבא, זה הסומך גאולה לתפלה של ערבית" and "כיון דתקינו רבנן השכיבנו כגאולה אריכתא דמיא".
- **fn6 (Rabbeinu Yonah "על ברכות דף ד' ע״א מדפי הרי״ף")** — **CORRECTED**: Talmidei Rabbeinu Yonah on the Rif, Berachos 2b (Rif pages), segment 2 (on Bavli 4b) — **VERIFIED**: redeemed to be His servants (כי עבדי הם אשר הוצאתי), prayer = עבודה (ועבדתם … זו היא תפלה); second reason בטחון from the Midrash. The Rav's verse Shemos 3:12 **VERIFIED**; Rabbeinu Yonah does not cite it. Body attribution changed to "תלמידי רבינו יונה on the רי״ף".
- **fn7 (Shemos 12:23)** — **CORRECTED** (body + note): "לא תצאו איש מפתח ביתו עד בקר" is 12:22; 12:23 is the passing over — **VERIFIED**.
- **fn9 (Ruth 3:9)** — **VERIFIED** (ופרשת כנפך על אמתך כי גאל אתה). The machine summary's "שטחי כנפך" is a mis-hearing; the draft was already correct.
- **fn10 (Avnei Nezer, sukkah and shalom)** — **UNCERTAIN** (not located); flag left in place.
- **fn11 (Tur OC 267)** — **VERIFIED**: "ואין חותמין שומר עמו ישראל לעד כדאיתא במדרש שבשבת אין צריכין שמירה"; also "ונוהגין לומר פסוק ושמרו … שאם ישמרו שבת אין צריכין שמירה".
- **fn12 (Zohar, Terumah / Emor; Shabbos like the Beis HaMikdash)** — **UNCERTAIN** (not located).
- **fn13 (Bach OC 267)** — **VERIFIED**: "ואין לומר כי אל שומרנו וכו' ושמור צאתנו ובואנו"; disagrees with the Levush ("אין דעתי … נוחה מדבריו"); "הגיע אלינו מהש״צ שאינם מהוגנים"; "ויד העשירים תקפה על חכמי הדור גם בזה"; "הגון הוא לחזור המנהג על כנו הראשון". Body now quotes the last two.
- **fn14 (Taz OC 267)** — **CORRECTED** (body ×4 paragraphs + note): the draft's Taz (praise-language permitted, petition forbidden; "follow מנהג המקום") is not the Taz. **VERIFIED** text: "ומן התימה על מנהגנו שאומרים ושמור צאתנו וכו' הפך הדין"; Levush "אין זה מספיק"; "שאם ישמרו את השבת השבת ישמור אותם", so "צריכין אנו להתפלל על השמירה"; only the chasimah שומר עמו ישראל לעד (a standing attribute) is dropped, "אלא יחתום בפורס סוכת". The Taz does not name the Bach. In the recording the Rav opened the Taz and deferred it to the next week (noted in body).
- **fn16 (Berachos 57b; 60b)** — **VERIFIED** (שינה אחד משישים למיתה; המפיל).
- **fn17 (Rashbam Bereishis 1:5)** — **VERIFIED** (the morning completes the night, ending day one). Rashbam Bereishis 37:2 **VERIFIED** ("והודה לי שאילו היה לו פנאי, היה צריך לעשות פירושים אחרים לפי הפשטות המתחדשים בכל יום").
- **fn18 (Ibn Ezra Shemos 10:21–23; Igeres HaShabbos)** — **VERIFIED** and expanded: Ibn Ezra 10:22 "בים אוקינוס יבא חשך עב … ויעמוד זה לפעמים חמשה ימים … ואני הייתי שם פעמים רבות" (the Rav's "on the way to London" is not in the comment). Added Tosafos Rosh Hashanah 13a:8:1 **VERIFIED** ("הקשה ר' אברהם אבן עזרא … והשיב לו ר״ת"), the Rav's proof of the friendship with Rabbeinu Tam.
- **fn19 (Binyamin of Tudela, Cyprus)** — **UNCERTAIN** (not on Sefaria). Draft's claim that the Karaites generally kept a morning-to-morning Shabbos flagged as doubtful in the reviews and Sefer Edition (not changed in final MM).
- **fn20 (Igeres HaShabbos, 1158/9)** — **UNCERTAIN** (text not on Sefaria); date ליל שבת י״ד טבת ד׳תתקי״ט added per the Rav. Or HaChaim Vayikra 19:3 **VERIFIED** ("מעשה שבימי רבי אברהם אבן עזרא עמד טועה אחד … כי יום שבת יקדים בו היום ואחר כך הלילה … (אגרת שבת)"). Chida, Shem HaGedolim **UNCERTAIN**.
- **fn21 (Mishnah Berurah, introduction to vol. 3)** — **UNCERTAIN** (not on Sefaria); the Rav's attribution to R' Yonasan Eybeschutz added to body and note. MB 267:7–9 **VERIFIED** (s.k. 7 "השבת בעצמו הוא השומר אותנו"; s.k. 9 תוך כדי דיבור say הפורס) — used in the Sefer Edition.
- **fn22 (Kav HaYashar, ch. 52, Frankfurt 1710)** — **CORRECTED**: ch. 82, first printed Frankfurt 1705 (Sefaria index) — **VERIFIED** "שצריך האדם ללמד עם בניו כשהן קטנים כל דבר בלשון הקודש" and "שמרגילין הקטנים לדבר בלשון צרפת ובשארי לשונות". The lullabies are **UNCERTAIN** (not in ch. 82). The Rav named the author "שמואל קוידנובר" (the father); the draft's R' Tzvi Hirsch is correct.
- **Other sources checked for the Sefer Edition**: Shabbos 118b **VERIFIED** (R' Yochanan/Rashbi, two Shabbosos; Rav: the *first* Shabbos was broken, Shemos 16:27 — the Rav said the second, by the mekoshesh); Shemos Rabbah 1:28 **VERIFIED** ("הלך משה ותקן להם את יום השבת לנוח") and 5:18 **VERIFIED** ("מגלות שהיו משתעשעין בהם משבת לשבת"). Not on Sefaria / not located: Josephus (Caesar, Augustus; "Constantine" doubtful), Mitpachas Sefarim, the Ibn Ezra age-75 manuscript, Shem HaGedolim.
- **Other (non-Sefaria) corrections in HTML (transcript-confirmed):** the Igeres HaShabbos narrative rewritten to the Rav's account (14 Teves 1158, London, after chatzos, the angel and the letter אני שבת עטרת דת יקרה, the talmidim bringing the Rashbam's peirush that Friday, nearly tearing it, "מוטב שיחלל שבת אחת", MBD/Yossi Green song, Or HaChaim and Chida) replacing an invented italic speech of the letter; "three parts" of the Igeres replaced by the Rav's "based on astronomy"; the Rav's identification of the ספר as the Rashbam's added; Ibn Ezra "born in Tudela … just before that region passed to Christian rule" → Tudela by the usual account (the Rav said Toledo); death: the Rav's London, Kfar Kabul dismissed, age 75 / "בצאתו מחרון [אף]"; MB introduction quoting R' Yonasan Eybeschutz; colophon notes the Sefaria check. "In Miami" in the colophon left in place but flagged (unsupported by the recording).
- **Total:** 18 text replacements in the final-MM English HTML (body: IV, V, VIII ×4 paragraphs, XII ×5, XIII; notes 5, 6, 7, 14, 18, 20 ×2, 21, 22 ×2; colophon). 6 CORRECTED (Shemos 12:23→12:22; Berachos 4b→9b for אינו ניזוק; Rabbeinu Yonah location → Rif 2b; Taz content; Kav HaYashar ch. 52→82 and 1710→1705; Rabbeinu Yonah body attribution). 20 VERIFIED (Mishnah Berachos 1:4; Yerushalmi Berachos 1:5; Tehillim 119:164, 33:11; Berachos 4b, 9b, 46a, 57b, 60b; Rabbeinu Yonah on Rif 2b; Shemos 3:12, 12:22; Ruth 3:9; Tur OC 267; Bach OC 267; Taz OC 267; MB 267; Rashbam Bereishis 1:5, 37:2; Ibn Ezra Shemos 10:22; Or HaChaim Vayikra 19:3; Tosafos RH 13a; Shabbos 118b; Shemos Rabbah 1:28, 5:18; Kav HaYashar 82). About 12 UNCERTAIN/not located (Abudraham ×3, Avnei Nezer, Zohar, Binyamin of Tudela, Igeres HaShabbos text, Shem HaGedolim, MB introduction, Mitpachas Sefarim, Josephus, the age-75 manuscript). Search API returned "Unsupported HTTP method"; all checks by text fetch. Transcript: the bilingual "WhatsApp Audio 2026-05-10 at 10.52.33 AM.txt" is primary; the Plaud -transcript.txt and -Summary.txt secondary (the summary is the source of the Taz שבח/בקשה framing and "שטחי כנפך"); no Sofer.ai docx. Hebrew date 23 Iyar 5786 is computed. Modified: final MM/2026-05-10 — השכיבנו, גאולה אריכתא, and שמירת שבת.html (original backed up at ~/tmpbuild/bak_2026-05-10.html). Hebrew twin not changed.

---

## 2026-05-17 — אשכיבנו, סוכת שלום, and יראו עינינו

- **fn1 (Bach OC 267)** — **VERIFIED** (ואין לומר כי אל שומרנו וכו' ושמור צאתנו ובואנו; ולבי אומר לי כי דבר זה וכיוצא בו הגיע אלינו מהש״צ שאינם מהוגנים). Shulchan Aruch OC 267:3 **VERIFIED** for the Friday-night chasimah (used in the Sefer Edition).
- **fn2 (Shabbos 118b)** — **CORRECTED** (body + note): wording → אלמלי משמרין ישראל שתי שבתות כהלכתן מיד נגאלים, R' Yochanan **in the name of R' Shimon bar Yochai** — **VERIFIED**. The draft had "אמר רבי יוחנן: אלמלי שמרו … נגאלין".
- **fn3, fn4 (Menachos 43b; Bamidbar 15:39)** — **VERIFIED** (שקולה מצוה זו כנגד כל המצות כולן; ראיה מביאה לידי זכירה, זכירה מביאה לידי עשיה; R' Eliezer b. Yaakov הכל בחיזוק שלא יחטא).
- **fn5 (Menachos 44a)** — **CORRECTED** (body + note): the man was זהיר במצות ציצית (not a later בעל תשובה); באו ארבע ציציותיו וטפחו לו על פניו; the woman later came to R' Chiya to convert (לכי זכי במקחך) — **VERIFIED**. The note's "the woman herself noted the strikes as supernatural" removed.
- **fn6 (Menachos 43a; SA OC 18)** — **VERIFIED** (״וראיתם אותו״ – פרט לכסות לילה; SA 18:1 לילה לאו זמן ציצית הוא דאמעיט מוראיתם אותו). The ציצית reading of סוכת שלומך is the Abudraham per the Rav ("I think") — **UNCERTAIN** (Abudraham not on Sefaria); named in body.
- **fn7 (R' Shlomo of Worms; siddur; "Episcopus Judaeorum")** — **UNCERTAIN** (not on Sefaria; identity, Heinrich III vs IV, title). Body "רש״י cites him several times" → the Rav's "Rashi quotes [their teacher] R' Yaakov bar Yakar four times" (transcript-confirmed; citations **UNCERTAIN**).
- **fn8 (Pesachim 112b, אגרת בת מחלת)** — **VERIFIED** (לא בלילי רביעיות ולא בלילי שבתות מפני שאגרת בת מחלת …). The Rav said "קי״ד"; the draft was already correct.
- **Gra on the Rambam (body IV, no note)** — **CORRECTED/added location**: Biur HaGra YD 179:13 **VERIFIED** (והוא נמשך אחר הפלוסופיא; כשפים ושמות ולחשים ושדים … הכל הוא שקר). The Rav recalled "סימן קנ״ט". The forgery claim **UNCERTAIN**.
- **fn9 (Bava Basra 16a)** — **VERIFIED** (Reish Lakish: הוא שטן הוא יצר הרע הוא מלאך המות; baraisa יורד ומתעה ועולה ומרגיז נוטל רשות ונוטל נשמה). Two-stage yetzer attributed to the Noam Elimelech per the Rav (passage **UNCERTAIN**).
- **fn10 (Mishlei 24:6)** — **VERIFIED** (כי בתחבלות תעשה לך מלחמה ותשועה ברב יועץ); Mishlei 11:14 **VERIFIED**. Note's "uses the verse on its seal" replaced by a hedge (Mossad motto **UNCERTAIN**).
- **fn11/fn12 (Berachos 4b / 9b)** — **CORRECTED** (notes swapped): אינו ניזוק כל היום כולו is 9b (R' Yosi b. Elyakim משום קהלא קדישא דבירושלים) — **VERIFIED**; גאולה אריכתא is 4b (כיון דתקינו רבנן השכיבנו כגאולה אריכתא דמיא) — **VERIFIED**.
- **fn13 (Ramban)** — **UNCERTAIN** (own text not located); Tur OC 236 **VERIFIED**: ויש מן הגדולים שנהגו שלא לאמרם; Rav Natronai (two before, two after; later authorities added פסוקים, ברכה, קדיש). Beis Yosef OC 236 **VERIFIED** (does not name the Ramban; cites the Rosh only for אין להפסיק בין יראו עינינו לתפלה).
- **fn14 (Rabbeinu Yonah)** — body melamed zechus now quotes **VERIFIED** Talmidei Rabbeinu Yonah on the Rif, Berachos 2b seg. 5 (ויש לשאול על מה סמכו העולם … י״ח הזכרות כנגד י״ח ברכות … דכיון שמתחלה אדעתא דהכי קבעוה חובה לא מקרי הפסקה) and **VERIFIED** Tosafos Berachos 4b ד״ה דאמר רבי יוחנן (ואנו שאומרים יראו עינינו … הואיל ותקינו להו רבנן ה״ל כגאולה אריכתא; ונכון להחמיר ולהזהר מלספר בינתים). Note: "their mothers were sisters" → the Rav's "Ramban's mother's brother was Rabbeinu Yonah's father" (transcript).
- **Beis Yosef's 100 berachos (body VIII.C)** — **VERIFIED** BY OC 46 (count reaches ק״ה; seven Shema berachos, 3 + 4; המלך בכבודו not counted); cite added.
- **fn15 (Shu"t Rashbash)** — **UNCERTAIN** (not on Sefaria; siman not given). "great-great-grandchild" → the Rav's "sixth generation" (body + note).
- **fn16, fn17 (Tortosa; Rashbatz; מלחמת מצוה)** — **CORRECTED** (body ×2 + notes ×2, transcript + historical): the Rav named Albo and R' Matisyahu HaYitzhari and said the **Rashbash** was sent by his father; draft had the Rashbatz as participant and author, and "the Re'em (ר' מתתיהו הצרפתי)". Now: מלחמת מצוה is the Rashbash's; roster caveat (neither Duran on the usual rosters) — **UNCERTAIN**.
- **fn18 (Rema OC 236)** — **CORRECTED** (seif) → 236:2; **VERIFIED** נהגו לעמוד כשאומרים הי״ח פסוקים של ברוך ה' לעולם (instituted in place of the תפלה); quoted in body.
- **fn19 (Mishnah Berurah 236)** — **CORRECTED** (reason + s.k.) → s.k. 10: **VERIFIED** והרבה אחרונים כתבו דיותר טוב שלא לעמוד כדי להראות שאין רוצה לצאת בזה ידי חובת תפלת י״ח; s.k. 6 (Tosafos, no הפסק, כגאולה אריכתא) and s.k. 11 (Maaseh Rav: latecomer skips; not said after the תפלה) **VERIFIED**.
- **fn20, Abudraham (gezeirah)** — **UNCERTAIN** (not on Sefaria); the Rav said he could not identify the decree.
- **fn21 (Rosh, Berachos ch. 4)** — **CORRECTED** (body + note): Rosh Berachos 1:6 and ch. 4 checked — explanation not there (ch. 4: תפלת הערב אין לה קבע; כמאן דאמר תפלת ערבית רשות); the reasoning (Maariv רשות; פסוקים with י״ח הזכרות, Kaddish, home) is **VERIFIED** in Talmidei Rabbeinu Yonah on the Rif 2b; the Rav's "Rosh" kept as his attribution — **UNCERTAIN**.
- **Safety reason (body XIII.D)** — **CORRECTED** ("the גאונים") → Tur OC 236 **VERIFIED** (לפי שבימים ראשונים היו בתי כנסיות שלהם בשדות והיו יראים להתאחר שם עד זמן תפלת ערבית … ונפטרין בקדיש; מ״מ אין להפסיק בדברים אחרים) and MB 236:5.
- **fn22 (Alter Rebbe and the Berditchever)** — **UNCERTAIN** (oral tradition); Shulchan Aruch HaRav on ושמרו **UNCERTAIN** (Sefaria fetch failed; SA OC 267 has nothing on ושמרו). Story **CORRECTED** to the recording (Berditchever said ושמרו; the Alter Rebbe was upset; yarid reply; Alter Rebbe's last word); "קושע ענין" → גרויסע ענין; "לעווי יצחק" → לוי יצחק; "snags" sentence corrected.
- **Also verified for the Sefer Edition:** Kesubos 11a (Rav Huna: גר קטן מטבילין אותו על דעת בית דין; Rav Yosef: הגדילו יכולין למחות), the Rav's analogy for the Spanish law of return.
- **Other (non-Sefaria) corrections in HTML (transcript-confirmed):** Rashi's teshuvah "אבסורד" (Plaud "It's absurd") → אסור; Rabbeinu Yonah's rebbe "ר' שלמה בן אדרת (the רשב״א's father …)" → ר' שלמה מן ההר of Montpellier; "The ספרדים say it" → do not say it either; Chaim Berlin sentence (invented "haunting tunes" and R' Hutner as "close Talmud of ר' שלמה היימן", Volozhin lineage) → the Rav's account (follows the Gra; short Erev Rosh Hashanah selichos); XIII.G "Volozhin … Slabodka, Mir, Telshe" chain → the Tur's יש מן הגדולים and the Gra; lead drops "Volozhin"; "not as a שגולה" → the Rav's "easy סגולה"; Noam Elimelech and Abudraham named; Rabbeinu Yonah "in France" glossed; heading "The Talmud Who Followed Him" → Talmid; "meda-halachic" → meta-halachic; Hebrew date ב׳ סיון → א׳ סיון (ראש חודש) in header and colophon; colophon notes the Sefaria check.
- **Total:** 46 text replacements in the final-MM English HTML (header, lead; body sections II, III, IV, V, VI, VIII, IX, X heading, XI, XII, XIII, XIV; notes 2, 5, 7, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 21; colophon). 9 CORRECTED from Sefaria (Berachos 4b↔9b; Shabbos 118b wording/speaker; Menachos 44a; Rema 236:2; MB 236:10 reason; "Rosh" → Talmidei Rabbeinu Yonah; safety reason → Tur 236; Gra location YD 179:13; Tortosa/מלחמת מצוה authorship) and ~16 transcript corrections. 23 VERIFIED (SA OC 267:3, 18:1, 236:2; Bach OC 267; Shabbos 118b; Menachos 43a, 43b, 44a; Bamidbar 15:39; Pesachim 112b; Biur HaGra YD 179:13; Mishlei 24:6, 11:14; Bava Basra 16a; Tur OC 236; Berachos 4b, 9b; Tosafos Berachos 4b; Talmidei Rabbeinu Yonah Rif 2b; MB 236:5, 6, 10, 11; Beis Yosef OC 46, 236; Kesubos 11a). About 18 UNCERTAIN/not located (Abudraham ×2, R' Shlomo of Worms' siddur/identity/title, Rashi's citations of R"Y bar Yakar, Noam Elimelech, Mossad motto, Gra forgery claim, the Ramban, Rashi's teshuvah, Shu"t Rashbash, the "Rosh", Shulchan Aruch HaRav on ושמרו, the Berditchever story, the Rishon who would move the passages, the Tortosa roster / Rashbash's presence, 1096/1391 dates and Ferrán Martínez, Pablo de Santa María's chronology and Juana, Lorki in Algeria). Search API returned "Unsupported HTTP method"; all checks by text fetch. Transcript: the bilingual "AUDIO-2026-05-17-17-57-44.txt" is primary; the Plaud -transcript.txt and -Summary.txt secondary (the summary is the source of the Volozhin line and the "not a segulah" framing; the Plaud transcript of "absurd" and "the Sfardim say it"). Hebrew date 1 Sivan 5786 (Rosh Chodesh) is computed. Modified: final MM/2026-05-17 — אשכיבנו, סוכת שלום, and יראו עינינו.html (original backed up at ~/tmpbuild/bak_2026-05-17.html). No Hebrew twin.

---

## 2026-05-24 — ברוך ה׳ לעולם, קדיש דמעריב, and ושמרו

- **fn1 (Berachos 4b, "כל הסומך גאולה לתפילה אינו ניזוק כל היום כולו")** — **CORRECTED** (location): the quotation is on 9b (R' Yosei ben Elyakim in the name of the holy community of Jerusalem) — **VERIFIED**; 4b **VERIFIED** for "איזהו בן העולם הבא, זה הסומך גאולה לתפלה של ערבית". Note heading now "ברכות ד׳ ע״ב; ט׳ ע״ב".
- **fn2 (Berachos 9b, גאולה אריכתא)** — **CORRECTED**: 4b — **VERIFIED** ("כיון דתקינו רבנן השכיבנו כגאולה אריכתא דמיא"). The Rav cited ד׳ ע״א–ע״ב.
- **fn3 (the Gra)** — **UNCERTAIN** (Maaseh Rav / Biur HaGra not checked). Transcript corrections: R' Isser Zalman Meltzer was a talmid of R' Chaim Brisker in Volozhin (Even HaEzel), and the Rav was welcoming *his* einikel (draft: "an einikel of ר' ישראל זלמן מלצר", "ר' חיים סולוביצ'יק"); the invented chain Volozhin → Mir, Slabodka, Telshe, Slutsk, Chaim Berlin removed from the note, and section II's "into American Litvish shuls" replaced with the Rav's Old-Yishuv account and the Shulchan Aruch HaRav.
- **fn4 (Berachos 40a, מטבע שטבעו חכמים / שם ומלכות)** — **CORRECTED**: 40b — **VERIFIED** (R' Yosei "כל המשנה ממטבע שטבעו חכמים בברכות לא יצא ידי חובתו"; Rav הזכרת השם; R' Yochanan מלכות).
- **fn5 (Teshuvos Rashi)**, **fn6 (Ramban)**, **fn7 (Igros Moshe)** — **UNCERTAIN** (not on Sefaria / no siman). Igros Moshe body: the Rav's case is a ben chutz la'aretz davening for the amud as a chiyuv.
- **fn8 (Rav Natronai Gaon)** — **VERIFIED** via Tur OC 236: "כתב רב נטרונאי מדברי חכמים אין אומרים בערב אלא שתים לפניה ושתים לאחריה"; the Tur continues "לפי שבימים ראשונים היו בתי כנסיות שלהם בשדות", "י״ח אזכרות כנגד י״ח ברכות", "כיון שהלכה כרב דאמר תפלת ערבית רשות תיקנו האחרונים". Body now names the Tur 236 (the Rav: "the טור in הלכות מעריב brings from רב נטרונאי"). Date hedged (Rav: "early 800s"; note: mid-9th c.). Lucena / Rav Hai Gaon **UNCERTAIN**.
- **fn9 (Berachos 27b)** — **VERIFIED** (תפלת ערבית רשות או חובה; R' Yehoshua / Rabban Gamliel; תא ונעבריה).
- **fn10 (Rosh, תקנה במקומה עומדת)** — **VERIFIED** in substance and located: Rosh, Berachos 1:1 — "והשתא נמי שמתפללין ערבית בבית הכנסת לא נתבטל המנהג הראשון" (with the field-synagogue origin and 18 אזכרות). The phrase "תקנה במקומה עומדת" is the Rav's. The second reason (a reminder that מעריב is רשות), which the Rav attributed to the Rosh and the draft gave as "offered in the שיעור", is **UNCERTAIN**: the Rosh raises "תפלת ערבית רשות" and sets it aside. Body attribution changed to the Rosh per the Rav.
- **fn11 (Berachos 29a, הביננו)** — **VERIFIED** (Shmuel, "הביננו ה׳ אלהינו לדעת דרכיך").
- **fn12 (Rashba, Shemoneh Esrei at home)** — **UNCERTAIN** (not located).
- **fn13 (Abudraham: name; שעת השמד)** — **UNCERTAIN** (not on Sefaria).
- **fn14 (Rashi on Berachos 31, amud unspecified)** — **CORRECTED/located**: Rashi Berachos 31a, ד״ה אלא מתוך שמחה — **VERIFIED**: "כגון דברי תנחומים של תורה כגון סמוך לגאולת מצרים או סמוך לתהלה לדוד … וכגון מקראות הסדורות בתפלת ערבית כי לא יטוש ה׳ את עמו" (a verse of ברוך ה׳ לעולם). Gemara 31a **VERIFIED** ("אלא מתוך שמחה של מצוה", a ברייתא).
- **fn15–16 (Rambam / Raavad on קדיש)** — **UNCERTAIN** (not located; the Rav: "the מפרשים explain"). Rambam Tefillah 9:1 and 9:9 **VERIFIED** for the order of Kaddish ("ומתחיל לפרוס על שמע ואומר קדיש … וכשמשלימין אומר קדיש והם נפטרין"). Body: the Raavad's rule "after פסוקים, Kaddish" (like קדיש דרבנן) added; Kaddish nusach: Rambam says ויצמח, some say ויקרב קץ משיחיה.
- **fn17 (Shulchan Aruch "סימן ק״י")** — **CORRECTED**: OC 236:2 — **VERIFIED** "ומיהו מה שמכריז ש״צ ר״ח בין קדיש לתפלת ערבית לא הוי הפסק" (צורך תפילה); the Rashba's teshuvah **VERIFIED** via Beis Yosef OC 236 ("אין מוחין בידו שאין זה הפסק"). The SA speaks of announcing ראש חודש; the extension to על הניסים / ותן טל ומטר is the Rav's.
- **fn18 (Shemos 31:16–17)** — **VERIFIED**.
- **fn19 (Tur, siman unspecified)** — located: Tur OC 267 — **VERIFIED** ("ואין חותמין שומר עמו ישראל לעד", Midrash: Shabbos needs no שמירה; ושמרו, and its link to geulah — two Shabbosos).
- **fn20 (Vayikra 23:44)** — **VERIFIED**; body quotation "דַּבֵּר מֹשֶׁה" **CORRECTED** to "וַיְדַבֵּר מֹשֶׁה"; note's "Friday-night מעריב on יום טוב (when יום טוב falls on a weekday)" corrected to "מעריב of יום טוב".
- **fn21 (Tehillim 81:4)** — **VERIFIED**; the כסה drasha begins Rosh Hashanah 8a **VERIFIED**.
- **fn22 (Levush)** — **UNCERTAIN** (not on Sefaria; Tur/Beis Yosef/MB 487 silent on וידבר משה). Body XXI: the opponents are the Alter Rebbe and the Gra, with the Drisha's question on the Tur's reason (draft: "some ראשונים … a minority view"); Yom Kippur's כי ביום הזה added.
- **fn23 (Siddur R' Shlomo of Worms)** — **UNCERTAIN**. Body: the Rav's "acknowledged by King Heinrich III of Germany as Bishop of the Jews" added (Heinrich III/IV and the identification flagged).
- **Other sources checked for the Sefer Edition**: Tosafos Berachos 4b (4b:6:1) **VERIFIED** — the latecomer reason ("בתוך כך יתפלל חבירו גם הוא"), 18 אזכרות, "דקיימא לן תפלת ערבית רשות" (now cited in body X); Berachos 32b **VERIFIED** ("תורתם משתמרת ומלאכתן מתברכת" — the Rav said the Torah is blessed); Rambam Tefillah 9:9 "לפי שאין תפלת ערבית חובה" **VERIFIED** (replaces the draft's invented "no קרבן at night" reason in XI). The "mini-chazaras hashatz" reason the Rav gave in the name of Tosafos is not in Tosafos 4b (**UNCERTAIN**). Not on Sefaria / not located: Likutei Moharan I:56 (fetch failed), the Lubavitcher Rebbe's letter, Shulchan Aruch HaRav, the Drisha, Rav Goren story, Ahad Ha'am.
- **Other (non-Sefaria) corrections in HTML (transcript-confirmed):** dedication "בן ימין יוסף" → "בן בנימין יוסף" (primary transcript; the error came from the Plaud summary); Hebrew date ז׳ סיון → ח׳ סיון (computed; Shavuos was Fri 22 May) in header and colophon; Alter Rebbe "great-great-grandfather" → "forebear"; R' Nachman's "make a niggun out of exile" (from the summary) → the Rav's reading (הסתרה שבתוך ההסתרה — Hashem is there too); the older single-ברכה נוסח spelled out as the Rav gave it (ושמור צאתנו … ברוך ה׳ לעולם … המלך בכבודו) with the Moroccan custom; field-synagogue reason sourced to Tur 236 and Rosh; mini-chazarah reason attributed (per the Rav) to Tosafos and other ראשונים; colophon notes the Sefaria check. Left in place but flagged in the reviews: IX's "conventional academic identification", X's closing editorial, the closing "arc", note 23's "trained under R' Yaakov bar Yakar".
- **Total:** 39 text replacements in the final-MM English HTML (body: header date, dedication, II, IV-B, IV-C, V-A ×2, V-C, VI, X, XI ×2, XIII box, XV, XVII, XVIII-B, XIX, XXI ×2, XXII; notes 1, 2, 3, 4, 8, 9, 10, 11, 12, 14, 15, 16, 17, 18, 19, 20, 21, 22; colophon). 6 CORRECTED (4b→9b for אינו ניזוק; 9b→4b for גאולה אריכתא; 40a→40b; SA "ק״י"→OC 236:2; דַּבֵּר→וַיְדַבֵּר (Vayikra 23:44); Rashi 31→31a), plus simanim supplied for the Rosh (Berachos 1:1), Tur 236 and Tur 267. 20 VERIFIED (Berachos 4b, 9b, 27b, 29a, 31a, 32b, 40b; Rashi Berachos 31a; Tosafos Berachos 4b; Tur OC 236, 267; Rosh Berachos 1:1; SA OC 236:2; Beis Yosef OC 236 (Rashba); Rambam Tefillah 9:1, 9:9; Shemos 31:16–17; Vayikra 23:44; Tehillim 81:4; Rosh Hashanah 8a). 16 UNCERTAIN/not located (Rashi's teshuvah, Ramban, Gra, Igros Moshe, Lucena/Rav Hai, the Rosh's "reminder" reason, Rashba at home, Abudraham, Tosafos "mini-chazarah", Rambam on Kaddish, Raavad, Likutei Moharan, the Rebbe's letter/SA HaRav, Levush/Drisha, Siddur R' Shlomo of Worms, the Rambam's Kaddish nusach). Search API returned "Unsupported HTTP method"; all checks by text fetch. Transcript: the bilingual "AUDIO-2026-05-24-10-50-37.txt" is primary; the Plaud -transcript.txt (to 00:38:31) and -Summary.txt secondary (the summary is the source of "ימין יוסף" and the R' Nachman misreading); no Sofer.ai docx. Hebrew date 8 Sivan 5786 is computed. Modified: final MM/2026-05-24 — ברוך ה׳ לעולם, קדיש דמעריב, and ושמרו.html (original backed up at ~/tmpbuild/bak_2026-05-24.html). The final-MM "— styled.docx" for this date was not regenerated and now predates the corrections.

---

## 2026-06-07 — שמונה עשרה של שבת and ויכולו

- **fn1 (Berachos 21a, מפני כבוד שבת; "כ״ט as well; verify")** — **VERIFIED**: on 21a (one who erred in the Shabbos tefillah) the Gemara says by right one prays 18 on Shabbos, "ורבנן הוא דלא אטרחוהו משום כבוד שבת". The Rav said "כ״ט, כ״א I think"; 21a correct. The Rav opened the question from the Midrash Tanchuma (omitted in the draft; added).
- **fn2 ("Yerushalmi Shabbos / Berachos / Taanis" — no personal בקשות)** — **CORRECTED** (source): the reason as the Rav gave it (a choleh remembered at the bracha of healing, sadness) is Midrash Tanchuma Vayera 1 — **VERIFIED** ("לקדושה לענג ולמנוחה ולא לצער"; first three and last three, menuchah in the middle). Yerushalmi Shabbos 15:3 **VERIFIED** for the rule: "תני. אסור לתבוע צרכיו בשבת", and Rashbi's "אימא, שובתא היא". Shabbos 12b **VERIFIED** (R' Chanina: בקושי התירו לנחם אבלים ולבקר חולים בשבת). "אין מקום לעצבות בשבת" in the lead is the summary's paraphrase, not a quotation.
- **fn3 (Tehillim 29, seven קול ה׳)** — **VERIFIED** (vv. 3, 4 ×2, 5, 7, 8, 9); source added: Yerushalmi Berachos 4:3 **VERIFIED**, R' Yitzchak: "כנגד שבעה קולות שכתוב בהבו לה׳ בני אלים".
- **fn4 (Tehillim 92, seven Names; "a parallel chazal", no source)** — **CORRECTED** (source): same Yerushalmi Berachos 4:3, R' Yudan Antoriyya: "כנגד שבעה אזכרות שכתוב במזמור שיר ליום השבת" — **VERIFIED**; the Name occurs 7× (vv. 2, 5, 6, 9, 10, 14, 16) — **VERIFIED**. The Rav: "I forgot where".
- **fn5 (Yeshayahu 58:13–14; Shabbos 113a–b, דבר דבר / הרהור מותר)** — **VERIFIED**: Yeshayahu 58:13; Shabbos 113b "שלא יהא דבורך של שבת כדבורך של חול — דבור אסור, הרהור מותר". הרהור מותר and the zemiros (מה ידידות) were raised by participants, not the Rav's "simplest answer".
- **fn6 (Chasam Sofer, שבת היא מלזעוק; siman not given)** — Chasam Sofer **UNCERTAIN** (not located). **CORRECTED** (body + note): "the customary line" → a baraisa, Shabbos 12a — **VERIFIED** ("הנכנס לבקר את החולה אומר: שבת היא מלזעוק ורפואה קרובה לבא"). Belzer רמז pasuk Shemos 19:19 **VERIFIED**; garbled "משה = שבת היא מלזעוק והאלוקים יעננו בקול" rewritten. Note adds the phone gathering for Mrs. Schwartz ע״ה.
- **fn7 (Shabbos 113a–b, three clauses)** — **CORRECTED** (body + note): the draft's "שלא יהא חפצך בשבת כחפצך בחול" is not the Gemara; **VERIFIED** 113a "שלא יהא מלבושך של שבת כמלבושך של חול", "שלא יהא הילוכך של שבת כהילוכך של חול", "חפציך אסורין חפצי שמים מותרין"; 113b פסיעה גסה. Extension to transport marked as the Rav's.
- **fn8 (Beur Halachah, "סימנים ש״א–ש״ז")** — **UNCERTAIN** (not located; the Rav heard it from a posek and had not seen it inside). Body: invented scope ("צורך מצוה … requires local הוראה", "Miami climate … precisely the scenario", from the summary) replaced by the Rav's hedged report.
- **fn9 (Shabbos 119b, שותף; the Rav "קי״ז")** — **VERIFIED**: Rav Hamnuna, "כל המתפלל בערב שבת ואומר ויכולו מעלה עליו הכתוב כאילו נעשה שותף להקב״ה במעשה בראשית".
- **fn10 ("בן איש חי / בן יהוידע", no location)** — **CORRECTED** (body + note) → Ben Yehoyada on Shabbat 119b — **VERIFIED**: 119b:1 accepting Shabbos early "עושה שבת חדש" → שותף, reading "לעשות את השבת" (Shemos 31:16, **VERIFIED**); 119b:2 the sayer of ויכולו is a witness, a rasha is pasul, so teshuvah is required — the "why the head" answer. Body now credits the בן יהוידע and the Rav's anchor (R' Yisrael Dov's question on לעשות את השבת).
- **fn11 (Rabbeinu Yerucham, three times = חזקה)** — **UNCERTAIN** (not on Sefaria). Kol Bo 35 notes only that "אשר" appears 3× in ויכולו.
- **fn12 (Tur OC 268, Yom Tov she-chal b'Shabbos)** — **VERIFIED**: "וחוזרים ואומרים ויכולו בציבור משום י״ט שחל להיות בשבת"; also for those who do not know it. Kol Bo 35 **VERIFIED** same reason ("וכל זה בשביל יום טוב שחל להיות בשבת"); the Rav later said he had meant the Kol Bo ("I didn't realize I said the Tur"). Tur's words added to body.
- **fn13 (Bereishis 2:1–3)** — **VERIFIED**. **CORRECTED** (note): the final לעשות of 2:3 is not the Ben Yehoyada's anchor; it is "לעשות את השבת לדרתם" (Shemos 31:16).
- **fn14 (Devarim 19:17; "על פי שנים עדים יקום דבר" Devarim 19:15)** — **VERIFIED** 19:17 "ועמדו שני האנשים" and 19:15 "על פי שני עדים". **CORRECTED** (body ×2 + note): "שנים עדים … יקום דבר" conflates Devarim 17:6 → "על פי שני עדים … יקום דבר". Tur OC 268 **VERIFIED** brings the derivation itself: "וכתיב ועמדו ב׳ האנשים ודרשינן (שבועות ל) אלו העדים".
- **fn15 (MB 268, joint recital)** — **VERIFIED**, location made precise → MB 268:19: "לפי שבזה אנו מעידים להקב״ה במעשה בראשית"; "טוב לומר אותה ביחד בצבור דעדה שלמה בעינן להעיד להקב״ה ועכ״פ יהיה בשנים"; Matteh Moshe: forgot in shul → say at Kiddush standing. Body quotes the MB.
- **fn16 (Chazon Ish)** — **UNCERTAIN** (not located). The Rav's word per the transcript was "שטותים".
- **fn17 (Sanhedrin 3a; 30b)** — **CORRECTED** → Mishnah Sanhedrin 3:6 — **VERIFIED** ("ומשיירין את הגדול שבהן … ואחר כך מכניסין את השני ובודקים אותו"). The Rav said only "the משנה in סנהדרין".
- **fn18 (Shabbos 119b, two angels)** — **VERIFIED**: Rav Chisda / Mar Ukva, "שני מלאכי השרת המלוין לו לאדם מניחין ידיהן על ראשו ואומרים לו וסר עונך וחטאתך תכופר"; R' Yose bar Yehudah's baraisa on the escorting angels on the same page.
- **fn19 (Yeshayahu 6:7)** — **VERIFIED**.
- **fn20 (Kol Bo — withheld testimony; "source for … why the head")** — **VERIFIED** Kol Bo 35: the angels' hands, and "שעל שבועת העדות כתי׳ אם לא יגיד ונשא עונו"; standing "לפי שזה הוא עדו׳ אל ה׳ ית׳". **CORRECTED** (body + note): the head/teshuvah question is the Ben Yehoyada's, not the Kol Bo's (the Rav left the "he" unnamed). The Rav's comparison to blessing children restored.
- **fn21 (Vayikra 5:1)** — **VERIFIED**. Rambam Hil. Edus / CM 28 not checked.
- **fn22 (Kiddushin 49b, "על מנת שאני צדיק גמור")** — **CORRECTED** (body + note) → **VERIFIED** "על מנת שאני צדיק — אפילו רשע גמור — מקודשת, שמא הרהר תשובה בדעתו"; body's "The Mishnah accepts" → the Gemara.
- **fn23 (Kol Bo authorship; 17th-c. Turkish rav)** — **UNCERTAIN** (rav not named / not located); the R' Aharon HaKohen of Lunel candidate marked as editor's background.
- **fn24 (Maharshal, great-grandmother behind a curtain; "standard reference סימן כ״ט")** — **UNCERTAIN**: Sefaria's Teshuvot Maharshal 29 (genealogical responsum) checked; online text has no וילון / רבנית / תפילין. Tefillin = the Rav's report.
- **fn25 (Chavos Yair introduction; "בעלה כפרק שירה Bella, daughter of ר' אברהם of Lemberg")** — **CORRECTED** (note): the garbled/unsourced identification removed; the usual account names his grandmother Chava (the book's namesake). Havot Yair introduction on Sefaria checked; passage **UNCERTAIN** (not found).
- **fn26 (Chida visiting the Pnei Yehoshua; "likely מעגל טוב")** — **UNCERTAIN** (not on Sefaria; the Rav named no work).
- **Search API** returned "Unsupported HTTP method"; all checks by text fetch.
- **Other (non-Sefaria) corrections in HTML (transcript-confirmed):** Hebrew date כ״א → כ״ב סיון (header + colophon); dedication "the twenty-fifth יארצייט of מאליא" → "on her twenty-fifth יארצייט" ("Malya" is the summary's mis-hearing); lead "The Miami rabbanim" → "The rabbanim in town"; Tanchuma added to I.B; VI benching "answer" (summary's "distinct liturgical architecture") → deferred, as the Rav said; VII.B scooter "psak … in chutz-laaretz: אסור" → the Rav's hedged "I think it's אסור; I have to speak to other רבנים", children under 8–9 okay, Miami rabbanim don't allow it; VII.C Beur Halachah reported second-hand; gondola reasoning ("no realistic alternative") → the Rishon's "I'm not doing anything", and the Noda BiYehuda on trains marked a participant's remark and anachronistic (d. 1793); X.A head question re-attributed to the בן יהוידע with the Rav's birkas-habanim comparison; Kiddushin wording; mixed-script typos "mנהג", "aחronos"; colophon notes the Sefaria check. "Miami" as the shiur's location is not established by the recording (it contrasts Lawrence with Miami) — flagged in the reviews.
- **Total:** 48 text replacements in the final-MM English HTML (about 20 body; notes 1, 2, 4, 7, 8, 9, 10, 12, 13, 14, 15, 17, 18, 20, 22, 24, 25 rewritten and 3, 5, 6, 11, 16, 19, 21, 23, 26 appended; 1 colophon). 11 CORRECTED (the "Yerushalmi" sadness reason → Tanchuma Vayera 1 + Yerushalmi Shabbos 15:3; seven Names → Yerushalmi Berachos 4:3; "customary line" → Shabbos 12a baraisa; Shabbos 113 clauses; Ben Ish Chai → Ben Yehoyada 119b; לעשות anchor → Shemos 31:16; "why the head" Kol Bo → Ben Yehoyada; Devarim 17:6/19:15 conflation; Sanhedrin 3a/30b → Mishnah Sanhedrin 3:6; Kiddushin 49b wording; Chavos Yair grandmother), plus MB location made precise (268:19). 25 VERIFIED (Berachos 21a; Tanchuma Vayera 1; Yerushalmi Shabbos 15:3; Yerushalmi Berachos 4:3; Shabbos 12a, 12b, 113a, 113b, 119b ×2; Tehillim 29, 92; Yeshayahu 58:13, 6:7; Shemos 19:19, 31:16; Bereishis 2:1–3; Devarim 19:15, 19:17; Vayikra 5:1; Tur OC 268; MB 268:19; Mishnah Sanhedrin 3:6; Kol Bo 35; Ben Yehoyada Shabbos 119b; Kiddushin 49b). 11 UNCERTAIN/not located (Chasam Sofer, Rabbeinu Yerucham, Beur Halachah, Chazon Ish, the Rishon in Venice / Or Zarua, Noda BiYehuda on trains, Geniza malkos for eidim, the Turkish rav on the Kol Bo, Maharshal, Chavos Yair introduction, Chida on the Pnei Yehoshua). Transcript: no bilingual full transcript or Sofer.ai docx for this date; the Plaud AUDIO-2026-06-07-transcript.txt is primary, AUDIO-2026-06-07-Summary.txt (headed "WhatsApp Audio 2026-06-07 at 10.31.29 AM") secondary and the source of "Malya", the benching answer, the Beur Halachah scope and "consult local poskim"; "WhatsApp Audio 2026-06-07 at 10.31.29 AM-Summary.png" (image of the summary) not used. Hebrew date 22 Sivan 5786 is computed. Modified: final MM/2026-06-07 — שמונה עשרה של שבת and ויכולו.html (original backed up at ~/tmpbuild/bak_2026-06-07.html). Hebrew twin / styled docx in final MM not changed.

---

## 2026-12-13 — אל מלא רחמים and אב הרחמים — The Tanchuma's Arrow, the Martyrs of Shum, and the Seam Between Ashrei and Musaf

- **fn1 (calendar; sponsors)** — **VERIFIED** (arithmetic from 6 Dec = 26 Kislev 5787): 13 Dec 2026 = 3 Teves; Shabbos 12 Dec = 2 Teves = Zos Chanukah. Names (Adler/"אלדר"; פייגא סימא בת ר׳ חיים) **UNCERTAIN**, not a Sefaria matter.
- **fn2 (nusach of אל מלא רחמים)** — **UNCERTAIN**: liturgical text, not checked against a siddur on Sefaria.
- **fn3 (no hazkarah when no Tachanun; Zos Chanukah)** — **VERIFIED** in part: Rema OC 284:7 "ונהגו להזכיר אחר קריאת התורה נשמות המתים"; MB 284:16–17 (Mevarchim: "אין מזכירין בו נשמות ואפילו במקום שאומרים אב הרחמים כגון בימי הספירה"); MA 284:7 (only one buried that week). The general "any day without Tachanun" formulation and its application to Minchah: not found (UNCERTAIN).
- **fn4 (Machzor Vitry)** — **UNCERTAIN**: on Sefaria, passage not located (no siman; search API unavailable).
- **fn5 (Shibbolei HaLeket)** — **UNCERTAIN**: heard indistinctly; not located.
- **fn6 (Yizkor names)** — **UNCERTAIN**: local.
- **fn7 (Kaf HaChaim, hashkavah after each aliyah)** — **CORRECTED**: located as Kaf HaChaim OC 284:38 "ועתה נוהגין לכל עולה אחר קריאתו מפסיק עליו הש״ץ לומר השכבה ומי שבירך"; KH calls it the present custom and says the earlier custom was NOT to mention names "בין גברא לגברא". The Rav's "ancient minhag" corrected (note + body bracket). Also 284:36, 284:39 ("ואין בזה משום איסור תחנה בשבת") VERIFIED.
- **fn8 (Midrash Tanchuma Ha'azinu 1)** — **VERIFIED**: "לְכָךְ רְגִילִין לְהַזְכִּיר הַמֵּתִים בְּשַׁבָּת, שֶׁלֹּא יָשׁוּבוּ לַגֵּיהִנָּם"; "מִכָּאן שֶׁהַחַיִּים פּוֹדִין אֶת הַמֵּתִים"; Yom Kippur "וְלִפְסֹק עֲלֵיהֶם צְדָקָה".
- **fn9 (Koheles 9:10)** — **CORRECTED**: the Rav's "כי אין חכמה ואין בינה" → "כִּי אֵין מַעֲשֶׂה וְחֶשְׁבּוֹן וְדַעַת וְחָכְמָה בִּשְׁאוֹל אֲשֶׁר אַתָּה הֹלֵךְ שָׁמָּה".
- **fn10 (Tehillim 115:17)** — **VERIFIED**.
- **fn11 (Tanchuma: arrow; "soft like a lamb")** — **CORRECTED**: "כְּחֵץ מִן הַקֶּשֶׁת" VERIFIED; "soft like a lamb" → the Midrash's "רַךְ וְנָקִי כִּגְדִי" (kid). The Tanchuma does not mention Kaddish (noted; Kallah Rabbasi/Or Zarua cross-reference not checked).
- **fn12 (twelve months)** — **VERIFIED** (added): Mishnah Eduyos 2:10 "מִשְׁפַּט רְשָׁעִים בְּגֵיהִנֹּם, שְׁנֵים עָשָׂר חֹדֶשׁ".
- **fn13 (Arizal)** — **UNCERTAIN**: no location; not checked.
- **fn14 (wife's tzedakah)** — **VERIFIED** (location added): SA YD 248:4 "והני מילי בסתמא"; "אבל אם הבעל מוחה אפילו כל שהוא אסור לקבל מהם".
- **fn15 (Shabbos and Gehinnom)** — **VERIFIED**: Shemos 35:3; Sanhedrin 65b "נְהַר סַבַּטְיוֹן יוֹכִיחַ, בַּעַל אוֹב יוֹכִיחַ, קִבְרוֹ שֶׁל אָבִיו יוֹכִיחַ … שֶׁאֵין מַעֲלֶה עָשָׁן בַּשַּׁבָּת".
- **fn16 (Biur HaGra OC 284; Koheles 7:2)** — **UNCERTAIN**: Be'ur HaGra fetch failed (client error). Rema 284:7 and Koheles 7:2 "וְהַחַי יִתֵּן אֶל־לִבּוֹ" VERIFIED.
- **fn17 (local shuls/names)** — **UNCERTAIN**: not a Sefaria matter.
- **fn18 (tallis at Shabbos Minchah)** — **UNCERTAIN**: open question.
- **fn19 (R' Yitzchak Isaac Chaver, Binyan Olam)** — **UNCERTAIN** (responsum not on Sefaria); Sifrei Devarim 210 "אֲשֶׁר פָּדִיתָ – אֵלּוּ הַמֵּתִים, מַגִּיד שֶׁהַמֵּתִים צְרִיכִים כַּפָּרָה" VERIFIED. Biographical note: c. 1789–1852/3, disciple of the Gra's disciples (editor).
- **fn20 (Chazon Ish → Minchah)** — **UNCERTAIN**: oral.
- **fn21 (צדקתך)** — **VERIFIED**: MB 292:6 "דמתו בו יוסף משה ודוד … צדוק הדין" (+ second reason: wicked returning to Gehinnom); SA 292:2 no צדקתך on a no-Tachanun day.
- **fn22 (ביחידות; contemporary poskim)** — **UNCERTAIN**; KH 284:36 cross-reference VERIFIED.
- **fn23 (Rema on אב הרחמים)** — **VERIFIED**: "גם נוהגים לומר אב הרחמים"; "וכן כשיש חתונה או מילה"; "ויש מקומות שאין אומרים אותו כשמברכין החדש מלבד בימי הספירה".
- **fn24 (Council of Clermont)** — **CORRECTED** (historical, not Sefaria): November 1095, not 1096 (body bracket).
- **fn25 (Peter the Hermit vs. Emicho)** — **UNCERTAIN** (historical): flagged.
- **fn26 (Geberer; "fifteen" families)** — **UNCERTAIN**: oral.
- **fn27 (Shum dates; kinah)** — **CORRECTED** (historical, not Sefaria): "Speyer כ״ג אייר" is Worms (first attack); Speyer 8 Iyar; Mainz 3 Sivan correct (body bracket). Eichah 1:16 "עֵינִי עֵינִי יֹרְדָה מַּיִם" VERIFIED; kinah (מי יתן ראשי מים?) UNCERTAIN — no Ashkenaz kinos index on Sefaria.
- **fn28 (Lecha Dodi / Yeshayahu 60:1)** — **UNCERTAIN**: not checked.
- **fn29 (Av HaRachamim origin legend; Tehillim 79:10)** — **UNCERTAIN** (legend); Tehillim 79:10 VERIFIED.
- **fn30 (MBD niggun)** — **UNCERTAIN**: not a Sefaria matter.
- **fn31 ("the Taz": Av HaRachamim only Pesach–Shavuos)** — **CORRECTED** (source): Taz OC 284 checked — nothing on it. The Sefirah link is Rema 284:7 with MA 284:8 "בימי הספירה. משום שהיו הגזירות באותו זמן" and MB 284:18 — VERIFIED (body bracket). Yekke custom UNCERTAIN.
- **fn32 (Taz on later Sefirah; "Shulchan Aruch")** — **VERIFIED/CORRECTED**: Taz OC 493:2 "נוהגים קצת אבילות מחמת גזרת תתנ״ו שהיתה באשכנז בין פסח לעצר׳"; "לא החמירו אלא בשמחה יתירה של נישואין" VERIFIED. SA 493:1 and Rema "מיהו מל״ג בעומר ואילך הכל שרי" VERIFIED — the Rav's "Shulchan Aruch" narrowed to the Taz. (MA 493 checked: no gezeiros reason.)
- **fn33 (Hungarian yahrzeits)** — **UNCERTAIN** (historical).
- **fn34 (Avos 3:2; הנותן תשועה)** — **VERIFIED**: Avos 3:2; Tehillim 144:10; MA 284:7 "ויפיל שונאיו". **CORRECTED**: the Rav's "הנותן נתיבה במים" identified as Yeshayahu 43:16 "הַנּוֹתֵן בַּיָּם דָּרֶךְ וּבְמַיִם עַזִּים נְתִיבָה".
- **fn35 (Rodney Street 2001)** — **UNCERTAIN**.
- **fn36 (Divrei Yoel; Toldos Aharon questioner)** — **UNCERTAIN** (not on Sefaria; questioner identified by editor).
- **fn37 (Breuer's)** — **UNCERTAIN** (oral report).
- **fn38 (Maharam Schick; R' Yisrael Salanter)** — **UNCERTAIN** (not located).
- **fn39 ("SA Siman 284" for Ashrei–Kaddish–Musaf; Rambam/Ra'avad)** — **CORRECTED**: SA OC 284 is haftarah (rule not there); nearest verified source MA 284:7 "ברגלים שנוהגין לומר מי שבירך לקברנים יאמרו קודם אשרי שלא להפסיק בין קדיש לאשרי". Rambam–Ra'avad and an explicit Rema UNCERTAIN (MB 286 checked). Plaud "Rambam" vs Sofer "Rema" noted.
- **fn40 (MA: Yehallelu/Mizmor not a hefsek; bris)** — **UNCERTAIN** (MA 149, 284 checked); MB 149:8 cross-reference VERIFIED.
- **fn41 (Gestetner; Rav Elyashiv)** — **UNCERTAIN**; Tehillim 119:126 VERIFIED.
- **fn42 (Ger)** — **UNCERTAIN**.
- **fn43 (Ashrei aloud)** — **UNCERTAIN**.
- **fn44 (Min HaShamayim; Shemos 6:22)** — **VERIFIED**: "וּבְנֵי עֻזִּיאֵל מִישָׁאֵל וְאֶלְצָפָן וְסִתְרִי"; Mashiach siman not located.
- **fn45 (angels like R"T, HKB"H like Rashi)** — **VERIFIED**: Teshuvot Min HaShamayim 3, "הקב״ה אומר הויות באמצע"; "וכל פמליא של מעלה אומרים הויות כסדרן" (order of parshiyos; names are the standard identification).
- **fn46 (לא בשמים היא)** — **VERIFIED**: Bava Metzia 59b; Margulies introduction length UNCERTAIN.
- **fn47 (Ashrei acrostic)** — **UNCERTAIN**: siman not located.
- **fn48 (Tehillim 148:12–14)** — **VERIFIED**.
- **fn49 (כל פסוקא דלא פסקיה משה)** — **VERIFIED**: Megillah 22a (Rav).
- **fn50 (Machzor Vitry citing Rokeach)** — **UNCERTAIN** + chronology flag (R' Simchah d. c. 1105; Rokeach c. 1165–1230); Yeshayahu 6:3, Tehillim 118:1 VERIFIED.
- **fn51 (MA against dividing יהללו; MB)** — **UNCERTAIN** (MA/MB 147, 149, 284 checked).
- **fn52 (וזאת התורה)** — **VERIFIED**: Devarim 4:44 + Bamidbar 9:23 "עַל־פִּי יְהֹוָה בְּיַד־מֹשֶׁה".
- **fn53 (בחורים וגם בתולות before יהללו)** — **UNCERTAIN** (Rishon not named); Tehillim 148:12 VERIFIED.
- **Search API** not used (text fetches only); Be'ur HaGra on OC 284 fetch failed.
- **Shiur Review corrections applied to EN+HE (transcript-confirmed, 9):** Breuer's used the President's name until Clinton (Plaud); "I would just say the President" de-attributed from a listener; body brackets for Kaf HaChaim "ancient", כגדי, Clermont 1095 + Speyer/Worms date, Taz→Rema/MA 284, SA 284→MA 284:7; "Reb Berel" punctuated as address; sub-heading before the Binyan Olam.
- **Total:** 53 footnotes — 15 VERIFIED / 9 CORRECTED (7 Sefaria-based: fn7, 9, 11, 31, 32, 34, 39; 2 historical: fn24, 27) / 29 UNCERTAIN. Modified: final MM EN + HE HTML/DOCX (2026-12-13), Sefer Edition 2026-12-13.

---

## 2026-12-20 — מוסף and the בשמים ראש — Asara B'Teves, a Tefillah That Is Only a Korban, and the Forgery Reb Akiva Eiger Quoted

- **fn1 (calendar)** — **VERIFIED** (arithmetic): 20 Dec 2026 = 10 Teves 5787 (Asara B'Teves, Sunday). "Rabbi Kellish" (Plaud "Kalish") **UNCERTAIN**.
- **fn2 (Bereishis 49:15; וייט = י׳ טבת)** — **VERIFIED**: "וַיֵּט שִׁכְמוֹ לִסְבֹּל". Remez source (unnamed "sefarim hakedoshim") **UNCERTAIN**.
- **fn3 (Chasam Sofer, Toras Moshe)** — **UNCERTAIN**: not located.
- **fn4 (Abudraham: Asara B'Teves not postponed from Shabbos)** — **VERIFIED** via Beis Yosef OC 550: "שאם היה חל בשבת לא היו יכולין לדחותו ליום אחר מפני שנאמר בו בעצם היום הזה"; BY adds "ולא ידעתי מנין לו זה". Tur OC 550 "ואם חלו בשבת נדחין עד אחר שבת" VERIFIED.
- **fn5 (Rebbi on Tishah B'Av nidcheh)** — **VERIFIED**: Megillah 5b "הוֹאִיל וְנִדְחָה — יִדָּחֶה, וְלֹא הוֹדוּ חֲכָמִים".
- **fn6 (the siege pasuk)** — **CORRECTED**: the Rav's "Sefer Yirmiyahu … סמך" is Yechezkel 24:2 ("סָמַךְ מֶלֶךְ־בָּבֶל … בְּעֶצֶם הַיּוֹם הַזֶּה"); Melachim II 25:1 and Yirmiyahu 52:4 (date) VERIFIED. Body bracket added.
- **fn7 (Yaaros Devash)** — **UNCERTAIN**: not located.
- **fn8 (Chasam Sofer: heavenly court on Asara B'Teves)** — **UNCERTAIN**: not located. Year slip "תשפ״ג" (for תשפ״ז) noted.
- **fn9 (Berachos אגרא series)** — **CORRECTED**: Berachos 6b, not "5b"; all seven sayings VERIFIED (אגרא דבי טמיא שתיקותא; אגרא דתעניתא צדקתא; אגרא דבי הלולי מילי). Rashi on מילי UNCERTAIN (not opened).
- **fn10 (Maharsha)** — **VERIFIED**: Chiddushei Aggados Berachos 6b "כדי שלא יהא נהנה מתעניתו בממונו שיעור מה שלא אכל ושתה היום לכך יתן … לצדקה". Sofer "Maharshal" variants are mishearings.
- **fn11 (Zupnik mikveh)** — **UNCERTAIN**: oral.
- **fn12 (Beitzah 16a)** — **VERIFIED**: "כׇּל מְזוֹנוֹתָיו שֶׁל אָדָם קְצוּבִים לוֹ מֵרֹאשׁ הַשָּׁנָה וְעַד יוֹם הַכִּפּוּרִים"; exclusions include children's Torah study (not mentioned by the Rav).
- **fn13 (parshiyos & שנאת חנם)** — **UNCERTAIN**: homiletic; Yoma 9b offered as background, not fetched.
- **fn14 (listener: Asarah Harugei Malchus / Rabbeinu Bachya)** — **UNCERTAIN**.
- **fn15 (Ashrei–Musaf question)** — cross-reference to 2026-12-13; no citation.
- **fn16 (Bamidbar 28–29; אברים ופדרים)** — **UNCERTAIN**: not specifically fetched.
- **fn17 (Berachos 26b)** — **VERIFIED**: "תְּפִלּוֹת אָבוֹת תִּקְּנוּם" / "תְּפִלּוֹת כְּנֶגֶד תְּמִידִין תִּקְּנוּם"; "וְאַסְמְכִינְהוּ רַבָּנַן אַקָּרְבָּנוֹת"; Musaf discussion.
- **fn18 (Berachos 26a)** — **VERIFIED**: "טָעָה וְלֹא הִתְפַּלֵּל עַרְבִית — מִתְפַּלֵּל בְּשַׁחֲרִית שְׁתַּיִם"; "עָבַר יוֹמוֹ בָּטַל קׇרְבָּנוֹ"; "צְלוֹתָא רַחֲמֵי הִיא".
- **fn19 (Tosafos: no tashlumin for Musaf)** — **VERIFIED**: Tosafos Berachos 26a s.v. איבעיא להו טעה ולא התפלל תפלת מנחה, "לא בעי אם טעה ולא התפלל תפלת מוסף … ובזה ודאי עבר זמנו בטל קרבנו".
- **fn20 (SA OC 108:6)** — **VERIFIED**: "עבר כל היום ולא התפלל מוסף אין לה תשלומין".
- **fn21 (Rabbi Akiva Eiger)** — **CORRECTED**: the gloss on Orach Chayim is at OC 106:1 (Sefaria), not "תקנ״ו": women exempt from Musaf citing Besamim Rosh ("ואשה לא היתה שוקלת"), adds that women nonetheless daven Musaf; Tzelach Berachos 20 cited. The under-20 shliach tzibbur and Levi'im are NOT in that gloss. Teshuvos RAE siman 9 **UNCERTAIN** (fetch failed). Besamim Rosh siman cited in the gloss read inconsistently (89 / 289). Body bracket added.
- **fn22 (Satmar beard)** — **UNCERTAIN**: local; SA OC 53:6 comparison not fetched.
- **fn23–25 (Chacham Tzvi family; Hart Lyon's career; Mendelssohn's Biur)** — **UNCERTAIN** (historical, not Sefaria): editor's dates/standard accounts not verified; Hart Lyon's intermediate posts (Halberstadt, Mannheim) and reason for leaving London differ from the Rav's account.
- **fn26 (Chagigah 15b, ספרי מינין)** — **VERIFIED**.
- **fn27 (תוכו אכל; Avos 4:20; Rambam TT 4:1; Malachi 2:7)** — **VERIFIED**: all four.
- **fn28 (podcast)** — editorial decision: podcaster's name omitted. "Rabbi Trump" (both transcripts) **UNCERTAIN**.
- **fn29 ("Jew at home")** — **CORRECTED** (historical, not Sefaria): the line is Y. L. Gordon's (הקיצה עמי, 1860s), not Mendelssohn's. Body bracket added.
- **fn30 (Shaul Berlin's haskamah)** — **UNCERTAIN**.
- **fn31 (בשמים ראש; gematria)** — **CORRECTED**: Shemos 30:23 opens the shemen hamishchah (30:25 "שֶׁמֶן מִשְׁחַת־קֹדֶשׁ"), not the ketores spices. Gematria 392 VERIFIED. Body bracket added.
- **fn32 (provenance)** — **UNCERTAIN**: Sofer "some unknown Isaac … time of the Beis Yosef" vs Plaud "the Besht"; standard attribution to R' Yitzchak di Molina not verified.
- **fn33 (kitniyos)** — **UNCERTAIN**: Besamim Rosh siman not on Sefaria.
- **fn34 (yehareg ve'al ya'avor)** — **VERIFIED**: Rambam Yesodei HaTorah 5:2.
- **fn35 (Rabbeinu Tam / yayin nesech; Kasa d'Harsena)** — **UNCERTAIN**.
- **fn36 (Tehillim 119:162)** — **VERIFIED**: "שָׂשׂ אָנֹכִי עַל־אִמְרָתֶךָ כְּמוֹצֵא שָׁלָל רָב".
- **fn37 (Avnei Nezer)** — **UNCERTAIN**.
- **fn38 (Minchas Elazar)** — **UNCERTAIN**.
- **fn39 (Chasam Sofer כזבי הרא״ש)** — **UNCERTAIN**.
- **fn40 (Shaul Berlin's end)** — **UNCERTAIN** (historical).
- **fn41 (son; R' Meir Weil)** — **UNCERTAIN** + chronology flag ("grandfather of the Mahari Weil" impossible as heard).
- **fn42 (Mishnah Shekalim 1:1; Shemos 30:14)** — **VERIFIED**.
- **fn43 (Hoshea 14:3)** — **VERIFIED**.
- **fn44 (Berachos 20b דרחמי נינהו; RAE OC 106:1)** — **VERIFIED**.
- **fn45 (Sukkah 53a; Arakhin 11b)** — **VERIFIED**: "מִשָּׁם לְקׇרְבַּן מוּסַף, מִשָּׁם לִתְפִלַּת הַמּוּסָפִין"; "שֶׁאַתָּה מִן הַמְשׁוֹרְרִים וְלֹא מִן הַמְשׁוֹעֲרִים".
- **fn46 (Binyan Shlomo)** — **UNCERTAIN**: not on Sefaria.
- **fn47 (SA OC 1:5; MA 1:8; Zevachim)** — **VERIFIED** SA 1:5 and MA 1:8 ("נשאלתי למה כ' הטור והב"י … לומר עולה כו' חטאת"); **CORRECTED**: the Rav's "Zevachim daf 4" → Zevachim 7b (פרקליט/דורון) and Mishnah Zevachim 10:2 "דַם חַטָּאת קוֹדֵם לְדַם עוֹלָה".
- **fn48 (Pesachim 59b)** — **VERIFIED**: "מְלַמֵּד שֶׁהַכֹּהֲנִים אוֹכְלִים וּבְעָלִים מִתְכַּפְּרִין".
- **fn49 (ותערב לפניך עתירתנו)** — **UNCERTAIN**: liturgy not checked.
- **fn50 (Rav Gustman / Rav Chaim Ozer)** — **UNCERTAIN**: oral.
- **fn51 (Makkos 3:16)** — **VERIFIED**.
- **Search API** returned "Unsupported HTTP method" (not used further); Teshuvos RAE fetch failed.
- **Shiur Review corrections applied to EN+HE (transcript-confirmed, 8):** Satmar exchange reattributed (the Rav asked); "some unknown Isaac" restored (Sofer); "you're the Mishnah Berurah here" (Plaud); body brackets for Yechezkel 24:2, RAE OC 106:1, Y. L. Gordon, Shemos 30:23 (anointing oil); clause limiting the Sukkah 53a proof.
- **Total:** 51 footnotes — 20 VERIFIED / 6 CORRECTED (5 Sefaria-based: fn6, 9, 21, 31, 47; 1 historical: fn29) / 24 UNCERTAIN / 1 cross-reference. Modified: final MM EN + HE HTML/DOCX (2026-12-20), Sefer Edition 2026-12-20.

---

## 2026-06-14 — ויכולו, the Marriage of שבת, and מגן אבות

- **fn1 ("many Rishonim" begin ויכולו without יום הששי; "Chen Chasam Sofer")** — **CORRECTED** (body ×3 + note): the Rav said the Rishonim "don't have the first part of ויכולו … the main thing is to say ויברך". Tur OC 268 **VERIFIED**: "ויש סידורים שאין כתוב בהם ויכולו אלא כתוב וברכתו … וכן כתוב בתורתך ויברך אלהים את יום השביעי ויקדש אותו ויותר נכון לאומרו" (that is, more correct to say ויכולו). The יום הששי framing and "חן חתם סופר" came from the summary and are removed.
- **fn2 (Eliyah Rabbah "רע״א", gematria בו/בה/בם = 57)** — **CORRECTED** (location) → Eliyah Rabbah OC 268:19 **VERIFIED** for the custom "בליל שבת וינוחו בה וביום וינוחו בו ובמנחה וינוחו בם" and for great authorities preferring "וינוחו בו". This is the reverse of the Rav's night בו / morning בה order (noted). The gematria itself (8+7+42=57) is **UNCERTAIN**: not found in ER 268 or 271 on Sefaria (271 is Kiddush). Flag left.
- **fn3 (Rambam Hil. Yom Tov "פרק ו'", "exact siman")** — **VERIFIED**, location made precise → Shevisas Yom Tov 6:18: "קליות ואגוזים ומגדנות", "בגדים ותכשיטין נאים", "אוכלין בשר ושותין יין".
- **fn4 (Bamidbar 10:10)** — **VERIFIED**.
- **fn5 (Sifrei Bamidbar 77, "verify")** — **VERIFIED**: "וביום שמחתכם (ובמועדיכם) אלו שבתות". The Eliyah Rabbah 268:19 cites it in the same context (added).
- **fn6 (Tur OC "רצ״ג" — three tefillos as marriage)** — **CORRECTED** (heading, lead, body ×3, note): Tur OC 292 **VERIFIED** for the question, and the Tur's answer is "מפני שאלו ג׳ תפלות תקנום כנגד ג׳ שבתות" (Creation / Matan Torah / the future). 293 is Motza'ei Shabbos. The קידושין/חתונה/ייחוד reading was not found in Tur 292, 293, 268 or Beis Yosef 292, so it is **UNCERTAIN** as to source; it is now presented as the shiur's reading (raised by Reb Ezriel Dovid). Flag added.
- **fn7 (Bereishis Rabbah 11:8, "verify the exact pisik")** — **VERIFIED**: "שבתא לית לה בן זוג … כנסת ישראל היא בן זוגך".
- **fn8 (Shabbos 119b)** — **VERIFIED** (Rav Hamnuna, "כאילו נעשה שותף להקב״ה במעשה בראשית").
- **fn9 (Maharsha on 119b)** — **VERIFIED** in substance (Chidushei Aggados): "הרי הוא מעיד על מעשה בראשית"; without the testimony it "לא יוודע". The note was tightened; "the world would not know its Creator" is marked as the Rav's application.
- **fn10 (Reb Shloimke of Zhvill / Rommel)** — **UNCERTAIN** (oral mesorah, not a Sefaria matter). "Miami kehillah" removed (not in the recording).
- **fn11 (the Gra, שלוש שעות in Hoshanos = nuclear war)** — **UNCERTAIN**: no source named, and the Hoshana phrase is unidentified. The body now says "in the tradition reported in the Gra's name". Flag left.
- **fn12 (Maariv רשות, no chazaras hashatz)** — **CORRECTED** (body + note): the draft had the cause backwards. Berachos 27b **VERIFIED** ("רבי יהושע אומר רשות"). Rambam Tefillah 9:11 **VERIFIED** and added: the Friday-night addition is framed there as the sh"tz repeating the tefillah so the latecomer is not left alone in danger.
- **fn13 (Shabbos 24b — latecomers, shuls outside town)** — **CORRECTED** (body + note): the Gemara says only "ורבנן הוא דתקינו משום סכנה" (**VERIFIED**); the narrative is Rashi's. Rashi ד״ה משום סכנה **VERIFIED**: "מזיקין שלא היו בתי כנסיות שלהן בישוב"; on weeknights "מתפללין ערבית בביתן"; "לכך האריכו תפלת הצבור". This is the Rav's answer to the Wednesday-night question, restored in the body. Tur 268 "בשביל בני אדם שמאחרין לבא" **VERIFIED**.
- **fn14 (Rambam — ליסטים, גנבים, רוצחים)** — **CORRECTED** (body + note): Rambam Tefillah 9:11 says only "danger" (no robbers or mazikin). The robbers are the Rav's gloss. The Rambam's general position on שדים was not checked.
- **fn15 (Pesachim 112b, Agrath; "אביי בא ובטל לה")** — **VERIFIED** ("ושמונה עשרה רבוא של מלאכי חבלה … יש לו רשות לחבל בפני עצמו"; "לילי רביעיות ולילי שבתות"; R' Chanina ben Dosa). **CORRECTED** (heading, body, note): the quoted "אביי בא ובטל לה" is not the Gemara. Abaye decreed "דלא תעברי ביישוב לעולם" (112b–113a, stragglers explained). The note now points out that the decree covers the yishuv while the shuls stood outside it.
- **fn16 (Ritba, Ran, Rosh — מנהג אבותינו בידינו)** — **CORRECTED** (body + note): the Rav's list was "Ritba, Ravyon [= Raavyah], Ran" and later "Ritba, Ran, Rosh". The Raavyah/Avi HaEzri, as quoted in Tur 268, is **VERIFIED**: "שלא נתקנה אלא משום סכנת מזיקין שבתי כנסיות שלהם היו בשדות". The Ritba/Ran/Rosh passages are **UNCERTAIN** (not located). Flag added.
- **fn17 (Machzor Vitry in Rashi's name)** — **UNCERTAIN** (the Sefaria fetch of Machzor Vitry failed with a client error; no siman). Body IX.C: the tzaddikim/reshaim distinction is hedged (the Rav gave it once in the MV's name and once in the name of "other achronim").
- **fn18 (Shemos 35:3; Gehinnom on Shabbos)** — **VERIFIED**. Sanhedrin 65b "קברו של אביו יוכיח שאין מעלה עשן בשבת" **VERIFIED** and added.
- **fn19 (Sefer Chassidim, man asleep in shul)** — **UNCERTAIN** (no siman). The Rav's caveat ("it doesn't say Friday night") is restored in the Sefer Edition.
- **fn20 (Or Zarua, Bunim of Worms; "the מדרש דורש הרשומות")** — Or Zarua passage **UNCERTAIN** (no siman). **CORRECTED** (body + note): Bereishis 27:27 **VERIFIED**, and the Gan Eden scent is Rashi there, **VERIFIED** ("מלמד שנכנסה עמו ריח גן עדן"). "Doresh HaReshumos" appears to be the book the Rav read the story in. Typo ראֵה → רְאֵה (×2).
- **fn21 (Moshe "Mes", Matteh Moshe)** — **UNCERTAIN** (biographical). The family name מט is noted in the reviews and Sefer Edition.
- **fn22 (Bnei Yissaschar, Agra d'Pirka)** — **UNCERTAIN** (not located).
- **fn23 (Zohar Pinchas, grandparents at the chuppah)** — **UNCERTAIN** (not located).
- **fn24 (SA OC 268 "only in a בית כנסת קבוע"; MB "מקובלים")** — **CORRECTED** (body ×2 + note): SA 268:10 **VERIFIED**: "אין אומרים ברכה מעין שבע בבית חתנים ואבלים דליכא טעמא דמאחרין לבא שיהיו ניזוקין". MB 268:24 **VERIFIED** (home minyan; a fixed minyan with a ס״ת counts as a בהכ״נ קבוע). MB 268:25 **VERIFIED** ("ובמקום שנוהגין לאמרה אין למחות בידם", MA/Radbaz; the Pri Megadim: ספק ברכה לבטלה). The מקובלים are the Rav's, not the MB's. MB 268:20–23, 27–28 also checked (aloud, with the chazzan) for the Sefer Edition.
- **Search API** not used; all checks by text fetch.
- **Other (non-Sefaria) corrections in HTML (transcript-confirmed):** Hebrew date כ״ח → כ״ט סיון (header + colophon; computed from 7 June = 22 Sivan). Lead "ninety miles outside Tel Aviv" → "with Rommel at El Alamein". V.A: El Alamein is about 65 miles west of Alexandria; the Rav's "ninety miles away" is quoted, and Tel Aviv is several hundred miles further. V.C: "Al Alamein, three hours away" → El Alamein, with "three hours" framed as the remembered tradition. Gra framed as a reported tradition. VII: Rashi on weekday Maariv at home answers Pinny's Wednesday-night question (restored). Colophon notes the Sefaria check. Not changed in final MM but carried into the reviews and Sefer Edition: the Rav's "Nusach Ashkenaz is probably correct"; Reb Berel's suggestion; the fast-day/Musaf challenge; singing Magen Avos (Kol Bo בקול רם בנעימה, Rabbi Scheinerman's shul, Harborview, the Vilna Gaon's minhag); Sefer Chassidim "not Friday night"; "I don't believe every single one" (XIII); the Siedlce woodcutter; the closing "Beis Yosef says you're an apikores" slip (= Bnei Yissaschar); the unclear final "Tof-Pei-Zayin … Hilchos Sukkah".
- **Total:** 43 text replacements in the final-MM English HTML: 26 in the header, lead, body and colophon (I ×3, IV ×3, V ×3, VI, VII ×2, VIII.A, VIII.C ×3, IX.C, XV ×2, X.B ×2, dates ×2, lead ×2, colophon); 17 in the notes (fn1, 2, 3, 5, 6, 7, 9, 12, 13, 14, 15, 16, 18 and 24 rewritten; fn10 and fn20 edited). 11 CORRECTED: Rishonim's ויכולו → Tur 268; ER 271 → 268 and order; Rambam YT 6 → 6:18; Tur 293 → 292 and the three-Shabbosos answer; reshus logic; Gemara vs Rashi on 24b; Rambam's "robbers"; Abaye wording; Raavyah for Rosh; Doresh HaReshumos → Rashi Bereishis 27:27; SA 268:10 / MB 268:24–25. 20 VERIFIED: Tur OC 268, 292; Bereishis Rabbah 11:8; Shabbos 119b; Maharsha 119b; Shabbos 24b; Rashi 24b; Pesachim 112b–113a; Berachos 27b; Rambam Yom Tov 6:18; Rambam Tefillah 9:11; Bamidbar 10:10; Sifrei Bamidbar 77; Shemos 35:3; Sanhedrin 65b; Bereishis 27:27; Rashi Bereishis 27:27; SA OC 268:10; MB 268:20–28; Eliyah Rabbah 268:19. About 12 UNCERTAIN / not located: the ER gematria; the marriage reading's source; Machzor Vitry; Sefer Chassidim; Or Zarua; Ritba/Ran/Rosh; the Gra; Zhvill; Moshe Mes; Bnei Yissaschar; Zohar; Kol Bo / the Gra's Magen Avos minhag. Sources: final MM has two variants. The canonical file is `2026-06-14 — ויכולו, the Marriage of שבת, and מגן אבות.html`, the one final MM/index.html links to; it was edited in place. `… — altered.html` (an earlier editorial pass that had already fixed the Rommel geography and moved the Tur to רצ״ב) was used as reference only and not changed. The "- Copy" duplicates were ignored. Transcript: AUDIO-2026-06-14-tanscript.txt (Plaud, cleanest and fullest) is primary. WhatsApp Audio 2026-06-14 at 4.46.18 PM-transcript.txt (timestamped, noisier) is a cross-check, and its -Summary.txt is secondary (source of "Chen Chasam Sofer", "Siman 271/292" and "some Acharonim"). The -Summary.png was not used, and there is no bilingual transcript or Sofer.ai docx. Hebrew date 29 Sivan 5786 is computed. Modified: final MM/2026-06-14 — ויכולו, the Marriage of שבת, and מגן אבות.html (original backed up at ~/tmpbuild/bak_2026-06-14.html). The altered variant, the "- Copy" files and the styled docx in final MM were not changed.

---

## 2026-06-21 — מגן אבות, the Smile in the Aron, and Vihi Noam

- **fn1 (Shabbos 24b, משום סכנה)** — **VERIFIED** ("It was the Sages who instituted repetition of the prayer due to concern for potential danger"). Tur OC 268 **VERIFIED**: "משום סכנת מזיקין" (early shuls in the fields) and the latecomer reason. Garbled "Rashi's לתחומ" in the note repaired.
- **fn2 (Rashi 24b, מפני המזיקין)** — **UNCERTAIN** (Rashi text not served by Sefaria); substance confirmed by the Tur.
- **fn3 (Machzor Vitry, "siman פ״ו")** — **UNCERTAIN** (Sefaria fetch failed). Pesachim 112b **VERIFIED** for Agras bas Machlas, "לילי שבתות ולילי רביעיות", and Abaye's "גוזרני עליכי שלא תעבורי ביישוב לעולם".
- **fn4 (Chida, Shem HaGedolim — the chain to the איגרת of R' Yehuda ben HaRosh)** — **UNCERTAIN** (not on Sefaria; entry not located; flag left).
- **fn5 (Ma'agal Tov; the quarantine)** — **UNCERTAIN** (not on Sefaria). Flag added: port and quarantine are the Rav's account ("I don't remember which city"; Naples a participant's guess); "Livorno" and "recorded in Ma'agal Tov" were editorial.
- **fn6 (R' Chaim Vital)** — not a citation; dates standard.
- **fn7 (Rema OC 610:4, give the candle to the gabbai)** — **CORRECTED** (body + note): the Rema **VERIFIED** only for the minhag ("ונוהגים שכל איש גדול או קטן עושין לו נר"; relight after Yom Kippur). The not-knowing-your-candle instruction is MB 610:14 **VERIFIED** ("ראוי לכל אדם ליתן נרו לשמש ולא ישגיח עליו כלל") and Kitzur SA 131:7 **VERIFIED** ("ויתן את הנר לשמש"). The Rav said "the poskim". The Kitzur on Sefaria does not mention danger from many candles — the Rav's attribution, **UNCERTAIN**. Mishlei 20:27 **VERIFIED**.
- **fn8 (Kesubos 103a, Rebbi returns to make Kiddush)** — **VERIFIED** for the return: "כל בי שמשי הוה אתי לביתיה"; the neighbour, "שתיקו, דרבי יתיב"; "שוב לא אתא, שלא להוציא לעז על צדיקים הראשונים". The Gemara does not mention Kiddush (the Rav's telling) — noted in body and note.
- **fn9 (Tosafos on Kesubos 103, "discusses the mechanism")** — **UNCERTAIN**: Tosafos on 103a–b on Sefaria do not discuss the return (nearest: 103b ד״ה אותו היום, kehunah at Rebbi's death). Body changed to the Rav's "look at Tosafos over there"; flag added.
- **fn10 (Chaim Hamburger, שלושה עולמות)** — **UNCERTAIN** (not on Sefaria). Note's "born approximately 1840" (editorial) removed; flag notes the Rav's own figures (born "150 years ago"; at 80 "1910 maybe, 1915") disagree.
- **fn11 (Yerushalmi Berachos 4:1, Kiddush reason)** — Berachos 4:1 **VERIFIED** only for arvis "רבן גמליאל אומר חובה, רבי יהושע אומר רשות"; the Kiddush-coverage reason **UNCERTAIN** (not there; the Rav said "ירושלמי מסכת שבת"; Tur and Beis Yosef 268 cite no Yerushalmi). Body hedged; flag added.
- **fn12 (SA OC 268:2, no speaking)** — **CORRECTED** (body + note) → SA 268:12 **VERIFIED**: "אין לדבר בשעה שאומרים ויכלו ולא בשעה שאומר ש״ץ ברכה מעין שבע" (268:2 is one who began the weekday tefillah by mistake); body's misquotation "שהש״ץ אומר ויכולו" fixed.
- **fn13 (MB 268 s.k. 6)** — **CORRECTED** → MB 268:26 **VERIFIED**: "אין לדבר וכו' - בטור בשם ס״ח מעשה בחסיד אחד שראה לחסיד אחר במותו [פי' בחלום] ופניו מוריקות"; Tur OC 268 **VERIFIED** ("מפני שהייתי מדבר בויכולו"). MB 268:19 **VERIFIED** ("דאין עדות ליחיד") — used in the Sefer Edition for John's עדות idea.
- **fn14 (Sefer Chasidim "סימן תשע״ו")** — **UNCERTAIN**: siman unsupported (not given by the Rav, Tur or MB) and removed; flag added.
- **fn15 (Rivash "סימן של״ו")** — **CORRECTED** (location withdrawn): 336 is a loan responsum; the Rav's "ל״ו" (36) is on the haftarah — neither is it. Beis Yosef 268 cites Rivash "סימן ל״ז ומ׳"; Rivash 40 **VERIFIED** (refers to an earlier "תשובת ברכה מעין שבע"; "ויש מהן מאחרין"). The "מפני שהיו אוכלין סעודת יום טוב" passage **UNCERTAIN**. SA 268:11 **VERIFIED** ("אף בשבת שאחר י״ט אומרים ברכה מעין שבע"), added.
- **fn16 (Rema OC 268:10, yachid)** — **CORRECTED** → Rema 268:8 **VERIFIED**: "ואין היחיד אומר אותה … מיהו אם היחיד רוצה להחמיר על עצמו יכול לאומרה בלא פתיחה ובלא חתימה" (268:10 = no ברכה מעין שבע in houses of chassanim and aveilim, **VERIFIED**).
- **fn17 (Tehillim 23)** — **VERIFIED** (23:4 "גם כי אלך בגיא צלמות לא אירא רע").
- **fn18 (Shemos 35:3)** — **VERIFIED**. Zohar reading **UNCERTAIN**.
- **fn19 (Sanhedrin 65b)** — **VERIFIED** (Sabbatyon; necromancer; the father's grave "does not emit smoke on Shabbat"). **CORRECTED** (body + note): "Turnusrufus tested it. The smoke was as Rabbi Akiva said" is not in the Gemara — removed.
- **fn20 (Zohar, מחלל שבת בפרהסיא)** — **UNCERTAIN** (not located; the draft's "לא ינוחו ולא ישקטו" is not the Rav's — his words are garbled in both transcripts).
- **fn21 (Tur OC 295)** — **VERIFIED**: "צועק הממונה על הרוחות חזרו לגיהנם שכבר השלימו ישראל את סדריהם"; ויהי נועם / קדושה דסידרא prolonged waiting for the "כנסיה אחרונה". Quote added; "כתינוק הבורח מבית הספר" re-attributed from "the Medrash" to a participant.
- **fn22 (Yesod VeShoresh HaAvodah)** — **UNCERTAIN** (not located). Body now gives the Rav's "it's a סתירה" between the Tur's last shul and the Yesod VeShoresh's "it depends on you", and the omitted "we'll keep רבינו תם for you".
- **fn23 (Reb Shmelke maaseh)** — **UNCERTAIN** (Chassidic tradition). Added Pesachim 50a **VERIFIED**: Rav Yosef b. R' Yehoshua ben Levi, "חלש ואיתנגיד … מאי חזית … עולם הפוך ראיתי, עליונים למטה ותחתונים למעלה" (the Rav's "Rav Yosef, I think" is right).
- **fn24 (Chofetz Chaim, "ליקוטי הלכות")** — **UNCERTAIN**: the Rav named no work; "ליקוטי הלכות" (editorial) removed. "SA OC ר״מ ב'" → **CORRECTED** to the Rav's "רמ״ב" (242); 242:1 checked — Ezra's Thursday laundering "מפני כבוד השבת", nothing on Thursday-night preparation — **UNCERTAIN**.
- **Search API** returned "Unsupported HTTP method"; all checks by text fetch.
- **Other (non-Sefaria) corrections in HTML (transcript-confirmed):** Hebrew date ה׳ → ו׳ תמוז (header + colophon); dedication "Reb Chaim Yishayel … his father-in-law Shlachter" → "Reb Chaim Yeshaya … his father-in-law (שווער)" ("Shlachter" = mis-hearing of shver) and XII "Reb Chaim Yishay" → Yeshaya; the friend's address "Reb Shloime" removed and a note added that the Rav first said "שמעון כהן" then "Reb Shlomo Kohen" (to be checked in the איגרת); Worms marked as the Rav's "I think", "a year earlier" removed from the Worms visit and the Rav's "makes no difference if it's true or not" added; XV rewritten — the Rav left לפניו נעבוד ביראה ופחד unanswered ("I'll have to look it up"), John's עדות was offered on the silence; "the Pshelelever Rebbe" (×5) → "a Rebbe in Boro Park" (recordings: "פאפא" / "p'lele"; not the Amshinover); "the Miami kehillah" (×2) → "the group" (nothing in the recording places the shiur in Miami); colophon notes the Sefaria check. Not changed in final MM but carried to the reviews and Sefer Edition: "two independent ראשונים, from two different families and two different countries" (overstatement), "post-Rishonim Sefardic mesorah" (R' Yehuda ben HaRosh is a Rishon), "structural" overuse, and the colophon's "PDF notes (Rabbi Ephrati's own handout)" (no handout found for this date).
- **Total:** 49 text replacements in the final-MM English HTML (about 22 body; notes 1, 5, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 19, 21, 22, 23, 24 rewritten or flagged; header date; colophon ×2). 8 CORRECTED (Rema 610:4 → MB 610:14 / Kitzur 131:7; SA 268:2 → 268:12 with quotation; MB s.k. 6 → 26; Rema 268:10 → 268:8; Rivash 336 withdrawn; Sefer Chasidim 776 withdrawn; Sanhedrin 65b "tested it" removed; SA "ר״מ ב'" → 242). 22 VERIFIED (Shabbos 24b; Tur OC 268; Pesachim 112b; Mishlei 20:27; Rema 610:4 (minhag); MB 610:14; Kitzur SA 131:7; Kesubos 103a; Yerushalmi Berachos 4:1 (arvis רשות); SA 268:8, 10, 11, 12; MB 268:19, 26; Rivash 40; Tehillim 23:4; Shemos 35:3; Sanhedrin 65b; Tur OC 295; Pesachim 50a). About 19 UNCERTAIN/not located (Rashi 24b text, Machzor Vitry, Shem HaGedolim, Ma'agal Tov/quarantine, Tosafos Kesubos 103, Shlosha Olamos, the Yerushalmi Kiddush reason, Sefer Chasidim siman, the Rivash Yom Tov passage, Zohar ×3, Yesod VeShoresh HaAvodah, Chofetz Chaim, SA 242 Thursday night, Kitzur on danger, Reb Shmelke maaseh). Transcript: the bilingual "WhatsApp Audio 2026-06-21 at 11.47.04 AM.txt" is primary; the Plaud "-transcript.txt" and "-Summary.txt" secondary (the summary is the source of "שמעון הכהן" throughout, "ירושלמי ברכות פ״ד ה״א" and "ריב״ש של״ו"; the Plaud's "p'lele of a rebbe" likely the source of "Pshelelever"); no Sofer.ai docx. Hebrew date 6 Tammuz 5786 is computed. Modified: final MM/2026-06-21 — מגן אבות, the Smile in the Aron, and Vihi Noam.html (original backed up at ~/tmpbuild/bak_2026-06-21.html). Hebrew twin (none found) / styled docx in final MM not changed.

---

## 2026-06-28 — וִיהִי נֹעַם, the Malach Duma, and the Three Goyrem Ra L'atzmo

- **fn1 (Zohar, Tanchuma, Rabbah, Mechilta, Tanna d'Vei Eliyahu — Gehinom at rest on Shabbos)** — **UNCERTAIN** (the Rav named the works, not the passages; the draft's guesses at Zohar Vayakhel / Tanchuma Ki Sisa not checked). Flag left in place.
- **fn3 (Tur OC 295, Duma and the last shul)** — **VERIFIED / CORRECTED** (wording, body + note): "לפי שהוא זמן חזרת רשעים לגיהנם ששבתו בשבת"; "כי ממתינין להם שיסיימו כנסיה אחרונה של ישראל תפלתם"; "הממונה על הרוחות" calls "חזרו לגיהנם שכבר השלימו ישראל את סדריהם". The draft's "ממתין עד כנסיה אחרונה" is the Rav's paraphrase. In the Tur the reshaim are the ones waited for, and the Tur never names Duma. Also verified: "לפי שהוא מזמור של ברכה שבו בירך משה לישראל" (the reason for ויהי נועם) and "ונוהגין באשכנז כשא״א ויהי נועם כגון שחל י״ט באמצע השבוע אז אין אומרים ג״כ סדר קדושה". Tur OC 293 checked and does not contain the passage.
- **fn4 (Tehillim 115:17)** — **VERIFIED**.
- **fn5 (Rashi Berachos 17a, Duma)** — **CORRECTED** (body + note) → Rashi Berachos 18b, ד״ה דלמא דומה — **VERIFIED** ("מלאך שהוא ממונה על המתים קדים ומכריז להו עכשיו יבא פלוני"). Rashi on 17a has no mention of Duma. The Rav said "daf yud-zayin".
- **fn6 (Yesod V'shoresh HaAvodah)** — **UNCERTAIN** (no chapter given; not checked).
- **fn7 (Tur's yahrtzeit "ד׳ תמוז ה׳ק׳")** — **UNCERTAIN**. The unsourced date was removed (body + note). The Rav: "Was it today? Did I just make that up?" and then "within three days of the yahrtzeit". Year now "c. 1340".
- **fn8 (Zohar, Hakdamah — three גורמים רעה לעצמם)** — **UNCERTAIN** (not located; the search API was unavailable).
- **fn9 (Pesachim 111b, hanging bread)** — **VERIFIED**: "If a food is hanging in one's house, it causes poverty"; "we said this only about hanging bread" (not meat or fish); also "Bread crumbs in the house cause poverty". The Rav said "daf קי״א".
- **fn10 (Ohr L'Tzion, the gannenet's hooks)** — **UNCERTAIN** (no siman; the Rav reported it hesitantly).
- **fn11 (Arizal on ככל היוצא מפיו יעשה; Bamidbar 30:3)** — Bamidbar 30:3 **VERIFIED**. Arizal **UNCERTAIN**.
- **fn12 (Bava Kamma 93a, אל תהי קללת הדיוט קלה בעיניך)** — **VERIFIED**.
- **fn13–15 (Chortkov / Zalman HaShoseik; Rav Zilberstein; "the Rizhyner")** — Maasiyos **UNCERTAIN** (no published source). **CORRECTED** (body VIII heading and paragraph, fn14, fn15, arc paragraph): the Rizhyner tikkun comes from the Sofer PDF's mis-hearing "What did the Rizhyner tell this kid". The Plaud transcript has "Rebbe Zitzchik Zilberstein". The tikkun is Rav Zilberstein's own, and "Rizhyner judging a Chortkover tikkun" cannot be right anyway (the Rizhyner was the father and grandfather of the Chortkover Rebbes). "Salman HaShosek" changed to זלמן השותק.
- **fn16 (Rashi Shemos 39:43)** — **VERIFIED** ("יהי רצון שתשרה שכינה במעשה ידיכם", ויהי נועם, one of the eleven mizmorim of תפלה למשה). Rashi Vayikra 9:23 also **VERIFIED** (the closing verse of תפלה למשה). Added to the body and note, because the Rav cited "the Rashi in Parshas Shemini".
- **fn17 ("the Gemara": Moshe continued into יושב בסתר at the Mishkan)** — **CORRECTED** (body + note) → Bamidbar Rabbah 12:3 — **VERIFIED**: Psalm 91 is Moshe's. R' Yochanan: when the Mishkan was erected and the Shechinah rested below, the mazikin ceased from the world. Reish Lakish on כלות/שכלו. The Midrash does not say outright that Moshe recited it that day.
- **fn18 (Shevuos 15b, שיר של פגעים)** — **VERIFIED** (Psalm 91; "some say … song of plagues", from 91:10). The Rav said "daf ט״ו".
- **fn19 (Sotah 49b)** — **CORRECTED** (h2, body, lead, note, arc) → Sotah 49a — **VERIFIED**: Rava, "each and every day is more cursed than the previous one". The world endures "by the sanctification … after 'And a redeemer shall come'" and by יהא שמיה רבא after study. The Rav said "מ״ט עמוד ב".
- **fn20 (Mishnah Berurah quoting the Abudraham, אין גאולה בלילה)** — MB 295:2 **VERIFIED** ("שמתחילין מואתה קדוש ואין אומרים ובא לציון גואל לפי שאין גאולה בלילה"). The Abudraham attribution is **UNCERTAIN** (it is not in the s"k as checked, and the Abudraham is not on Sefaria).
- **fn21 (Rema OC 295, ויתן לך)** — **VERIFIED**: when ויהי נועם is omitted (Yom Tov in the week) the סדר קדושה is omitted "but we do say ויתן לך" (Kol Bo).
- **fn22 (Berditchever, גאט פון אברהם)** — not a Sefaria item. **CORRECTED** (transcript): the mother who said it was a participant's, not the Rav's.
- **fn23 (R' Avraham Adadi, שו״ת ויקרא אברהם)** — **UNCERTAIN** (not on Sefaria).
- **fn24 (Ben Ish Chai)** — **UNCERTAIN** (no work named).
- **fn25 (Ya'avetz; Mishnah Berurah on Erev Pesach)** — MB 295:3 **VERIFIED** for Purim and for Yom Tov on Friday ("אפילו חל ביום וי״ו", "דבעינן שכל השבוע יהיה ראוי למלאכה"; added to the body). The s"k does not mention Erev Pesach or the Ya'avetz, so their location is **UNCERTAIN**.
- **XVIII (MB on standing for ויהי נועם)** — MB 295:1 **VERIFIED** ("ופסוק ויהי נועם צריך לאומרו מעומד"). **CORRECTED** (body): the "explicit" parallel to ופרוש / בואי כלה / מזמור שיר is the Rav's own comparison, not the MB's.
- **fn26 (a Rishon: יושב = awaiting)** — **UNCERTAIN** (not named).
- **fn27 (Machzor Vitry, besamim; "Gemara in ביצה ל״ב")** — **CORRECTED** (note + body) → Beitzah 16a — **VERIFIED** (Reish Lakish, נשמה יתירה, שבת וינפש). Machzor Vitry passage **UNCERTAIN**. Transcript corrections: the kashya is the Rav's own, not Rav Dan's. The Machzor Vitry is "we're going to talk about when we discuss Havdalah", not "two weeks ago" / "last week".
- **fn28 (Baal Shem Tov, the Bach / Sassover)** — **UNCERTAIN** (chassidish mesorah). **CORRECTED** (body + note): a participant told the window-and-bris story, with the Sassover. The Rav's own version is "the Baal Shem Tov said that the Bach…". The draft had merged them into a vision of the Bach. A chronology note was added (Bach d. 1640; Besht 1698–1760; Sassover d. 1807).
- **Search API** returned "Unsupported HTTP method"; all checks by text fetch.
- **Other (non-Sefaria) corrections in HTML (transcript-confirmed):**
  - Hebrew date י״ב → י״ג תמוז (header, V, fn7, colophon; computed: Rosh Chodesh Tammuz 5786 = 16 June).
  - V's yahrtzeit paragraph rewritten to the Rav's hedge.
  - III: the Amshinover was the Rav's own aside ("makes Havdalah on Tuesday"), not Rav Dan's question. The converse question is Rav Dan's (not Rav Yossi's), and it is answered per the Yesod V'shoresh. The Chofetz Chaim reference was kept.
  - II: the Hawaii passage was given the Rav's hedge.
  - XVII.D: Yom Tov on Friday added.
  - Colophon: the PDF is a Sofer.ai machine transcript ("Generated by Sofer.Ai", 20 pp.), not "Rabbi Ephrati's own handout". A line on the Sefaria check was added.
- **Total:** about 51 text replacements in the final-MM English HTML:
  - body: header, II ×2, III ×2, V ×2, VIII ×2, X ×2, XIII ×2, XVI, XVII.D, XVIII ×2, XXI ×4, XXII ×2, lead, arc ×2;
  - notes: 3, 5, 7, 15 rewritten; 14, 17, 27 edited; flags appended to 16, 17, 19, 20, 21, 25, 27, 28;
  - colophon ×2.

  6 CORRECTED: Sotah 49b→49a; Rashi Berachos 17a→18b; Tur OC 295 wording/Duma; "the Gemara"→Bamidbar Rabbah 12:3; Beitzah 32→16a; MB 295:1 parallel. 15 VERIFIED: Tehillim 115:17; Bamidbar 30:3; Pesachim 111b; Bava Kamma 93a; Rashi Shemos 39:43; Rashi Vayikra 9:23; Shevuos 15b; Sotah 49a; Tur OC 295; SA/Rema OC 295:1; MB 295:1, 2, 3–4; Beitzah 16a; Bamidbar Rabbah 12:3. About 16 UNCERTAIN/not located: Zohar/Midrashim of fn1; Yesod V'shoresh; Tur's yahrtzeit; Zohar Hakdamah; Ohr L'Tzion; Arizal; Chortkov maaseh; Zilberstein book; Abudraham; MB Erev Pesach and Ya'avetz; Vayikra Avraham; Ben Ish Chai; Geonim; Rishon on יושב; Machzor Vitry; Besht/Bach/Sassover.

  Transcripts: "WhatsAppAudio 2026-06-28 Tefilah Chabura - Motzoi Shabbos, Vehi Noam-transcript.txt" (Plaud, timestamped) is primary. "WhatsAppAudio 2026-06-28  tefilah_chabura___motzoi_shabbos__vehi_noam.pdf" is a second machine transcript of the same recording ("Generated by Sofer.Ai", 20 pp., Hebrew/Yiddish in Hebrew script), text extracted with pdftotext; it is better for names and dafim but is the source of the "Rizhyner" mis-hearing. "…-Summary.txt" is secondary. Hebrew date 13 Tammuz 5786 is computed.

  Modified: final MM/2026-06-28 — וִיהִי נֹעַם, the Malach Duma, and the Three Goyrem Ra L'atzmo.html (original backed up at ~/tmpbuild/bak_2026-06-28.html). The styled docx in final MM was not changed and is now stale.

---

## 2026-07-12 — קריאת שמע על המיטה, Mazikim, and the Machloikes on הַמַּפִּיל

*Backfill batch 20, 27 December 2026. Text fetches from Sefaria through WebFetch (some served as stored copies and returned as short excerpts); other sites named where used. Footnote numbers are those of the shiur HTML.*

- **fn1 (Rabbi Yehoshua ben Levi, "ברכות ה' ע״א")** — **CORRECTED** → Berachos **4b** — VERIFIED ("אף על פי שקרא אדם קריאת שמע בבית הכנסת, מצוה לקרותו על מטתו"). The Rav said "daf dalid omud beis". The mazikin line is Rabbi Yitzchak's, 5a — VERIFIED.
- **fn2 (Tehillim 4:5)** — **VERIFIED**; brought by Rabbi Yosei (added).
- **fn3 (Beis Yisrael)** — **UNCERTAIN**, not on Sefaria. **CORRECTED**: fourth Gerrer Rebbe, not third.
- **fn4 (Meiri, דעות כוזבות)** — **VERIFIED**, Meiri on Berachos **4b** (draft: 5a). He means false beliefs ("שלא יטעה באמונות השניות"); the remarks on depression are the Rav's, not "the Meiri's own language" — CORRECTED.
- **fn5 (Ben Ish Chai, killing the mazikin)** — **UNCERTAIN**. Compare Kaf HaChaim 239:4 (wiki.jewishbooks.org.il).
- **fn6, fn7 (Vilna Gaon)** — **UNCERTAIN**, no source given.
- **fn8 (Tosafos Berachos 2a)** — **VERIFIED**. **CORRECTED** (body): Rabbeinu Tam was Rashi's grandson, not great-grandson (Hebrew twin: "son").
- **fn9 (Rashi Berachos 2a)** — **VERIFIED** and **CORRECTED**: Rashi says the first parasha at bedtime suffices; the draft had him require all three.
- **fn10 (Mishnah Berurah 239:1)** — **VERIFIED** (כל הפרשיות for one who davened by day).
- **fn11 (Tosafos Chullin)** — **CORRECTED** (body 106 → **105a**) and **VERIFIED**; Tosafos himself applies the rule to bedtime Shema in the name of Rabbeinu Yehudah. Rambam Berachos 6:2 and 11:4 VERIFIED.
- **fn12 (Meiri, a brachah לקרוא את שמע)** — **CORRECTED**: on Berachos 2a the Meiri reports it from קצת גאונים for bedtime Shema and rejects it ("בטלה דעתם אצל רוב המפרשים"). The Rav's case (missed birchas krias shema) **UNCERTAIN**, not located.
- **fn13 (Teshuvos HaRambam)** — siman **182** added from two secondary sources (betmidrash.org.il; etzion.org.il); the teshuvah itself not seen — **UNCERTAIN**. Rambam Tefillah 7:1–2 VERIFIED.
- **fn14 (Tehillim 31:6; Berachos 5a, 57b)** — **VERIFIED**.
- **fn15 (Zohar)** — **UNCERTAIN**.
- **fn16 (Berachos 61b)** — **VERIFIED**.
- **fn17 (Rashi Bamidbar 23:24)** — **VERIFIED** and **CORRECTED**: Rashi names bedtime Shema explicitly, on לא ישכב.
- **fn18 (the operation's name)** — **CORRECTED** (not a Sefaria item): the operation named from this pasuk was June 2025, not July 2026. The Rav's "just last night started again" is about the renewed fighting.
- **fn19 (Rokeach)** — **UNCERTAIN**; parallel in Berachos 6a VERIFIED. The plea "start tonight" is the Rav's — CORRECTED.
- **fn20 (Meiri, סמוך)** — **VERIFIED**, Berachos 4b ("סמוך לשכיבתו", "דרך הדיוטות ובגלוי הראש"). MB 239:6 VERIFIED.
- **fn21 (248 words)** — **VERIFIED**, MB 239:1; SA/Rema 61:3. That אל מלך נאמן began with bedtime Shema: **UNCERTAIN**.
- **fn22 (women)** — Kaf HaChaim 239:3 seen (online text). Mishnah Berurah: cited second-hand (hidabroot.org) from Sha'ar HaTziyun 239:16 — **UNCERTAIN**; MB's own notes do not mention women.
- **fn23 (Berachos 60b)** — **VERIFIED**. It also gives the amount, שמע to והיה אם שמוע; "the Gemara does not specify" (XIV) CORRECTED.
- **fn24 (Ben Ish Chai after chatzos)** — **VERIFIED** (updated 29 December 2026; first logged as UNCERTAIN): שו״ת רב פעלים, part 1, Sod Yesharim 14, "וכן אפילו אם ישן אחר חצות אינו מברך המפיל… וכן המנהג פשוט" — HebrewBooks scan, https://hebrewbooks.org/pdfpager.aspx?req=1401&pgnum=212. The Rav's report is correct. Pekudei 12 (Sefaria) speaks only of omitting the Name for fear of hefsek.
- **fn25 (Kaf HaChaim's change of mind)** — **UNCERTAIN / not borne out**: at 239:7 the one who changed is the author of the יפה ללב, about saying the Name; at 239:8 the Kaf HaChaim holds that after chatzos there is no place for המפיל. Confirmed 29 December 2026 in the HebrewBooks scan, https://hebrewbooks.org/pdfpager.aspx?req=14420&pgnum=371.
- **fn26 (Rema 239:1)** — **VERIFIED** and **CORRECTED**: it concerns one who said Shema, not saving the brachah of המפיל.
- **fn27 (Mishnah Berurah on hefsek)** — **VERIFIED**, 239:2 and 239:4.
- **fn28 (Tosafos, sleeping in the sukkah)** — **CORRECTED**, the most serious error: Tosafos Berachos **11b** explains why there is NO brachah ("שמא לא יישן והוי ברכה לבטלה"). The draft said the reverse; the recording agrees with Tosafos.
- **Other corrections:** Hebrew date כ״ו → כ״ז תמוז (computed: Rosh Chodesh Av 5786 = 15 July); the Yiddish given as "the Rambam's own words" is the Rav's; garbled words (אבירה, שוישש, פור for "pure", הוא ילך, bein hasumin).

  Transcripts: "WhatsApp Audio 2026-07-12 at 10.55.20 AM-transcript.txt" (timestamped) and "-Full Transcript.txt". The "-Summary.txt" file is a copy of the transcript, so there was no summary. No Sofer.ai transcript for this date.

  Modified: both final MM HTML files for 2026-07-12 (English and Hebrew). The two styled docx files in final MM were not changed and are now stale.

---

## 2026-12-27 — קדושת כתר and טועמיה

*Weekly shiur, processed 29 December 2026. Sefaria through WebFetch; HebrewBooks through the connector (scanned text read on the page named). Footnote numbers are those of the shiur HTML.*

- **fn2 (קדושה עילאה / קדושה רבה)** — **VERIFIED (HebrewBooks)**, שער הכולל 40:4, hebrewbooks.org/pdfpager.aspx?req=16002&pgnum=87; Tur 286 on Sefaria. Zohar not opened.
- **fn3 (Arizal, neshamah yeseirah in stages)** — parallel **VERIFIED (HebrewBooks)**, ליקוטי אורות, hebrewbooks.org/pdfpager.aspx?req=51310&pgnum=161. Rav Chaim Vital's own words not opened — **UNCERTAIN**.
- **fn4, fn8, fn26 (Aruch HaShulchan 286:2–3)** — **VERIFIED** (Sefaria; hebrewbooks.org/pdfpager.aspx?req=67694&pgnum=136).
- **fn5 (Tosafos Sanhedrin 37b)** — **VERIFIED**.
- **fn6 (six wings, קדוש)** — **CORRECTED**: Yeshayahu 6:2–3, not Yechezkel; ברוך כבוד is Yechezkel 3:12.
- **fn7 (Kol Bo)** — **VERIFIED (HebrewBooks)**, hebrewbooks.org/pdfpager.aspx?req=42483&pgnum=87.
- **fn8 (Chullin)** — **CORRECTED** 91a → **91b**, VERIFIED.
- **fn9 (Arizal spread כתר)** — **UNCERTAIN**, the Rav's account.
- **fn11, fn14 (dates)** — general reference works (Wikipedia): Rav Ashi d. c. 427; Yazdegerd II 438–457; Mar bar Rav Ashi d. 468. The Rav's "end of Mar bar Rav Ashi's life" does not fit these dates; noted in the text.
- **fn12, fn16, fn19 (אגרת רב שרירא גאון)** — **VERIFIED**: decree against Shabbos, the serpent, טביומי. No mention of שמע.
- **fn13 (Bava Basra 12b, Maharsha)** — **VERIFIED**.
- **fn15 (Shabbos 21b, Rashi)** — **VERIFIED**.
- **fn17 (decree on שמע)** — **VERIFIED**, Shibbolei HaLeket 45; Beis Yosef 423. "Rav Nachman bar Avuh" of the recording: probably Rav Nachman bar Rav Huna.
- **fn18 (why Musaf)** — Rav Sar Shalom Gaon **VERIFIED as quoted** in משאת כפי 8, hebrewbooks.org/pdfpager.aspx?req=52522&pgnum=51. The soldiers discovering the hidden שמע: **UNCERTAIN**, not located.
- **fn19 (midday / night)** — source has midday. The bite: not located.
- **fn20 (Tur 46)** — **VERIFIED**.
- **fn21 (כתר = 620)** — arithmetic **VERIFIED**. Attribution to the Abudraham disputed: hebrewbooks.org/pdfpager.aspx?req=13066&pgnum=153 (Recanati, Yisro).
- **fn23 (the watch)** — **VERIFIED (HebrewBooks)**, עשר צחצחות no. 42, hebrewbooks.org/pdfpager.aspx?req=43372&pgnum=27.
- **fn24 (Yerushalmi Berachos 2:4)** — **CORRECTED** names: Shmuel (chicks), R' Bun bar Chiya (rows).
- **fn25 (Yesod V'shoresh HaAvodah)** — **UNCERTAIN**, words not located.
- **fn27 (R' Yonasan Eybeschutz and the fish)** — story **VERIFIED** in a modern collection, hebrewbooks.org/pdfpager.aspx?req=60823&pgnum=36. Birthplace: Kraków in reference works.
- **fn28 (tasting)** — Shibbolei HaLeket 82 and Kol Bo **VERIFIED**; Machzor Vitry 191 as quoted, hebrewbooks.org/pdfpager.aspx?req=64137&pgnum=105.
- **fn29, fn30 (Shabbos 118a, 23b)** — **VERIFIED**.
- **fn31 (Magen Avraham 250:1, MB 250:2)** — **VERIFIED**; שער הכוונות as quoted.
- **fn32 (Minchas Elazar)** — **VERIFIED (HebrewBooks)**, נימוקי אורח חיים 250, hebrewbooks.org/pdfpager.aspx?req=7949&pgnum=114.
- **fn33 (ברכה אחרונה)** — Chavos Yair 160, second-hand only, hebrewbooks.org/pdfpager.aspx?req=21315&pgnum=39 — **UNCERTAIN**.
- **fn34 (Shulchan Aruch 249:2)** — **VERIFIED**; the prohibition is on a meal not usual on weekdays (wording added).
- **fn35 (Noda BiYehudah)** — story **VERIFIED (HebrewBooks)**, hebrewbooks.org/pdfpager.aspx?req=7181&pgnum=373; Bereishis Rabbah 19:12 **VERIFIED**.
- **fn36 (mekubalim)** — **UNCERTAIN**, not located.

  Transcripts: Sofer.ai (primary), Plaud transcript, Plaud summary. Editorial Review corrections applied to English and Hebrew.

---
