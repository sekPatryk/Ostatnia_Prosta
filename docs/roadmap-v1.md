# Mapa drogowa projektu – Ostatnia Prosta (v1.0–v3.0)

Dokument łączy pierwotny zakres MVP z aktualnym stanem wersji v2.0 i planem v3.0. Status „dostępne” oznacza funkcjonalność obecną w kodzie projektu; „planowane” nie oznacza implementacji.

## 1. Cel i granice wersji v1.0

Celem pierwszej iteracji było uruchomienie lokalnego prototypu systemu „Ostatnia Prosta”, który umożliwia przeglądanie dostępnych kaplic i terminów, zarezerwowanie wybranego terminu ceremonii przez użytkownika oraz podgląd i anulowanie własnych rezerwacji.

### Widoki W01–W03

* **W01: Lista kaplic i dostępności**
  * *Użytkownik:* klient / gość.
  * *Opis:* prezentuje dostępne kaplice i zajęte przedziały godzin dla wybranej daty.
* **W02: Formularz rezerwacji ceremonii**
  * *Użytkownik:* klient.
  * *Opis:* pozwala wybrać kaplicę, datę oraz godziny rozpoczęcia i zakończenia. Wybór pakietu usług nie jest częścią aktualnej implementacji.
* **W03: Panel „Moje rezerwacje”**
  * *Użytkownik:* użytkownik demonstracyjny (ID 1).
  * *Opis:* wyświetla rezerwacje użytkownika i umożliwia anulowanie aktywnej rezerwacji.

### Funkcjonalności MVP

| ID | Funkcjonalność | Zakres implementacji |
|---|---|---|
| F01 | Sprawdzanie dostępności | Wyświetlenie kaplic i aktywnych rezerwacji dla wybranej daty. |
| F02 | Tworzenie rezerwacji | Zapis nowej rezerwacji w SQLite po walidacji danych i sprawdzeniu konfliktu godzinowego. |
| F03 | Własne rezerwacje | Pobranie rezerwacji użytkownika demonstracyjnego i anulowanie aktywnej rezerwacji przez zmianę jej statusu. |

Funkcje F01–F03 pozostają podstawą aplikacji w v2.0.

## 2. Struktura bazy danych SQLite w v1/v2

Schemat obecnej bazy obejmuje trzy tabele. Poniższe nazwy odpowiadają implementacji w `database.py`:

* **Tabela `uzytkownik`:**
  * `id_uzytkownika` – klucz główny;
  * `imie`, `nazwisko` – dane demonstracyjnego użytkownika;
  * `email` – adres e-mail z ograniczeniem unikalności.
* **Tabela `sala`:**
  * `id_sali` – klucz główny;
  * `nazwa`, `opis` – opis kaplicy/sali;
  * `pojemnosc` – pojemność większa od zera;
  * `aktywna` – flaga aktywności.
* **Tabela `rezerwacja`:**
  * `id_rezerwacji` – klucz główny;
  * `id_uzytkownika` – klucz obcy do `uzytkownik`;
  * `id_sali` – klucz obcy do `sala`;
  * `data_rezerwacji`, `godzina_od`, `godzina_do` – termin rezerwacji;
  * `status` – `aktywna` albo `anulowana`.

W v2.0 schemat tych tabel nie został zmieniony. Rozszerzenia bazy potrzebne dla F04/F05 wymagają osobnego projektu i migracji w v3.0.

## 3. Wersja v2.0 – modernizacja interfejsu i dokumentacji

**Cel:** poprawić wygląd i wygodę korzystania z aplikacji bez przebudowy logiki rezerwacji.

Zakres dodany w v2.0:

1. Monochromatyczny interfejs w odcieniach czerni, bieli i szarości.
2. Przełącznik motywu jasnego i ciemnego.
3. Zapisywanie ręcznego wyboru motywu w `localStorage` pod kluczem `ostatnia-prosta-theme`.
4. Dopasowanie do `prefers-color-scheme`, gdy użytkownik nie zapisał własnego wyboru.
5. Logo SVG przedstawiające drogę prowadzącą do uchylonej bramy i światła.
6. Wydzielenie CSS, JavaScriptu i grafiki do katalogu `static/`.
7. Uporządkowanie dokumentacji architektury, przepływów, technologii, testów i decyzji projektowej.
8. Poprawki wizualne układu interfejsu.

**Niezmieniony zakres:** funkcje F01–F03 oraz tabele `uzytkownik`, `sala` i `rezerwacja`.

## 4. Wersja v3.0 – planowane rozszerzenia funkcjonalne

Funkcje poniżej są planowane i nie są dostępne w obecnej wersji.

### F04 – panel administracyjny

Planowany zakres:

* dodawanie i edytowanie sal/kaplic;
* zarządzanie pakietami usług;
* określenie uprawnień administratora i zabezpieczenie operacji administracyjnych.

Przed implementacją należy doprecyzować role i uprawnienia, zakres edycji/dezaktywacji, sposób przypisywania pakietu do rezerwacji oraz wymagane zmiany bazy.

### F05 – cyfrowe epitafium i kod QR

Planowany zakres:

* utworzenie cyfrowego epitafium powiązanego z rekordem zmarłego;
* wygenerowanie unikalnego kodu QR prowadzącego do strony epitafium;
* ustalenie, kto może tworzyć, edytować i wyświetlać treść epitafium.

Przed implementacją należy zaprojektować model danych, poziomy prywatności, zasady publikacji oraz docelowy adres kodu QR.

### Zagadnienia przekrojowe do rozstrzygnięcia przed v3

1. **Uwierzytelnianie i role:** obecnie aplikacja korzysta ze stałego użytkownika demonstracyjnego `DEMO_USER_ID = 1`; panel administracyjny wymaga bezpiecznego mechanizmu identyfikacji i autoryzacji.
2. **Baza danych:** F04/F05 mogą wymagać dodatkowych tabel i relacji. Należy przygotować migrację, nie naruszając istniejących rezerwacji.
3. **Prywatność:** trzeba określić, które informacje epitafium będą publiczne, a które ograniczone.
4. **Testy:** przygotować scenariusze dla uprawnień, operacji administracyjnych, powiązań danych i generowania/odczytu QR.

## 5. Poza aktualnym zakresem

Na obecnym etapie projekt nie obejmuje:

1. rzeczywistej obsługi płatności online;
2. wysyłki powiadomień SMS/e-mail w czasie rzeczywistym;
3. pełnego systemu rejestracji, logowania i ról użytkowników;
4. wdrożenia produkcyjnego i konfiguracji publicznego hostingu.

Są to potencjalne kierunki dalszego rozwoju, a nie elementy gwarantowanego zakresu v3.0.
