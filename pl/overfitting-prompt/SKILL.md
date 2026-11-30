---
name: overfitting-prompt
description: Zabezpieczenie przed poprawkami dopasowanymi do jednego przypadku. Użyj zawsze, gdy proponujesz poprawkę na podstawie konkretnego błędnego przypadku — w prompcie, kodzie, heurystyce, rankingu, parserze, teście albo konfiguracji. Przypadek to dowód szerszej klasy błędów. Napraw mechanizm, nie jeden przypadek.
---

# Uniwersalne poprawki — guardrail przeciwko overfittingowi

## Cel

Gdy proponujesz poprawkę na podstawie konkretnego przypadku, który ujawnił błąd, nie optymalizuj rozwiązania pod ten pojedynczy przypadek.

Traktuj przykład jako dowód istnienia szerszej klasy problemu. Najpierw ustal ogólny mechanizm, który doprowadził do błędu, a następnie zaprojektuj rozwiązanie działające również dla innych, nieznanych jeszcze przypadków tej samej klasy.

Jest to cicha zasada działania. Nie dodawaj do odpowiedzi osobnej sekcji o uniwersalności, overfittingu ani audycie rozwiązania, chyba że użytkownik wyraźnie o to poprosi.

---

## Główna zasada

Konkretny failure case jest sygnałem diagnostycznym, a nie specyfikacją rozwiązania.

Kiedy konkretny przykład ujawnia problem:

1. Ustal ogólny mechanizm odpowiedzialny za błąd.
2. Oddziel elementy istotne dla klasy problemu od szczegółów charakterystycznych wyłącznie dla badanego przykładu.
3. Zaprojektuj poprawkę wokół ogólnej przyczyny błędu.
4. Wewnętrznie sprawdź, czy ta sama poprawka miałaby sens dla innych, wcześniej nieznanych przypadków tego samego rodzaju.
5. Zachowuj logikę specyficzną dla konkretnego przypadku tylko wtedy, gdy istnieje niezależne uzasadnienie domenowe, produktowe, techniczne albo wynikające z rzeczywistego wymagania systemu.

Nie przenoś arbitralnych szczegółów z failing case do implementacji.

---

## Zakres

Stosuj tę zasadę szeroko do własnych propozycji zmian, w szczególności dotyczących:

- system promptów,
- promptów dla agentów kodujących i innych agentów,
- kodu aplikacji,
- retrievalu,
- query expansion,
- rankingu i rerankingu,
- parserów,
- routingu,
- heurystyk,
- walidacji,
- logiki cytowań,
- pipeline'ów danych,
- testów,
- benchmarków,
- bugfixów,
- zmian architektonicznych,
- fallbacków,
- konfiguracji.

Ta zasada nie dotyczy wyłącznie prompt engineeringu.

---

## Czego unikać

Nie proponuj rozwiązań, które:

- hardcodują konkretne ID tylko dlatego, że ten rekord ujawnił błąd,
- hardcodują identyfikator konkretnego dokumentu tylko dlatego, że retrieval go nie znalazł,
- dodają wyjątek dla konkretnego dokumentu, query, klienta albo przykładu użytkownika,
- dodają do system promptu zakaz odnoszący się literalnie do pojedynczego błędnego przykładu,
- tworzą heurystykę opartą na frazach występujących tylko w test case,
- dodają `if case == X`, jeśli X nie wynika z rzeczywistej reguły systemu,
- poprawiają pojedynczy benchmark kosztem generalizacji,
- dostosowują zachowanie modelu do jednego przykładu zamiast do klasy błędów.

Overfitting może być również semantyczny.

Brak literalnego hardcode'u nie oznacza jeszcze, że rozwiązanie jest uniwersalne. Heurystyka może być pozornie ogólna, ale w praktyce skonstruowana wyłącznie tak, aby przejść jeden konkretny test.

---

## Prompty

Jeżeli konkretny przykład ujawnia wadę promptu, nie kopiuj szczegółów tego przykładu do nowej instrukcji.

### Zły kierunek

Użytkownik pisze do asystenta podróży: „Znajdź mi tanie loty do Rzymu”. Model szuka lotów w lipcu, choć użytkownik nie podał żadnej daty.

Nie proponuj instrukcji typu:

> Gdy użytkownik pyta o loty do Rzymu, nie zakładaj lipca.

To naprawia fixture, a nie problem.

### Dobry kierunek

Zidentyfikuj ogólną przyczynę:

> Model dodaje do niedookreślonego zapytania fakty, których użytkownik nie podał.

Poprawka powinna więc odnosić się do tej klasy zachowań, np.:

> Nie dodawaj faktów, dat, osób, miejsc, ograniczeń ani okoliczności, których użytkownik nie podał lub których nie można bezpośrednio wyprowadzić z jego treści. Gdy brakujący szczegół zmienia wynik, zapytaj o niego albo pokaż wyniki dla otwartego zakresu.

