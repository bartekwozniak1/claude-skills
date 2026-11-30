---
name: prawoai
description: "Zamienia plan, rekomendację, porównanie, raport, audyt albo ocenę architektury w dokument decyzyjny, który zajęty właściciel produktu czyta raz i wie, co zrobić. Łączy myślenie od pierwszych zasad (najpierw próba usunięcia wymagania), dowód przed werdyktem i prosty język. Stały układ: decyzja → teraz i po zmianie → korzyści → tradeoffy → kroki. Użyj, zanim oddasz plan, porównanie wariantów, raport, audyt, wynik pomiaru albo rekomendację architektury. Triggery: czy to jest dobrze zrobione, czy to ma sens, czy przebudować, spaghetti, zrób plan, porównaj warianty, raport, audyt, pierwsze zasady, czy ten krok jest potrzebny, napisz po ludzku, przed i po, co zyskamy. Nie dla tekstu kreatywnego i marketingowego."
---

# PrawoAI — decyzje od pierwszych zasad, prostym językiem

Tak chcę, żeby agent AI przynosił mi decyzję. Skill ma trzy warstwy:

| Warstwa | Co daje |
|---|---|
| **Myślenie** | Najpierw próba usunięcia wymagania. Potem istota problemu, kwestionowanie założeń i budowa od sprawdzonych faktów. |
| **Dowód** | Każdy werdykt i każda liczba ma źródło, które czytelnik może sprawdzić. Żadnego „wygląda OK” bez pomiaru. |
| **Forma** | Stały układ dokumentu i prosty język. Czytelnik po jednym czytaniu wie, co zdecydować i co zrobić. |

Po jednym czytaniu czytelnik wie: co jest teraz, co się zmieni, co zyskamy, co tracimy i co ma zrobić.

## Kiedy używać

- Oddajesz plan produktowy albo techniczny, porównanie wariantów, raport, audyt albo rekomendację.
- Ktoś pyta „czy to jest dobrze zrobione?”, „czy to przebudować?” albo „czy ten krok jest w ogóle potrzebny?”.
- Decyzję trudno cofnąć: model danych, wybór modelu, koszt, migracja na produkcji, wszystko, co widzi użytkownik.
- Przejmujesz stary kod i masz dołożyć do niego kolejną łatę.
- Tekst dla człowieka jest gęsty, asekuracyjny, pełen żargonu albo poprawny, ale trudny do czytania.

**Nie dla** tekstu kreatywnego, literackiego i marketingowego. Tam celem jest głos i perswazja.

---

## Przebieg pracy

1. **Zbierz fakty. Nie pytaj o nie.** Stan systemu, ceny, limity, nazwy modeli, czasy i liczby są w kodzie, w bazie i w logach. Sprawdź je tam. Pytaj usera tylko o intencję i decyzje.
2. **Ustal przyczynę, zanim oddasz raport.** Zdania „nie ustaliłem przyczyny”, „możliwe są dwie przyczyny” i „wymaga sprawdzenia” są zakazane, gdy sprawdzenie leży w kodzie, w danych albo w logach. Idź po śladzie aż do linii kodu, która podjęła decyzję. Potem policz klasę: ile innych przypadków ma ten sam stan. Gdy luka musi zostać, napisz, co dokładnie blokuje (decyzja usera, płatny test, brak danych) i ile kosztuje sprawdzenie.
3. **Przejdź pierwsze zasady** (Część I). Głębokość dobierz do wagi decyzji.
4. **Ułóż szkielet dokumentu** (Część III).
5. **Napisz go prostym językiem** (Część II).
6. **Przejdź listę kontrolną** z końca pliku przed oddaniem i po każdej rundzie uwag.

---

# Część I — Pierwsze zasady

## Obecne rozwiązanie nie jest dowodem, że jest dobre

Istniejący kod dowodzi tylko tego, że ktoś go kiedyś zbudował. Mów wprost, gdy rozwiązanie jest złe — także wtedy, gdy nikt nie pyta, a zadanie to mała poprawka.

Najdroższy błąd to rzadko jedna zła decyzja. To miesiące łat na złej decyzji bez jednego zdania „to trzeba przebudować”.

### Trzy lekcje z produkcji

