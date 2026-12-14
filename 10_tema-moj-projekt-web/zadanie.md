# cisteauto – mobilné čistenie áut na Orave

## 1. Účel

Jednostránkový web pre mobilné čistenie a tepovanie áut na celej Orave (najmä okresy Tvrdošín, Námestovo a okolie). Zákazník si na webe pozrie ponúkané balíky služieb, zistí ako služba funguje, prezrie si ukážky prác pred/po a jednoducho si objedná termín cez objednávkový formulár (prípadne zavolá na kontaktné číslo).

*(Poznámka: Recenzie v prvej verzii webu nebudú.)*

## 2. Hlavný návštevník stránky a CTA

- **Návštevník:** Majiteľ auta z Oravy, ktorý chce príležitostne alebo pravidelne vyčistiť auto priamo u seba (doma alebo v práci) bez toho, aby ho musel voziť do čistiarne či umyvárky.
- **Hlavné CTA (primárna akcia):** Vyplniť a odoslať objednávkový formulár.
- **Sekundárne CTA:** Zavolať na telefónne číslo `XXX`.
- **Tón komunikácie:** Jednotný – vykanie zákazníkovi, vecný a zrozumiteľný jazyk.

## 3. Používateľské príbehy *(doladia sa neskôr)*

1. Ako majiteľ auta chcem vidieť ponúkané balíky služieb.
2. Ako nový potenciálny zákazník chcem vidieť realizované práce (pred/po).
3. Ako návštevník stránky chcem vedieť, čo všetko ponúkate a ako si službu objednám alebo vás kontaktujem.

## 4. Štruktúra sekcií

- [ ] Hlavička (logo + navigácia + odkaz na objednávku)
- [ ] Hero sekcia s 1 hlavným CTA (prechod na objednávkový formulár)
- [ ] Balíky služieb (konkrétne balíky s veľkými fotkami áut)
- [ ] Ako to funguje (prídeme za vami, vlastná voda a elektrina, garáž nie je potrebná)
- [ ] Medzi-CTA (výzva na vyplnenie formulára)
- [ ] Cenník (prehľad cien pre jednotlivé balíky / veľkosti áut)
- [ ] Fotografie pred/po (interaktívna galéria)
- [ ] Časté otázky (FAQ – schnutie, čas trvania, počasie, prístup k autu)
- [ ] Objednávkový formulár (polia: meno, telefón, obec/mesto, typ auta, vybraný balík, preferovaný termín/poznámka)
- [ ] Kontakt + päta *(presné firemné údaje, otváracie hodiny a sociálne siete sa doplnia neskôr)*

## 5. Kľúčové benefity a logistika (dôvera zákazníka)

- **Bez starostí pre zákazníka:** Vlastný prívod vody a elektriny zabezpečíme sami, zákazník nemusí nič pripravovať.
- **Kdekoľvek:** Garáž ani prístrešok nie sú potrebné – čistíme priamo na dvore či parkovisku.
- **Mobile-first prístup:** Web musí byť prehľadný a rýchlo použiteľný predovšetkým na mobile (jednoduché listovanie balíkov a vyplnenie formulára).

## 6. Postup tvorby webu

1. Pôjdeme postupne krok po kroku.
2. Najprv logo a dizajn (vizuál sa bude riešiť v ďalšom kroku), až potom kódovanie.
3. Sekcie budeme tvoriť postupne.
4. Prvá verzia bude statická: bez prihlasovania, online platby kartou a bez reálneho odosielania formulára na server.
5. Pre fotky a ukážky v prvej verzii použijeme zástupné fotky.

## 7. Inšpirácia

- Web: https://www.formula1.com/
- Z inšpirácie si zoberieme **len farebnú paletu** (bez preplnenia informáciami). Vizuál a konkrétne spracovanie sa budú riešiť neskôr.

## 8. Technické požiadavky

- Web v **HTML + CSS**.
- **JavaScript** použijeme na:
  - interaktívnu galériu pred/po fotiek,
  - klientskú kontrolu (validáciu) polí formulára a zobrazenie potvrdzujúcej hlášky po odoslaní (bez reálneho odoslania na server).
