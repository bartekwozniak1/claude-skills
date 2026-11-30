---
name: landing-pages
description: "Buduje landingi produktowe i SEO, które wyglądają na projektowane pod temat, dowodzą produktu jego prawdziwym UI i wytrzymują skalę wyszukiwarek. Zebrane z ponad 100 landingów dla B2B SaaS. Obejmuje research fraz przed budową, osadzanie prawdziwego produktu zamiast zrzutów i filmów, zasady copy, układy, które się nie powtarzają, sprawdzone treści dowodowe, narzędzia na stronie z kodu produkcji, serwowanie statyczne, kontrole buildu i równoległą pracę kilku agentów. Użyj, gdy budujesz, przebudowujesz albo oceniasz landing, stronę niszową lub SEO, stronę wzoru albo całą serię. Triggery: landing, LP, strona SEO, nisze, hero, strona sprzedażowa, wzór pisma, „zrób to mniej szablonowo”, „wygląda na vibecoded”."
---

# Landingi, które wyglądają na projektowane, dowodzą produktu i łapią ruch

Te zasady pochodzą z ponad 100 opublikowanych landingów: strony głównej, stron niszowych pod konkretne problemy i stron wzorów. Każda reguła istnieje, bo kiedyś jakaś strona ją złamała i właściciel ją odrzucił.

Cel: gość wchodzi z wyszukiwarki, w kilka sekund widzi **prawdziwy produkt**, który rozwiązuje **jego problem**, ufa temu, co czyta, i zakłada konto. Strona, która jest tylko ładna, przegrywa. Strona, która łapie ruch, ale wygląda jak szablon, też przegrywa.

---

## 1. Research przed budową

**Najpierw zmierz popyt. Nie ufaj frazie, którą lubi founder.**

- Zanim wybierzesz tematy, pobierz prawdziwe miesięczne wolumeny z narzędzia do słów kluczowych. Intuicja co do fraz zwykle się myli.
- Frazy „AI do X”, „najlepsze AI do X” i „generator X” mają zwykle prawie zero wyszukiwań. Ruch leży na **frazach problemu** (nazwa sprawy, przepisu, formularza) i na frazach **„<pismo> wzór”**.
- Strona celuje więc we frazę problemu. „AI” jest wyróżnikiem w tytule, nie słowem kluczowym.
  - Wzór tytułu: `<problem albo pismo> – <co dostajesz> <rok> | <Marka>`, najwyżej około 70 znaków.
- Stawka CPC mówi, kto szuka. Wysoki CPC to zwykle profesjonaliści z budżetem. Niski CPC to często osoby prywatne.
- Pytania do FAQ i sekcji pobocznych bierz z podpowiedzi wyszukiwarki i z „Podobnych pytań”.
- **Buduj stronę tylko tam, gdzie produkt naprawdę ma funkcję.** Zapisz pominięte tematy i powód („brak funkcji”, „dane jeszcze niezaładowane”). Strona, która obiecuje brakującą funkcję, kosztuje więcej zaufania, niż daje ruchu.

Wynik tego kroku: lista tematów z frazą główną, frazami pobocznymi, wolumenem, intencją i funkcją produktu, która na nią odpowiada.

---

## 2. Pokaż prawdziwy produkt, nie jego obrazki

**Osadzaj prawdziwe UI. Nie używaj zrzutów, zdjęć stockowych ani renderowanych filmów.**

- Nagraj prawdziwe ekrany produktu jako DOM (HTML i CSS na każdy krok) i odtwórz je na stronie, trochę szybciej niż na żywo. Tekst jest ostry, przewija się i wygląda jak produkt, a nie jak nagranie.
- Nagrywaj na **atrapie backendu**, bez żadnych wywołań płatnych API modeli. Odpowiedzi i pisma do dema napisz sam, w sesji, i zapisz jako fixtures.
- Użyj konta demo z realistycznymi, ale zmyślonymi danymi. Nigdy nie używaj danych prawdziwego klienta.
- Zacznij demo od momentu, który się liczy. Pomiń konfigurację, ładowanie i wszystko, co „zajmuje czas i nic nie pokazuje”.
- Długie, gęste sekcje dziel na **kroki przy przewijaniu**: widać jeden krok naraz, a strona przewija się przez kolejne.
- Gdy osadzasz pojedynczy element (jedną kartę, jeden panel, jedną stronę pisma), osadź tylko ten element z nagrania we właściwym kroku, nie całe okno aplikacji.
- Wykres interaktywny jest lepszy od obrazka wykresu: punkt na wykresie otwiera to, co za nim stoi.

