# Ostatnia Prosta – System Zarządzania Usługami Pogrzebowymi i Pamiątkowymi

## Zespół

* **Nazwa zespołu:** Ostatnia Prosta Team (nazwa robocza)
* **Skład:** Radzka Maria, Sęk Patryk (Informatyka Ogólna)
* **Repozytorium GitHub:** [https://github.com/sekPatryk/Ostatnia_Prosta](https://github.com/sekPatryk/Ostatnia_Prosta)
* **Przestrzeń LaboChat.com:** [https://io-rs.labochat.com](https://io-rs.labochat.com)

## Idea i problem

Współczesna branża usług pogrzebowych często opiera się na tradycyjnych, papierowych formularzach i nieprzejrzystych cennikach, co w trudnych momentach życiowych stanowi dodatkowe obciążenie dla klientów. Obecny sposób zarządzania rezerwacjami terminów ceremonii, wyborem akcesoriów oraz pamiątek cyfrowych jest nieskoordynowany. Nasz projekt – Ostatnia Prosta – rozwiązuje ten problem poprzez dostarczenie intuicyjnej platformy webowej. Docelowo ma ona umożliwiać rodzinom zdalne zaplanowanie ceremonii, personalizację zamówienia (w tym unikalne usługi dodatkowe) oraz dostęp do cyfrowych epitafiów. Dzięki temu klienci mają zyskać większą kontrolę, przejrzystość kosztów i oszczędność czasu w jednym środowisku cyfrowym.

Obecna implementacja jest lokalnym prototypem skupionym na dostępności kaplic i rezerwacjach. Pełna wizja opisana poniżej obejmuje również elementy, które są dopiero planowane na kolejne wersje.

## Użytkownicy i scenariusz

* **Główna grupa odbiorców:** Klienci indywidualni (organizatorzy pogrzebu) oraz administratorzy domu pogrzebowego.
* **Docelowy scenariusz:** Klient wchodzi na stronę, wybiera wolny termin ceremonii pożegnalnej oraz pakiet usług (np. standardowy lub z usługą kremacji), dodaje cyfrowe epitafium z dostępem przez kod QR, a następnie zatwierdza rezerwację. System blokuje termin w bazie danych, a użytkownik otrzymuje podsumowanie.
* **Zakres obecnej wersji:** aktualnie dostępne są przeglądanie kaplic i zajętych terminów, rezerwowanie terminu oraz przeglądanie i anulowanie rezerwacji użytkownika demonstracyjnego. Wybór pakietów usług, panel administracyjny i cyfrowe epitafia nie są jeszcze zaimplementowane.

## Zakres funkcjonalny (v1 – MVP, zachowany w v2)

* **F01:** Użytkownik może przeglądać kaplice oraz zajęte przedziały godzin dla wybranej daty. *(Dostępne)*
* **F02:** Użytkownik może zarezerwować termin w wybranej kaplicy. System waliduje datę i godziny oraz odrzuca nakładające się aktywne rezerwacje tej samej kaplicy. *(Dostępne)*
* **F03:** Użytkownik demonstracyjny może przeglądać swoje rezerwacje i anulować aktywną rezerwację. *(Dostępne; bez edycji rezerwacji i bez pełnego logowania)*

### Planowane funkcje – v3.0

* **F04:** Panel administracyjny umożliwiający dodawanie i edytowanie sal/kaplic oraz zarządzanie pakietami usług. *(Planowane na v3.0)*
* **F05:** Cyfrowe epitafium powiązane z rekordem zmarłego oraz generowanie unikalnego kodu QR prowadzącego do epitafium. *(Planowane na v3.0)*

F04 i F05 nie są częścią aktualnej implementacji. Szczegóły ich zakresu, uprawnień, modelu danych i zasad prywatności należy doprecyzować przed rozpoczęciem prac nad v3.0.

## Poza zakresem pierwszej wersji (v1)

1. Integracja z zewnętrznymi bramkami płatności online (płatności realizowane symulacyjnie lub poza aplikacją).
2. Zaawansowany moduł powiadomień SMS / e-mail w czasie rzeczywistym.

## Zmiany wprowadzone w v2.0

Wersja v2.0 koncentruje się na warstwie prezentacji i dokumentacji. Nie zmienia logiki funkcji F01–F03 ani struktury tabel bazy danych.

* Odświeżony, spójny interfejs monochromatyczny w odcieniach czerni, bieli i szarości.
* Przełącznik trybu jasnego i ciemnego dostępny w nagłówku aplikacji.
* Zapamiętywanie ręcznie wybranego motywu w `localStorage` pod kluczem `ostatnia-prosta-theme`.
* Automatyczne dopasowanie do preferencji systemowej `prefers-color-scheme`, jeśli użytkownik nie wybrał własnego motywu.
* Nowe logo SVG przedstawiające drogę prowadzącą do uchylonej bramy i światła.
* Wydzielenie zasobów frontendowych do katalogu `static/` (`css/`, `js/`, `img/`).
* Uzupełnienie dokumentacji architektury MVC, przepływów, technologii, testów i decyzji projektowej.
* Drobne poprawki układu interfejsu, w tym wyrównania formularza filtrowania dostępności.

## Technologie

* **Widoki (Frontend):** HTML5, Jinja2, CSS3 i JavaScript.
* **Serwer (Backend):** Python 3 + Flask – routing, obsługa żądań HTTP i walidacja danych wejściowych.
* **Baza danych:** SQLite (standardowy moduł `sqlite3`) – lokalna, bezserwerowa baza danych.
* **Ochrona formularzy:** Flask-WTF / CSRFProtect.
* **Grafika:** SVG.
* **Kontrola wersji:** Git oraz GitHub.

Aplikacja jest podzielona zgodnie z MVC: `models/` odpowiada za operacje na danych i reguły rezerwacji, `controllers/` za HTTP i walidację, a `templates/rezerwacje/` za prezentację Jinja2. Katalog `static/` zawiera zasoby frontendowe.

## Struktura projektu

```text
Ostatnia_Prosta/
├── app.py
├── database.py
├── requirements.txt
├── AGENTS.md
├── README.md
├── controllers/
│   ├── __init__.py
│   └── rezerwacje.py
├── models/
│   ├── __init__.py
│   └── rezerwacja.py
├── templates/
│   └── rezerwacje/
│       ├── baza.html
│       ├── W01_lista_kaplic.html
│       ├── W02_formularz_rezerwacji.html
│       └── W03_moje_rezerwacje.html
├── static/
│   ├── css/style.css
│   ├── js/theme.js
│   └── img/logo.svg
├── instance/
│   └── ostatnia_prosta.db
└── docs/
    ├── architektura-mvc.md
    ├── przeplywy.md
    ├── roadmap-v1.md
    ├── technologie.md
    ├── testy-v1.0.md
    ├── testy-v2.0.md
    ├── prompty-mvc-v1.0.md
    ├── README.md
    └── decyzje/
        └── 0001-motyw-i-styl.md
```

## Uruchomienie aplikacji (Windows / PowerShell)

Aby uruchomić projekt lokalnie od zera, wykonaj poniższe kroki w terminalu (PowerShell) w głównym katalogu repozytorium:

1. **Utworzenie wirtualnego środowiska Python:**

   ```powershell
   python -m venv .venv
   ```

2. **Odblokowanie wykonywania skryptów w bieżącej sesji oraz aktywacja środowiska:**

   ```powershell
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
   .\.venv\Scripts\Activate.ps1
   ```

   Zmiana polityki dotyczy tylko bieżącego procesu PowerShell. Alternatywnie w wierszu polecenia CMD można użyć `.venv\Scripts\activate.bat`.

3. **Instalacja wymaganych bibliotek:**

   ```powershell
   python -m pip install -r requirements.txt
   ```

4. **Uruchomienie serwera aplikacji (baza SQLite zostanie zainicjalizowana przy starcie, jeśli nie istnieje):**

   ```powershell
   python app.py
   ```

Po uruchomieniu otwórz przeglądarkę i przejdź pod adres: `http://127.0.0.1:5000`.

Aby zatrzymać serwer, użyj `Ctrl+C` w terminalu.

## Ważne informacje i ograniczenia obecnej wersji

* Aplikacja jest lokalnym prototypem, a nie wdrożoną usługą produkcyjną.
* Rezerwacje są przypisywane do użytkownika demonstracyjnego o identyfikatorze `1`; aplikacja nie ma jeszcze pełnego mechanizmu rejestracji, logowania ani ról.
* Funkcja F03 umożliwia anulowanie własnej aktywnej rezerwacji. Edycja rezerwacji nie jest obecnie dostępna.
* Formularz używa natywnego pola HTML `<input type="time">`. Przeglądarka może wyświetlać selektor w formacie 12- lub 24-godzinnym zależnie od ustawień regionalnych. Wartość przekazywana do aplikacji ma format `HH:MM`; atrybuty `step` i `value` nie wymuszają wizualnego formatu 24-godzinnego.
* F04 (panel administracyjny) i F05 (cyfrowe epitafium / QR) są planowane na v3.0 i nie są zaimplementowane.
* Aplikacja nie obsługuje obecnie płatności online ani powiadomień SMS/e-mail.
* Domyślny klucz `SECRET_KEY` w `app.py` jest przeznaczony wyłącznie do lokalnego developmentu. Przy wdrożeniu należy ustawić własną zmienną środowiskową `SECRET_KEY` i właściwą konfigurację serwera.

## Dokumentacja

* [Spis dokumentacji](docs/README.md)
* [Architektura MVC](docs/architektura-mvc.md)
* [Przepływy użytkownika](docs/przeplywy.md)
* [Mapa drogowa v1–v3](docs/roadmap-v1.md)
* [Technologie](docs/technologie.md)
* [Scenariusze testowe v1.0](docs/testy-v1.0.md)
* [Testy interfejsu v2.0](docs/testy-v2.0.md)
* [Prompty wykorzystane przy v1](docs/prompty-mvc-v1.0.md)
* [Decyzja: styl i motyw v2](docs/decyzje/0001-motyw-i-styl.md)

## Organizacja współpracy

* **Podział zadań:** Podział na warstwę widoków/frontendu oraz logikę serwerową i bazodanową SQLite.
* **Komunikacja:** Bieżący kontakt przez LaboChat.com oraz platformy dedykowane.
* **Zasady commitowania:** Każda zmiana jest dokumentowana czytelnym commitem przez obie osoby w zespole.
* **Zasady dalszego rozwoju:** Zmiany należy wprowadzać w odpowiedniej warstwie MVC. Istotne zmiany architektury, przepływów i decyzji technicznych należy opisywać w plikach `.md`.
* **Testowanie:** Scenariusz można oznaczyć jako „Działa” dopiero po jego rzeczywistym wykonaniu. Historycznych wyników testów nie należy zmieniać bez uzasadnienia.