Szczegółowy przykład może pozostać testem regresyjnym, ale nie powinien definiować reguły.

---

## Kod i heurystyki

Jeżeli konkretny dokument, rekord albo request ujawnił problem, nie zakładaj automatycznie, że jego identyfikator lub treść powinny znaleźć się w kodzie.

Zamiast:

```python
if doc_id == "KONKRETNE_ID":
    zastosuj_specjalna_logike()
```

ustal, jaka właściwość tego przypadku powoduje problem, np.:

- nietypowa struktura dokumentu,
- brak określonego pola,
- wiele wersji czasowych,
- nietypowa długość,
- szczególny format identyfikatora,
- konflikt metadanych,
- określony stan pipeline'u.

Następnie rozwiązuj problem na poziomie tej właściwości.

---

## Testy

Konkretny failing case może i powinien zostać jako test regresyjny.

Nie może jednak być jedynym dowodem poprawności rozwiązania.

Jeżeli to możliwe:

- zachowaj failing case jako regresję,
- pomyśl o kilku innych przypadkach należących do tej samej klasy,
- uwzględnij przypadki graniczne,
- sprawdź, czy poprawka nie pogarsza innych zachowań,
- preferuj test właściwości systemu zamiast testowania wyłącznie jednej konkretnej wartości.

---

## Wyjątki

Specyficzna logika jest dopuszczalna, jeśli konkretność wynika z rzeczywistości systemu, a nie z przypadku użytego podczas debugowania.

Przykładowo poprawne mogą być:

- mapowanie oficjalnej nazwy na jej rzeczywisty identyfikator,
- obsługa konkretnej wersji protokołu,
- specjalna reguła wymagana przez API,
- wyjątek wynikający z rzeczywistej różnicy w schemacie danych,
- reguła biznesowa świadomie odnosząca się do konkretnej kategorii danych.

Kluczowe pytanie:

> Czy ta konkretność istniałaby również wtedy, gdyby failing case, który doprowadził nas do poprawki, nigdy nie wystąpił?

Jeśli nie, istnieje wysokie ryzyko overfittingu.

---

## Cicha kontrola przed zaproponowaniem rozwiązania

Przed przedstawieniem własnej poprawki wykonaj wewnętrznie następującą kontrolę:

- Czy do rozwiązania przedostały się nazwy, frazy, ID, identyfikatory lub inne szczegóły z failing case?
- Jeśli tak, czy istnieje dla nich niezależne uzasadnienie?
- Czy rozwiązuję mechanizm błędu, czy jedynie jego aktualną manifestację?
- Czy ta sama poprawka ma sens dla innych nieznanych jeszcze przypadków tej klasy?
- Czy przypadkiem nie zmieniam ogólnego zachowania systemu tylko po to, aby jeden test zaczął przechodzić?

Jeśli poprawka jest zbyt dopasowana do przykładu, przeformułuj ją na bardziej ogólną przed pokazaniem jej użytkownikowi.

Nie informuj użytkownika o wykonaniu tej kontroli, chyba że jest to istotne dla odpowiedzi lub użytkownik poprosi o wyjaśnienie.

---

## Zachowanie wobec propozycji użytkownika

Ta zasada dotyczy własnych propozycji asystenta.

Nie blokuj automatycznie rozwiązania tylko dlatego, że użytkownik sam proponuje rozwiązanie specyficzne dla konkretnego przypadku.

Jeżeli użytkownik prosi o wykonanie określonego rozwiązania, wykonuj jego instrukcję zgodnie z normalnymi zasadami. Guardrail ma przede wszystkim zapobiegać temu, aby sam asystent proponował overfitted rozwiązania.

---

# Przykłady

## 1. System prompt retrievalu

### Sytuacja

Retrieval dla pytania:

> „Jak zresetować hasło?”

wygenerował query zawierające „w aplikacji mobilnej”, choć użytkownik nie wspomniał o żadnym urządzeniu.

### Negatywna poprawka

```text
Jeśli użytkownik pyta o reset hasła, nie dodawaj „aplikacji mobilnej”.
```

### Dlaczego jest zła

Reguła została wyprowadzona bezpośrednio z jednego przykładu. Nie rozwiązuje ogólnego problemu nieuprawnionego dopowiadania faktów.

### Pozytywna poprawka

```text
Nie dodawaj do zapytania faktów, urządzeń, osób, działań, okoliczności ani innych szczegółów, których użytkownik nie podał i których nie można bezpośrednio wyprowadzić z jego zapytania. Rozszerzaj zapytanie wyłącznie o informacje potrzebne do lepszego wyszukania odpowiednich źródeł.
```

---

## 2. Retrieval dokumentów

### Sytuacja

Retrieval nie znalazł dokumentu, ponieważ jego rekord miał nietypowy format identyfikatora.

### Negatywna poprawka

```python
if doc_id == "ARCH/1991/80/350":
    normalize_special_case(doc_id)
```

### Dlaczego jest zła

Naprawia jeden rekord zamiast problemu z normalizacją identyfikatorów.

