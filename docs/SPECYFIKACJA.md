# Specyfikacja i pokrycie wymagań

Wymagania opisują proces wypożyczalni z dostawą aut pod adres klienta. Kolumna „Demo” mówi, czy dany punkt jest w `demo/index.html`.

Legenda: **działa** (liczone na żywo na danych przykładowych), **symulacja** (zachowanie pokazane, dane lub AI zastąpione), **poza demo** (wymaga produkcyjnych danych lub usług).

## Przyjmowanie zleceń

| Wymaganie | Demo |
|---|---|
| Zgłoszenie potrzeby auta (zastępczego z OC lub indywidualnego) | działa: kolejka zleceń, odczyt zgłoszenia AI |
| Ustalenie gdzie, kiedy i jakiej klasy | działa |
| Pakiet klienta (standard lub pełny) | działa, wpływa na opłaty |

## Planowanie logistyki

| Wymaganie | Demo |
|---|---|
| Sprawdzenie auta w najbliższym oddziale na dany termin | działa: rezerwacje, powroty aut, bieżnik ≥ 3 mm |
| Relokacja z innego oddziału, gdy brak auta | działa: relokacja do najbliższego oddziału, potem dostawa |
| Łączenie relokacji (np. 3 auta w jedną stronę i 1 z powrotem dla kierowców) | działa: porównanie kosztów, wybór kolumny lub powrotu komunikacją |
| Kierowca z zadeklarowaną dyspozycyjnością na ten dzień | działa |
| Trasa dojazdu i powrót pociągiem, autobusem, PKS, najtaniej i najszybciej | symulacja: stałe takty zamiast prawdziwych rozkładów |
| Powrót w ramach dyspozycyjności kierowcy | działa |

## Przygotowanie i wydanie auta

| Wymaganie | Demo |
|---|---|
| Przygotowanie ok. 30 min: paliwo, mycie, tapicerka, bieżnik ≥ 3 mm, płyn, zapach | działa: lista kontrolna blokuje start |
| Rozpoczęcie dojazdu i SMS z lokalizacją na żywo | symulacja: SMS i ruch kierowcy |
| Wpis przy starcie: przebieg, paliwo, mapa szkód, bieżnik, felgi, wyposażenie | działa |
| Zapis wartości i poprawianie na bieżąco | działa: historia zmian per auto |
| Sprawdzenie na miejscu, 9 zdjęć (auto, deska, wnętrze, tył, bagażnik, wyposażenie, boki) | działa: wymagane wszystkie 9 |
| Ocena AI: czyste, zatankowane, przygotowane | AI przy własnych zdjęciach, symulacja przy scenariuszach |
| Ustalenie daty i godziny zwrotu | działa: powstaje zlecenie odbioru |

## Odbiór i opłaty

| Wymaganie | Demo |
|---|---|
| Ta sama procedura przy odbiorze | działa |
| Pełny pakiet: bez opłat za tankowanie, mycie, odkurzanie | działa |
| Opłaty za brak paliwa, brud, uszkodzenia zależnie od pakietu | działa: opłata po zatwierdzeniu przez pracownika |
| Tankowanie przed powrotem, koszt doliczony do opłaty | działa |
| Powrót kierowcy autem do oddziału | działa |

## Problemy i serwis

| Wymaganie | Demo |
|---|---|
| Uwaga kierowcy (check engine, papierosy, inne) | działa |
| AI ocenia, czy zablokować auto | AI lub reguły |
| Umówienie serwisu partnerskiego i zadanie odstawienia auta | działa: termin symulowany |
| Zadanie odbioru po gotowości z serwisu | działa: sygnał serwisu symulowany |

## Cele systemu

Logistyka zadań (planer), jakość usług (oceny AI, wyniki kierowców), automatyzacja (zlecenia, serwis, relokacje).

## Poza demo

Prawdziwe rozkłady i ceny komunikacji publicznej, uwierzytelnianie i role, trwała baza danych, aplikacja mobilna z pracą offline, wysyłka SMS, zgody RODO, rozliczenie opłat w systemie finansowym.
