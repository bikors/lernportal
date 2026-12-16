# Lernportal – projektový kontext

Stav: 2026-12-16, verzia 1.0 (pracovné označenie, nie Git tag).

## Cieľ
Jednoduchá rodinná vzdelávacia platforma pre žiakov rakúskej Mittelschule. Interaktívne cvičenia majú nahradiť tlačené testy tam, kde to dáva pedagogický zmysel. Pracovným jazykom s rodičom je slovenčina; zadania pre žiakov sú spravidla v nemčine, pri angličtine podľa učiva.

## Prostredie a architektúra
- Repozitár: https://github.com/bikors/lernportal
- Produkcia: https://bikors.github.io/lernportal/
- Verejný GitHub repozitár, vetva main, GitHub Pages z koreňa vetvy.
- Statické samostatné HTML stránky s vloženým CSS a JavaScriptom. Bez serverovej logiky, databázy, prihlasovania, build procesu či externých knižníc.
- Cieľové zariadenia: školské iPady a PC; prioritou je dotykové ovládanie a Safari.
- HTML prílohy v školskom Outlooku/OneDrive nefungovali spoľahlivo (náhľad, JavaScript, spam). Distribuovať HTTPS odkazy, nie HTML prílohy.
- Rodič potvrdil fungovanie portálu na PC a následne fungovanie anglického testu; nejde o formálny multiplatformový test.

## Aktuálne moduly
| Súbor | Funkcia |
|---|---|
| index.html | Hlavná stránka, odkazy Deutsch a Englisch, placeholder Mathematik |
| grammatik-d.html | 40 otázok, tri možnosti, bodovanie a farebné opravy, opakovanie celého testu |
| grammatik-e.html | 48 otázok, záverečné opakovanie pred Schularbeit, výber odpovedí |
| english-vocabulary-01.html | 38 prekladov DE → EN, písanie, náhodné poradie, opakovanie iba chýb alebo celého testu |

Výsledky sú v pamäti aktuálnej stránky; obnovenie stránky ich môže vymazať. Neodosielajú sa rodičovi ani na server. Správne odpovede sú súčasťou verejného zdrojového kódu; nejde o zabezpečený skúškový systém.

## Pracovný postup pre AI asistenta
1. Načítaj README.md, PROJECT_CONTEXT.md, QUIZ_STANDARD.md, CHANGELOG.md, ROADMAP.md a relevantné aktuálne zdrojové súbory.
2. Rozlišuj bežnú tvorbu obsahu od zmeny architektúry. Pri bežnom teste použi existujúci funkčný vzor.
3. Pri zadaní z fotografie prepíš všetky čitateľné položky, over preklady a označ nejasnosti. Nevymýšľaj neviditeľný obsah.
4. Pridaj samostatný test s jedinečným názvom a aktualizuj príslušnú sekciu index.html. Zachovaj všetky existujúce odkazy a moduly.
5. Pred zápisom existujúceho súboru načítaj aktuálnu verziu a SHA. Používaj malé, zrozumiteľné commity; neprepisuj nesúvisiaci kód.
6. Skontroluj počet úloh, kľúč, okrajové prípady a funkcie vyhodnotenia. Po zápise over obsah repozitára; odlišuj úspešný commit, nasadenie Pages a skutočný test na zariadení.
7. Pri relevantnej zmene aktualizuj CHANGELOG.md a prípadne ďalšiu dokumentáciu.
8. Poskytni priamy odkaz na test. E-mail pošli iba na výslovnú požiadavku, cez dostupné prepojenie; adresy získaj zo súkromného kontextu alebo od používateľa.

## Súkromie
Repozitár aj web sú verejné. Nikdy sem neukladaj mená detí, školské e-mailové adresy, identifikátory, fotky zošitov, individuálne výsledky, prihlasovacie údaje ani osobné poznámky. Nepoužívaj analytiku ani externé sledovanie. Bez výslovnej dohody nezavádzaj serverový zber údajov. Pri budúcom ukladaní výsledkov najprv navrhni súkromie, prístupové práva a uchovávanie údajov.

## Hranice
Nezavádzaj komplikovaný framework alebo backend len pre pridanie jedného testu. Nepovažuj plánované funkcie za implementované. Zachovaj samostatné písanie slohov a ďalšie úlohy, pri ktorých je rukopis súčasťou učiva.