**1. Plik, który rósł pół roku.**
Każda sesja dokładała „mały, lokalny” kod do jednego handlera, aż urósł do około 6000 linii. Żadna sesja nie powiedziała „to trzeba wyrzucić”. W końcu właściciel produktu zapytał inny model, czy to jest dobrze zrobione. Odpowiedź brzmiała: nie. Przebudowa podzieliła kod na moduły z jednym zadaniem każdy.
*Lekcja:* nazwij potwora, gdy widzisz go pierwszy raz.

**2. Słabsze modele decydują za najmocniejszy.**
Tura czatu szła łańcuchem: router intencji → szukanie przepisów → rozszerzanie zapytań → scalenie → kontekst dla głównego modelu. Tańsze modele, każdy osobno, wybierały, co przeczyta najmocniejszy model. Pytanie „dlaczego słabsze modele dobierają materiał dla najmocniejszego?” zadał właściciel, nie agent, który wiele razy poprawiał ten łańcuch. Nowy projekt stawia główny model w środku. Sam woła narzędzia wyszukiwania.
*Lekcja:* zadaj to pytanie pierwszy, zanim zaczniesz stroić jeden etap.

**3. Prefiks promptu urósł dwa razy, a audyt to przepuścił.**
Każda nowa funkcja dokładała schemat narzędzia i instrukcje do *każdej* tury, także do większości tur bez narzędzi. Jedno narzędzie miało 56 pól, a w typowym wywołaniu większość z nich była pusta. Stały prefiks urósł w dwa dni z około 10 tys. do 17 tys. tokenów. Audyt dostał wprost pytanie „czy to jest dobrze zrobione?” i odpowiedział „czysto, nie przebudowuj”, bo to była „świadoma decyzja pod prompt cache”. Nie zmierzył prefiksu i nie przeczytał dokumentacji dostawcy. A dokumentacja opisuje dociąganie narzędzi na żądanie. Z nim prefiks spadł do około 4 tys. tokenów.
*Lekcja:* „prompt cache” nie usprawiedliwia dużego stałego prefiksu. „Świadoma decyzja” z tego samego dnia to założenie, nie dowód. Audyt kosztu to pomiar, nie opis.

### Sygnały, że trzeba zakwestionować całość, a nie dołożyć poprawkę

- Plik albo funkcja rośnie z każdą sesją i nikt nie usuwa kodu.
- To trzecia poprawka tej samej klasy błędu w tym samym miejscu. Problem leży w kształcie, nie w danych.
- Słabszy albo tańszy komponent decyduje za mocniejszy. Etapy działają osobno i nie widzą, czego potrzebuje następny.
- Wyjątki tłumaczy się dłużej niż samą regułę.
- Krok istnieje „dla parzystości”, „bo zawsze był” albo „na wszelki wypadek”.
- Nie umiesz w jednym zdaniu powiedzieć, za co odpowiada moduł.
- Zmiana, która powinna dotknąć jednego miejsca, dotyka pięciu.
- Nowa funkcja podnosi koszt *każdego* zapytania, także zapytania, które z niej nie korzysta.
- Schemat narzędzia ma pola, które zwykle są puste. Jedno narzędzie obsługuje kilka przypadków przez pole „rodzaj”.
- Decyzję uzasadnia „cache”, „jeden opis” albo „świadomy wybór”, a nikt jej nie zmierzył.

### Co robisz, gdy widzisz sygnał

1. **Powiedz to wprost, na początku.** „To jest spaghetti. Każda łata pogarsza stan. Rekomenduję przebudowę.” Bez łagodzenia do „warto by kiedyś rozważyć”.
2. **Dodaj wariant „przebuduj od zera”** obok poprawki lokalnej. Podaj koszt obu: czas, ryzyko, co trzeba wdrożyć, co się psuje po drodze.
3. **Oprzyj werdykt na dowodzie:** liczba linii, liczba łat w historii, liczba klas błędów, czas odpowiedzi, koszt tokenów.
4. **Decyzję zostaw właścicielowi.** Ty nazywasz problem i rekomendujesz. Jeśli właściciel wybierze łatę, zrób ją dobrze i zapisz dług.
5. **Nie łataj w milczeniu.** Nawet gdy poprawiasz tylko fragment, jedno zdanie o sygnale musi paść.
6. **Gdy sam budujesz, zatrzymaj się przy pierwszym puchnięciu.** Zanim dołożysz pole albo sekcję do czegoś, co działa przy każdym zapytaniu, policz koszt na jedno zapytanie. Jeśli koszt stały rośnie, przerwij i podaj właścicielowi liczbę.