Nie podpisuj dema zdaniami typu „prawdziwy widok, przyspieszony” albo „dane przykładowe”. Nic nie wnoszą i psują widok.

---

## 3. Zasady copy

**Pisz, co klient dostaje, a nie jak to działa w środku.**

- Nie ujawniaj mechanizmu. Bez modeli, potoków, „kod liczy”, „nasz indeks”, „te połączenia są w bazie”. Konkurencja też czyta landingi.
- Podmiotem zdania jest produkt albo wynik („W odpowiedzi stoi…”, „<Marka> daje…”), nie „asystent” ani „AI”.
- Opis funkcji pisz ogólnie. Konkretną sprawę niesie demo. Nie powtarzaj w opisie szczegółów sprawy (numeru znaku, nazwiska klienta).
- Nagłówki są rzeczowe. Bez aforyzmów i sprytnych haseł („Prawnik ma myśleć o sprawie, nie szukać sygnatury” — odrzucone).
- Zakaz zwrotów, które brzmią jak wygenerowane: „słowo w słowo”, „jednym kliknięciem”, „bez żargonu”, „bezproblemowo”, „potężny”, „pytasz tak, jak opowiada klient”.
- Pierwsze zdanie każdej odpowiedzi w demie od razu odpowiada. Nigdy nie zaczyna się od „Krótko:”.
- Porównuj uczciwie. Jeśli ogólne czaty konkurencji mają wyszukiwarkę, nie pisz, że „odpowiadają z pamięci treningowej”. Nazwij swoją prawdziwą przewagę.
- Mikrocopy prosto i rzeczowo: „Stan prawny na 25.11.2026. Pełny tekst jest w bibliotece.”

---

## 4. Układ: projektowany pod temat, nigdy szablon

**Żadnych zwykłych siatek kart. Żadnych dwóch kart z cytatem obok siebie.**

- Każdą sekcję z treścią projektuj pod motyw strony. Układy, które przeszły przegląd: oś czasu z okładkami dzienników urzędowych, warstwy ziemi przy prawie gruntowym, pytanie po lewej i kartka źródła po prawej z zaznaczonym zdaniem, arkusz z pieczątką, liczby jako wielkie cyfry, grzbiet z odgałęzieniami.
- **Układy nie powtarzają się** na stronie ani między stronami jednej serii. Prowadź słownik układów na stronę i sprawdzaj go przy budowie kolejnej.
- Każda strona ma jeden **pas z wielkim tytułem** (sekcja na całą szerokość z ogromnym hasłem albo liczbą). Każdy pas wygląda inaczej, żeby żaden nie spowszedniał.
- Trzymaj paletę marki. Kolor motywu tylko wtedy, gdy naturalnie pasuje do tematu. Odrzucaj kolory o złym znaczeniu (np. czerwony przy prawie karnym).
- Ciemne pasy potrzebują prawdziwego kontrastu: jasne karty na ciemnym tle, nigdy półprzezroczyste ciemne karty, które się zlewają.
- Wizualizacja potrzebuje struktury: osi, torów, czasu. Luźne węzły z przypadkowymi kreskami wyglądają na „vibecoded” i odpadają.
- Nie każda funkcja na każdą stronę. Wybierz dwie albo trzy, które odpowiadają na ten temat.
- Długi poradnik idzie pod koniec, przed listą powiązanych stron, nie w środek historii sprzedażowej.
- Nawigacja po krokach: linia z numerem. Pigułki z numerami odpadły.

---

## 5. Dowód: treść, która łapie ruch i buduje zaufanie