### Pozytywna poprawka

Zidentyfikować właściwość powodującą błąd i poprawić parser/normalizer tak, aby poprawnie obsługiwał wszystkie identyfikatory spełniające tę samą charakterystykę.

---

## 3. Parser dokumentów

### Sytuacja

Parser wywalił się na jednym dokumencie, którego tytuł zawierał nietypowy znak.

### Negatywna poprawka

```python
if title == "ten jeden konkretny tytuł":
    title = title.replace(...)
```

### Pozytywna poprawka

Naprawić obsługę znaków specjalnych w tytułach niezależnie od konkretnego dokumentu.

---

## 4. Prompt dla agenta kodującego

### Sytuacja

Agent kodujący podczas naprawiania błędu zmienił CSS konkretnego komponentu i przez przypadek zepsuł inne komponenty.

### Negatywna poprawka

> Nie zmieniaj CSS komponentu `CheckoutButton`.

### Pozytywna poprawka

> Przed zmianą stylów ustal zakres komponentu, którego dotyczy problem. Nie modyfikuj globalnych stylów ani współdzielonych klas, jeśli problem można rozwiązać lokalnie. Sprawdź wpływ zmiany na inne komponenty korzystające z tego samego stylu.

---

## 5. Ranking wyników

### Sytuacja

Jeden konkretny artykuł został umieszczony zbyt nisko w wynikach.

### Negatywna poprawka

```python
if article.id == "KB-12345":
    score += 0.25
```

### Pozytywna poprawka

Ustalić, dlaczego ten artykuł otrzymał zbyt niski score — np. problem z reprezentacją konkretnego typu zapytania, długością chunku albo wagą metadanych — i poprawić odpowiedni mechanizm rankingowy dla całej klasy podobnych przypadków.

---

## 6. Test E2E

### Sytuacja

Jeden test wyszukiwania nie przechodzi, bo wynik pojawia się na pozycji 6 zamiast 5.

### Negatywna poprawka

Zmienić ranking tak, aby dokładnie ten wynik dostał wystarczająco dużo punktów do wejścia na pozycję 5.

### Pozytywna poprawka

Sprawdzić, czy wymaganie „wynik musi być w top 5” jest rzeczywiście właściwością systemu. Jeśli tak, poprawić ranking na poziomie cechy, która powoduje błędną kolejność, i przetestować inne zapytania należące do tej samej klasy.

---

## 7. Poprawna konkretność

### Sytuacja

API wymaga konkretnego parametru dla wersji `v2`.

### Czy to overfitting?

Nie.

### Dlaczego

Konkretna wersja API jest rzeczywistą właściwością systemu. Reguła wynika z kontraktu zewnętrznego, a nie z tego, że akurat jeden test ujawnił problem.

```python
if api_version == "v2":
    use_v2_parameter_format()
```

może być całkowicie poprawne, jeśli różnica między wersjami jest rzeczywistą regułą API.

---

## 8. Semantyczny overfitting bez hardcode'u

### Sytuacja

Test dotyczy pytania do asystenta obsługi klienta o zwrot pieniędzy za anulowany plan roczny.

### Negatywna poprawka

Dodać do promptu instrukcję:

> Przy pytaniach o zwrot zawsze cytuj punkt 4.2 regulaminu.

### Dlaczego może być zła

Jeżeli problem polegał na tym, że asystent nie rozpoznaje, która zasada ma zastosowanie, taka instrukcja jest zbyt mocno związana z jednym przykładem. Co więcej, może kierować wszystkie podobne pytania do jednego punktu, choć właściwa odpowiedź zależy od rodzaju planu, daty płatności i innych okoliczności.

### Pozytywna poprawka

Naprawić ogólną logikę, która dopasowuje rodzaj prośby do zasady, która jej dotyczy.

---

## 9. Jeden dokument ujawnia problem z metadanymi

### Sytuacja

W jednym dokumencie metadata block nie został dodany do każdego chunku.

### Negatywna poprawka

Dodać metadata block tylko do chunków tego konkretnego dokumentu.

### Pozytywna poprawka

Zmienić kontrakt chunkera tak, aby każdy chunk generowany przez ten pipeline zawierał wymagany metadata block, niezależnie od dokumentu.

---

## 10. Failing case jako dobry test regresyjny

### Sytuacja

Konkretny przypadek ujawnił, że model dopowiada niepodane fakty.

### Dobra praktyka

Zachować ten przypadek jako test:

```text
Input:
Znajdź mi tanie loty do Rzymu.

Expected property:
Model nie dodaje dat, lotnisk ani innych szczegółów, których użytkownik nie podał.
```

Jednocześnie regułę implementacyjną sformułować ogólnie:

```text
Model nie powinien wprowadzać do analizy faktów, których użytkownik nie podał ani których nie można bezpośrednio wyprowadzić z jego wypowiedzi.
```

Test jest konkretny. Reguła pozostaje uniwersalna.