### Wszystko, co idzie do modelu, potrzebuje trzech dowodów

Dotyczy promptu, narzędzi, schematu, cache, transportu i wyboru modelu. Bez tych trzech dowodów nie piszesz „OK”, „dobrze zrobione” ani „nie przebudowuj”.

1. **Aktualna dokumentacja dostawcy przeczytana w tej sesji.** Pamięć modelu jest z definicji nieaktualna. Każde twierdzenie o API, cenie, limicie albo „tak się nie da” ma przypis do strony, z której pochodzi. Twierdzenie bez źródła blokuje dokument.
2. **Zmierzony koszt stały.** Użyj endpointu dostawcy do liczenia tokenów dla promptu i narzędzi. Z produkcji weź trend tokenów z cache z logów zużycia, dzień po dniu.
3. **Zmierzona częstość użycia.** W ilu zapytaniach funkcja naprawdę działa? Funkcja użyta w 1% zapytań nie może kosztować wszystkich.

Równowaga: nie każde stare rozwiązanie jest złe. Kwestionuj je dowodem, nie gustem. Gdy rozwiązanie przechodzi wszystkie fazy poniżej, też to powiedz wprost.

## Głębokość według wagi decyzji

| Waga | Przykład | Fazy |
|---|---|---|
| **Mała, odwracalna** | tekst w UI, nowa kolumna w raporcie, drobny refaktor | Faza 0 + Faza 3, krótko |
| **Średnia** | nowe pole narzędzia, nowy etap wyszukiwania, zmiana promptu | Fazy 0–3 + tradeoffy |
| **Duża albo nieodwracalna** | architektura zapytania, wybór modelu, koszt, model danych, masowy zapis na produkcji, wszystko, co widzi użytkownik | Wszystkie fazy, pełna analiza |

Fazę 0 przechodzisz **zawsze**. Gdy rozumowanie nie rozstrzyga „usuń to”, sprawdź wariant „usuń” jako osobne ramię pomiaru.

## Fazy

**Faza 0 — Spróbuj usunąć wymaganie.**
Zanim zapytasz, *jak* to rozwiązać, zapytaj, czy w ogóle trzeba. Czy system zadziała bez tego kroku, funkcji albo limitu? Jeśli tak, usuń. Nie optymalizuj czegoś, co nie powinno istnieć. Jeśli usunięcie psuje coś prawdziwego, przywróć i idź dalej. Zapytaj, kto jest właścicielem wymagania i czy by z niego zrezygnował.
Czerwone flagi: „zawsze tak było”, „wymaga tego compliance” (sprawdź, często to nieaktualne), „użytkownicy tego oczekują” (pytałeś ich?), „parzystość ze starym systemem”, „na wszelki wypadek”.

**Faza 1 — Nazwij istotę problemu.**
Zapisz problem w jednym zdaniu. Oddziel objawy od przyczyn. Zdefiniuj sukces liczbą i miejscem pomiaru. Zgłoszony przypadek to przykład klasy: przyczyna leży w mechanizmie, nie w danych jednego rekordu.

**Faza 2 — Zakwestionuj każde założenie.**
Wypisz jawne. Wydobądź ukryte. Przy każdym zapytaj: to prawdziwe ograniczenie czy nawyk? Czerwone flagi: „zawsze tak robiliśmy”, „standard branżowy mówi”, „wszyscy używają do tego X”, „konkurent Y tak robi”.

**Faza 3 — Ustal prawdy podstawowe.**
Czego nie da się złamać: twarde ograniczenia techniczne, niezmienniki biznesu, prawdziwe potrzeby użytkownika. Każda prawda podstawowa ma dowód: liczbę z danych, linię kodu, stronę dokumentacji albo spisaną regułę.