**Każde twierdzenie da się sprawdzić, a ty sprawdzasz je przed publikacją.**

- Pokaż prawdziwy wynik produktu: gotowe pismo, arkusz, wypełniony formularz. Na stronie wzoru postaw pełny tekst wzoru jako HTML. To jest treść pod SEO.
- Kluczowy przepis albo źródło cytuj dosłownie, z linkiem do źródła, który otwiera się w **nowej karcie**.
- Dodaj dwa albo trzy dosłowne cytaty z autorytatywnych źródeł (np. orzeczeń) z linkami do ich publicznych stron. Sprawdź, czy cytat to własne zdanie źródła, a nie streszczenie cudzego stanowiska.
- Fakty bierz ze źródła, nigdy z pamięci modelu. Przepisy się zmieniają. Data albo próg z pamięci w końcu będzie zły.
- Każdy cytat, identyfikator, liczbę i link sprawdź w bazie albo w żywym źródle **przed** publikacją. Sprawdzarka linków używa GET z User-Agentem przeglądarki, bo HEAD często daje fałszywe błędy.
- FAQ odpowiada na prawdziwe pytania (z podpowiedzi i „Podobnych pytań”) i ma dane strukturalne FAQ (JSON-LD).
- Dodaj okruszki i linki do powiązanych stron w obrębie publikowanego zbioru.
- Liczby, które się starzeją (stawki, kursy, kwoty roczne), trzymaj w jednym miejscu, żeby odświeżenie było jednym buildem.

---

## 6. Narzędzia na stronie z kodu produkcji

- Kalkulator albo sprawdzarka na stronie używa **tego samego modułu co produkt**, zbundlowanego dla przeglądarki (np. esbuildem). Nie przepisuj logiki pod landing. Dwie implementacje się rozjadą.
- Bundluj tylko potrzebny moduł, nie cały rejestr.
- Stawki i tabele trzymaj w pliku JSON obok bundla. Nowa stawka to nowy build. Zapisz to w README strony.
- Publiczne dane na żywo (np. oficjalne API kursów walut) mogą ładować się w przeglądarce, gdy API jest darmowe i stabilne.

---

## 7. Serwowanie w skali wyszukiwarki

**Serwuj statyczne pliki. Nigdy nie wołaj funkcji ani bazy przy każdym wejściu.**

- Publiczne strony dla botów to statyczny HTML na CDN. Strona renderowana na żądanie przez funkcję serverless z zapytaniami do bazy wygląda na tanią, ale nie jest. Jednej nocy crawlery przeszły około 109 tys. stron, w szczycie około 11 na sekundę, aż skończyły się kredyty hostingu.
- Nigdy nie wystawiaj długiego ogona stron `noindex`. Boty i tak go przejdą. Linkuj tylko w obrębie publikowanego zbioru. Wszystko inne to statyczne 404.
- Duże zbiory wypuszczaj partiami przez sitemapę. Nie kasuj katalogu buildu, zanim Search Console nie przeczyta sitemapy.
- Raz opublikowany slug się nie zmienia.

---

## 8. Build i kontrole

Strony buduj z danych, nie ręcznie:

- Jeden builder na serię, z folderem na stronę (teksty, wybór układu, scenariusz dema, źródła) i wspólnym kitem (nawigacja, cennik, FAQ, stopka, style, odtwarzacz).
- Builder przerywa albo ostrzega przy: niezbilansowanych `<div>` (jeden nadmiarowy znacznik zamykający wyłączył kiedyś skrypty cennika), martwych linkach, cytatach niezgodnych ze źródłem i powtórzonym układzie.

Kontrole przed publikacją:

