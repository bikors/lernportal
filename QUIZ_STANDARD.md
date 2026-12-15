# Štandard interaktívnych testov

## Pedagogické pravidlá
- Zadania podľa aktuálneho učiva, primerané veku a úrovni rakúskej Mittelschule.
- Všetky otázky a správne odpovede skontrolovať; nesprávne možnosti musia byť jednoznačne nesprávne.
- Pri opravách gramatiky cieliť na opakované chyby: Groß- und Kleinschreibung, das/dass, články a koncovky, zhoda, čiarky a priama reč.
- Počet úloh podľa zadania, nie pevne 40. Pri slovíčkach z fotografie zahrnúť všetky požadované čitateľné položky.
- Test je tréning, nie oficiálna klasifikácia. Nepriraďovať školské známky bez dohodnutých hraníc.

## Používateľské rozhranie
- Zachovať jednoduchý vzhľad: svetlé pozadie, tmavomodré hlavné tlačidlá, karty, čitateľný text, veľké dotykové plochy (existujúce 52–54 px), responzívny viewport.
- Relatívne odkazy kompatibilné s podadresárom /lernportal/.
- Zobraziť počet otázok, pokrok a návrat na hlavnú stránku.
- Správne riešenia až po vyhodnotení. Výsledok: počet bodov, celkový počet a percentá; zelená/červená plus textové označenie.
- Možnosť opakovania; pri písaných odpovediach zachovať opakovanie iba chýb.
- Žiadne povinné mená, prihlasovanie, časový limit ani sieťové odosielanie výsledkov.
- Nezverejňovať osobné údaje.

## Existujúce typy
### Multiple choice
Vzor: grammatik-d.html. Pole Q: [téma, otázka, možnosti oddelené znakom |, index správnej možnosti od 0]. Aktuálne tri možnosti a pevné poradie. Pri nových testoch rozložiť správne odpovede medzi pozície; náhodné poradie je možné, ak sa správny index zachová. Jedna odpoveď na otázku, pred vyhodnotením vyžadovať všetky odpovede, po vyhodnotení uzamknúť výber.

### Písaný preklad
Vzor: english-vocabulary-01.html. Pole WORDS: [nemecké zadanie, anglické akceptované varianty oddelené znakom |]. Náhodné poradie pri každom štarte. Porovnávať s explicitne definovaným zoznamom variantov.
- Aktuálny normalizátor ignoruje veľkosť písmen, krajné a viacnásobné medzery, rozdiel medzi typografickým a rovným apostrofom a koncové .!?
- Pri slovesách s predponou „to “ je možné použiť aj infinitív bez „to“. Pri teste, kde je tento tvar predmetom učiva, pravidlo upraviť a jasne oznámiť.
- Preklepy neuznávať automaticky. Synonymá povoliť len po pedagogickom rozhodnutí; pri nejednoznačnom zadaní doplniť kontext.
- Nastaviť autocomplete/autocorrect/autocapitalize na off a spellcheck=false; iPad alebo školská politika nemusí všetky nastavenia rešpektovať.
- Pri chybe zobraziť správny tvar; opakovanie iba chýb vyhodnocovať voči počtu aktuálnych otázok.
- Pri teste pravopisu v nemčine nesmie normalizácia odstrániť rozdiel veľkých a malých písmen, ak sa práve ten testuje.

## Kontrola pred publikovaním
- Počet otázok, unikátnosť zadania, platný kľúč a všetky alternatívy.
- HTML/JS syntax, správne escapovanie úvodzoviek a diakritiky, žiadne chýbajúce zdroje.
- Všetky správne = 100 %, všetky nesprávne = 0 %, zmiešané odpovede = správny počet bodov.
- Prázdne odpovede, zmena výberu, opakovaný štart, nulový počet chýb, opakovanie jedinej chyby.
- Klávesnica iPadu, posun stránky, dotykové ovládanie, relatívne odkazy.
- Existujúce testy musia zostať dostupné. Zaznamenať, čo bolo reálne testované a čo ešte nie.