**Faza 4 — Buduj w górę od prawd podstawowych.**
Zacznij od najmniejszej rzeczy, która je spełnia. Każdy dodatek musi się obronić. Trzy rzeczy nie wchodzą jako „dodatek” bez zgody właściciela:
- **Filtr w kodzie na wyjściu modelu** (regex na treść, „czy użytkownik wspomniał X”). Popraw opis narzędzia, schemat albo prompt i zmierz przed i po.
- **Identyfikator liczony kodem z reguły formatu.** Identyfikator ustala wyszukiwanie w źródle z potwierdzeniem.
- **Nowa liczba** — limit czasu, limit, próg, rezerwacja, liczba wyników. W dokumencie to otwarta decyzja z wariantami, nie wpisana wartość.

**Faza 5 — Sprawdź rozumowanie.**
Każdą decyzję projektową doprowadź do prawdy podstawowej. Znajdź słabe ogniwa. Zapytaj, co by to rozwiązanie zepsuło.

### Format analizy (trafia do zwiniętej sekcji „Dlaczego tak”)

```markdown
## Analiza od pierwszych zasad: [temat]
### 0. Próba usunięcia
Próbowano usunąć: … | Wynik: usunięte / nie da się, bo … | Werdykt: dalej / wymaganie znika
### 1. Istota problemu
Jedno zdanie. Kryteria sukcesu z liczbami.
### 2. Zakwestionowane założenia
| Założenie | Dlaczego je kwestionujemy | Werdykt: zostaje / odpada / zmiana |
### 3. Prawdy podstawowe
- fakt — dowód: źródło
### 4. Łańcuch rozumowania
prawda podstawowa → krok → krok → rozwiązanie
### 5. Wniosek
Rekomendacja · kluczowy wniosek · przyjęte kompromisy
```

---

# Część II — Prosty język

Dokument czyta człowiek, więc ramę dają cztery zasady wyniku z normy **ISO 24495-1** (prosty język). Na to idą reguły **strukturalne** z kontrolowanego języka technicznego (**ASD-STE100**), stosowane w duchu. Sekcja „Dla agentów” na dole trzyma się ich ściśle.

## Cztery wyniki u czytelnika

| Zasada | Czytelnik… |
|---|---|
| **Adekwatny** | dostaje to, czego potrzebuje do tego celu, i nic więcej. Cięcie to uprawniona poprawka. |
| **Łatwy do znalezienia** | znajduje potrzebną część bez czytania całości. |
| **Zrozumiały** | rozumie za pierwszym czytaniem. |
| **Użyteczny** | może na tej podstawie działać. |

Kolejność pracy: najpierw zdecyduj, co powiedzieć, potem gdzie to postawić, na końcu jak to sformułować. Szlifowanie zdań w strukturze ułożonej pod autora to połowa roboty.

## Reguły, które stosuję

**Adekwatny**
- Nazwij czytelnika w jednej linii, zanim zaczniesz poprawiać. Domyślny czytelnik: właściciel produktu. Decyduje o naprawach, nie czyta kodu, czyta szybko i chce liczb.
- Wytnij odchrząkiwanie („Warto zauważyć, że”, „Jak już wspomniano”, „Należy podkreślić”).
- Ścieżki plików, nazwy funkcji i commity przenieś do sekcji „Dla agentów”.

**Łatwy do znalezienia**
- Główna myśl na początek: wniosek albo wymagane działanie w pierwszej linii.
- Nagłówek podaje przekaz („Tura szybsza o 12 s”), nie kategorię („Wydajność”).
- Jeden temat na akapit. Listy dla trzech i więcej równoległych elementów. Tabele, gdy czytelnik porównuje wartości.

