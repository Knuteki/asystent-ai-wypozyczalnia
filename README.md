# Asystent AI dla wypożyczalni aut

Projekt portfolio: klikalna aplikacja pokazująca, jak AI i algorytmy optymalizacyjne mogą usprawnić pracę wypożyczalni aut z wieloma oddziałami: planowanie dostaw i odbiorów aut pod adres klienta, relokacje, kontrola jakości i serwis.

Całość to jeden plik HTML z JavaScriptem, bez frameworków i bez budowania. Dane są przykładowe.

## Zrzuty ekranu

**Propozycje planera:** relokacja zbiorcza z porównaniem kosztów oraz osie czasu dostaw z powrotem kierowcy.

![Propozycje planera](docs/screenshots/planowanie.jpg)

**Mapa oddziałów:** wolne auta, dostawy (linie ciągłe) i relokacje (linie kropkowane).

![Mapa oddziałów](docs/screenshots/mapa.jpg)

**Aplikacja kierowcy:** 9 wymaganych zdjęć przy wydaniu i ocena jakości.

![Aplikacja kierowcy](docs/screenshots/kierowca.jpg)

## Co robi

1. **Zlecenie:** odczyt zgłoszenia klienta (e-mail, SMS, notatka) do pól: miejscowość, godzina, klasa auta, pakiet.
2. **Przydział auta:** sprawdza, czy najbliższy oddział ma wolne auto w danym terminie (rezerwacje, powroty z najmu, bieżnik min. 3 mm). Jeśli nie, planuje relokację z innego oddziału, a potem dostawę.
3. **Relokacje zbiorcze:** porównuje koszt wyjazdu kilku aut z powrotem kierowców komunikacją publiczną i wyjazdu kolumną z jednym autem powrotnym. Wybiera tańszy wariant.
4. **Przydział kierowcy:** tylko kierowcy z zadeklarowaną dyspozycyjnością, bez kolizji z innymi zadaniami, z powrotem najtaniej i najszybciej przed końcem pracy.
5. **Aplikacja kierowcy:** lista przygotowania auta (paliwo, mycie, tapicerka, bieżnik, płyn, zapach), stan pojazdu z mapą szkód i historią zmian, dojazd, 9 wymaganych zdjęć, ustalenie terminu zwrotu.
6. **Widok klienta:** SMS i śledzenie kierowcy na żywo.
7. **Odbiór i opłaty:** ocena zdjęć, opłaty zależne od pakietu klienta (np. koszt tankowania doliczany do opłaty), zatwierdzane przez pracownika.
8. **Serwis:** ocena uwagi kierowcy, blokada auta, termin w serwisie partnerskim, zadania odstawienia i odbioru po gotowości.

## Ciekawsze rozwiązania

- **Planer z ograniczeniami:** koszt planu to czas kierowcy, paliwo i bilety. Wybór to minimum kosztu przy spełnieniu ograniczeń. Kolejne zlecenia widzą zadania wcześniejszych, więc nikt nie jest przydzielony dwa razy.
- **Decyzja o kolumnie relokacyjnej:** system liczy oba warianty i wyjaśnia wybór, w tym gdy kolumna odpada (brak auta powrotnego, kierowca poza dyspozycyjnością).
- **Wyjaśnialność:** każda propozycja pokazuje oś czasu, koszt, powody wyboru i odrzuconych kierowców.
- **AI z zapasowym wariantem:** odczyt zgłoszeń, ocena uwag i analiza zdjęć używają modelu językowego, a bez niego działa prosty wariant na regułach.
- **Człowiek decyduje:** opłaty i blokady wymagają zatwierdzenia.
- **Stan zapisywany w przeglądarce** (localStorage) z bezpiecznym działaniem bez niego.

## Uruchomienie

```bash
open demo/index.html
```

Funkcje AI (odczyt zgłoszeń, ocena uwag kierowców i analiza własnych zdjęć) łączą się z modelem przez prosty adapter `window.aiProvider.json(prompt, opcje)`. Bez niego działa wariant na regułach, a zdjęcia zastępują scenariusze przykładowe.

Ścieżka pokazu: **Dyspozytor → Zlecenia → Zaplanuj wszystkie nowe**, zatwierdzenie, potem **Kierowca** (przygotowanie, dojazd, zdjęcia, ocena, zwrot), **Klient**, a po odbiorze uwaga „check engine” i serwis.

## Co jest symulowane

Rozkłady jazdy i ceny biletów (stałe takty), odległości (przybliżenie linią prostą), SMS-y, dane floty i kierowców, cennik opłat, terminy serwisów, zdjęcia scenariuszowe. Szczegóły w [specyfikacji](docs/SPECYFIKACJA.md).

## Możliwe rozszerzenia

Prawdziwe dane o komunikacji publicznej i trasach, solver (np. OR-Tools) zamiast przeszukiwania, trwała baza danych i uwierzytelnianie, aplikacja mobilna z pracą offline, wysyłka SMS, rozliczenia z systemem finansowym.