- **Telefon:** bez poziomego przewijania na szerokości telefonu. Obrócone ozdobniki (`::before` i `::after`) wypychają stronę w bok, więc je przytnij (`overflow-x: clip` na sekcji). Szerokie elementy, np. strony pisma, potrzebują jawnego skalowania i `overflow: hidden`.
- **Animacje wejścia:** animuj `transform`, nie `opacity: 0 → 1`. Animacja przezroczystości zostawia elementy niewidoczne na zrzutach i u części crawlerów.
- **Osadzone ramki:** daj scenie stałe `aspect-ratio`, inaczej pod demem zostaje puste pole.
- **Leniwa treść w nagraniach:** przed zapisem kroku czekaj na ostatni element (ostatnią linię, leniwy blok), inaczej nagranie pokaże wersję zapasową.
- Obejrzyj wyrenderowaną każdą stronę na komputerze i na telefonie, zanim uznasz ją za gotową.

---

## 9. Wiele stron równolegle

- Podziel serię na paczki po około 15–17 stron. Każdy agent albo sesja dostaje jedną paczkę.
- Każdy agent pracuje we **własnym worktree**, z własnym builderem, własnym katalogiem wyników, własną kopią rejestratora i własnymi portami. Wspólne narzędzia kopiuje, a nie edytuje w miejscu, żeby dwóch agentów nigdy nie pisało do jednego pliku.
- Wspólne pliki (sitemap, przekierowania) dostają wiersze paczki jednym blokiem na końcu, po rebase.
- Commituj lokalnie, dopóki właściciel nie obejrzy. Potem publikuj.
- Uwagi właściciela do jednej paczki od razu przekaż wszystkim pozostałym. Uwaga do paczki 1 to reguła dla paczki 2.

---

## 10. Pętla recenzji z właścicielem

- Na stronie głównej daj dwa albo trzy warianty na sekcję (A/B/C) na jednej stronie podglądu z `noindex`. Właściciel wybiera dla każdej sekcji osobno. Zapisz wybory w pliku, żeby końcowy build dał się odtworzyć.
- Każdą uwagę zapisz jako regułę z datą (plik decyzji). Odrzucenia są tak samo ważne jak akceptacje: zapisz, co odpadło i dlaczego.
- Licz się z tym, że właściciel zmieni zdanie między rodzajami stron. Reguła dla stron niszowych może różnić się od reguły dla strony głównej. Zapisz zakres każdej reguły.

---

## Lista kontrolna przed publikacją

**Research**
- [ ] Fraza główna ma zmierzony wolumen. „AI do X” nie jest słowem kluczowym.
- [ ] Produkt naprawdę ma funkcję, którą strona obiecuje.

**Dowód produktu**
- [ ] Demo to prawdziwe UI nagrane na atrapie backendu, bez płatnych wywołań modeli.
- [ ] Demo zaczyna się tam, gdzie zaczyna się wartość, bez konfiguracji i czekania.
- [ ] Bez podpisów o samym demie.

**Copy**
- [ ] Bez mechanizmu, bez „asystenta”, bez szczegółów sprawy w opisach.
- [ ] Bez zwrotów brzmiących jak wygenerowane i bez haseł w nagłówkach.
- [ ] Odpowiedzi w demie nie zaczynają się od „Krótko”.
- [ ] Porównania są uczciwe.

**Układ**
- [ ] Bez zwykłej siatki kart i bez dwóch kart z cytatem obok siebie.
- [ ] Układy nie powtarzają się na stronie ani w serii.
- [ ] Jeden pas z wielkim tytułem, inny niż na pozostałych stronach.
- [ ] Ciemne sekcje mają kontrast. Wizualizacje mają osie albo tory.

**Treść dowodowa**
- [ ] Każdy cytat, liczba i link sprawdzone w źródle przed publikacją.
- [ ] Kluczowe źródło zacytowane dosłownie, link otwiera się w nowej karcie.
- [ ] FAQ z JSON-LD, okruszki, powiązane linki w obrębie publikowanego zbioru.
- [ ] Starzejące się liczby spisane na następne odświeżenie.

**Serwowanie i kontrole**
- [ ] Statyczny HTML, bez funkcji i bazy przy wejściu, bez ogona `noindex`.
- [ ] Bez poziomego przewijania na telefonie. Bez animacji samej przezroczystości.
- [ ] Kontrole buildera przechodzą (znaczniki, linki, cytaty, układy).
- [ ] Strona obejrzana po wyrenderowaniu na komputerze i na telefonie.