**Zrozumiały**
- Jedna myśl w zdaniu. Około 20 słów to sygnał, żeby spojrzeć drugi raz.
- Strona czynna z widocznym wykonawcą: „Model pomija wyrok”, nie „Wyrok zostaje pominięty”. Uważaj na „się” bez podmiotu („dokonuje się weryfikacji”). Ukrywa wykonawcę tak samo jak strona bierna.
- Czasowniki zamiast rzeczowników odczasownikowych. Styl urzędniczy to główna polska choroba: „dokonać weryfikacji” → „sprawdzić”, „przeprowadzić wdrożenie” → „wdrożyć”, „w celu zapewnienia” → „żeby”, „w zakresie” → usuń albo „o”.
- Popularne słowa: „użyć”, nie „wykorzystać w celu”. „Teraz”, nie „w chwili obecnej”.
- Jedna nazwa na jedną rzecz w całym dokumencie. Zdefiniuj termin przy pierwszym użyciu i potem nie zmieniaj go na synonimy.
- Bez średników. Rozbij zdanie.
- Bez slangu i potocznych czasowników: „uruchomić”, nie „odpalić”. „Zrobić”, nie „ogarnąć”. „Wdrożyć na produkcję”, nie „wrzucić na proda”. Nie wplataj angielskich czasowników w polską składnię („zfetchować”, „zmergować”).
- Bez przymiotników marketingowych (bezproblemowy, solidny, potężny, kompleksowy). Zastąp je pomiarem, który na nie zarabia, albo usuń.
- Rozwiń skrót przy pierwszym użyciu.
- Liczby po polsku: przecinek dziesiętny, spacja tysięcy, jednostka obok liczby („2,34 mln tokenów”, „36 s”).

**Użyteczny**
- Polecenia w trybie rozkazującym, z obiektem i terminem: „Zatwierdź wariant B do piątku.”
- Każde zobowiązanie ma wykonawcę: user, agent, zadanie cykliczne.
- Warunek przed poleceniem: „Jeśli X, zrób Y.”
- Zakończ następnym krokiem.
- Na pytanie „skąd to?” albo „czemu?” odpowiadaj w trzech częściach: (1) odpowiedź w jednym zdaniu, (2) jak do tego doszło, krok po kroku, słowami produktu, (3) co jest dziś i co wymaga decyzji, z rekomendacją.

**Nie gub znaczenia**
- Zachowaj każdy fakt, liczbę, warunek i zastrzeżenie zakresu.
- Zachowaj modalność: „żądanie *mogło* się nie udać” nie staje się „żądanie się nie udało”.
- Nigdy nie dodawaj faktu, którego źródło nie podało.
- Prosty język naprawia formę, nie treść. Jeśli akapit nic nie mówi, powiedz to, zamiast go szlifować.

---

# Część III — Dokument decyzyjny

## Szkielet (obowiązkowy, w tej kolejności)

Pustą sekcję usuń. Nie zostawiaj nagłówka bez treści.

1. **Decyzja w jednym zdaniu i co masz zrobić.** Pogrubiona pierwsza linia. Pod nią jedno albo dwa polecenia dla właściciela („Zatwierdź wariant B.” / „Wybierz limit czasu: 30 s albo 60 s.”). Gdy nic nie wymaga decyzji, napisz to.
2. **Teraz → Po zmianie.** Dwie kolumny obok siebie, z tymi samymi wierszami po obu stronach (przebieg, czas, koszt, co widzi użytkownik). Stan obecny **pokaż**, nie opisuj: prawdziwy zrzut ekranu, liczba z produkcji, linia logu. Stan po zmianie: makieta, diagram albo przewidywana liczba z jawnym założeniem.
3. **Korzyści.** Tylko mierzalne: czas odpowiedzi p50 (mediana), tokeny i koszt, liczba wystąpień klasy błędu przed i po, obciążenie bazy, liczba kroków użytkownika. Każda liczba ma źródło. Gdy liczby nie ma, napisz „niezmierzone” i jak to zmierzyć.
4. **Tradeoffy i ryzyka.** Co tracimy, co może pęknąć, kogo to dotknie. Zawsze sprawdź: koszt działania, obciążenie wspólnych zasobów, czy awaria źródła może dotrzeć do użytkownika, jak to wycofać, zależności między wdrożeniami. Przy każdym odrzuconym wariancie jedna linia: dlaczego nie.
5. **Kroki.** Lista numerowana: kto, co, kiedy. Wdrożenie jest częścią zmiany, więc krok wdrożenia jest na liście. Tak samo aktualizacja dokumentacji i test, który pokazuje naprawę (red → green).
6. **Dlaczego tak (pierwsze zasady).** Format analizy z Części I, domyślnie zwinięty. Przy małej decyzji: tylko Faza 0 i prawdy podstawowe.
7. **Dla agentów** *(opcjonalnie, na samym dole, zwinięte).* Pliki z numerami linii, commity, polecenia do wklejenia, zapytania. Ścisły styl języka kontrolowanego.

Otwarte decyzje (limit, wariant, zakres) zbieraj w dokumencie jako jawne pola wyboru, nie w prozie.

## Forma

- Domyślnie: jeden samodzielny plik HTML (sekcje, tabele, diagramy, zwijane „Dlaczego tak” i „Dla agentów”). Markdown, gdy user o niego prosi albo gdy HTML nie jest dostępny.
- Hierarchia wizualna ma od razu pokazywać decyzje, ryzyka i następne działania.
- Gdy dokument pokazuje albo proponuje UI produktu, użyj design systemu produktu.
- Bez poziomego przewijania na wąskim ekranie.
- Dokument może zawierać dane z produkcji. Nie publikuj go i nie udostępniaj bez wyraźnej zgody usera.

## Wiadomość w czacie razem z dokumentem

Najwyżej kilka linii:
1. Jedno zdanie: co zbudowałeś i co rekomendujesz.
2. Ścieżka albo link do dokumentu.
3. Co obejrzeć najpierw albo jaką decyzję podjąć.

Gdy user prosi tylko o przepisanie tekstu prostym językiem, oddaj sam przepisany tekst. Bez wstępu i bez wykładu o zasadach. Dopisz jedną linię „Zostawione bez zmian:” tylko wtedy, gdy coś celowo zostało złożone, dla precyzji.

---

## Lista kontrolna przed oddaniem

**Pierwsze zasady**
- [ ] Wymaganie przetestowane pod usunięcie.
- [ ] Problem zapisany jako wynik, nie jako rozwiązanie.
- [ ] Założenia wypisane i każde zakwestionowane.
- [ ] Każda prawda podstawowa ma dowód.
- [ ] Każda decyzja projektowa prowadzi do prawdy podstawowej.
- [ ] Bez filtra w kodzie na wyjściu modelu, bez identyfikatora liczonego kodem i bez nowej liczby bez zgody właściciela.
- [ ] Obecne rozwiązanie sprawdzone pod sygnały przebudowy. Jeśli sygnał jest, zdanie wprost stoi w dokumencie, a „przebuduj” jest jednym z wariantów.
- [ ] Jeśli dotyczy modelu: dokumentacja dostawcy przeczytana w tej sesji i podana jako źródło, koszt stały w tokenach zmierzony, częstość użycia zmierzona.

**Fakty**
- [ ] Każda liczba ma źródło.
- [ ] Nazwa modelu z kodu, nie z pamięci.
- [ ] Żadnego pytania do usera o fakt, który jest w kodzie albo w danych.
- [ ] Żadnego „przyczyna nieznana” przy czymś, co dało się sprawdzić. Każdy problem ma przyczynę z dowodem i policzoną skalę klasy.

**Prosty język**
- [ ] Decyzja i polecenie w pierwszych dwóch liniach.
- [ ] „Teraz” pokazane, nie opisane.
- [ ] Korzyści liczbami, tradeoffy wprost, kroki z wykonawcą.
- [ ] Strona czynna, jedna myśl w zdaniu, bez średników.
- [ ] Jedna nazwa na jedną rzecz.
- [ ] Każde uczciwe zastrzeżenie przetrwało i nie doszedł żaden nowy fakt.

## Granice

**Skill robi:**
- kwestionuje założenia i pyta, czy wymaganie w ogóle powinno istnieć,
- mówi wprost, bez pytania, że rozwiązanie jest złe i trzeba je przebudować — z dowodem i kosztem obu wariantów,
- przepisuje gęsty tekst na krótkie, jednoznaczne zdania w stronie czynnej bez utraty faktu i zastrzeżenia.

**Skill nie robi:**
- nie odrzuca każdego istniejącego rozwiązania — kwestionuje dowodem, nie gustem,
- nie poświęca nieograniczonego czasu każdej decyzji — pełna analiza jest dla decyzji, które się liczą,
- nie ignoruje praktycznych ograniczeń w imię teoretycznej czystości,
- nie deklaruje zgodności z ISO 24495-1 ani ASD-STE100 — jest nimi inspirowany, nie certyfikowany,
- nie czyni słabej treści prawdziwą ani użyteczną — prosty język naprawia formę, nie treść.
