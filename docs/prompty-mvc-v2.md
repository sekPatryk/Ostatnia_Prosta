# Prompty wykorzystane przy modernizacji projektu – v2.0

> **Uwaga dotycząca źródła:** poniższe prompty zostały uporządkowane i częściowo odtworzone na podstawie wymagań oraz przebiegu prac nad wersją v2.0. Nie są dosłownym eksportem całej historii rozmowy. Zachowują jednak zakres zleconych zmian i najważniejsze ograniczenia projektu.

## P1 – Analiza projektu i plan modernizacji v2.0

**Prompt:**

> Pracujesz nad projektem „Ostatnia Prosta” (Python 3, Flask, SQLite / sqlite3, architektura MVC: `models/`, `controllers/`, `templates/rezerwacje/`). Zachowaj działającą logikę funkcji F01–F03, strukturę tabel (`uzytkownik`, `sala`, `rezerwacja`) oraz podział odpowiedzialności: reguły i zapytania SQL w modelu, obsługa HTTP i walidacja w kontrolerze, prezentacja w szablonach Jinja2.
>
> Cel dla v2:
> 1. Odświeżyć oprawę graficzną w spójnej, stonowanej stylistyce czarno-białej (monochromatycznej) z działającym przełącznikiem trybu jasnego i ciemnego (light / dark mode), który zapamiętuje wybór użytkownika (np. w `localStorage`) i obsługuje preferencje systemowe.
> 2. Dodać proste, czytelne logo projektu w formie grafiki wektorowej SVG przedstawiającej drogę prowadzącą do uchylonej bramy nieba / światła na końcu drogi.
> 3. Przygotować lub zaktualizować artefakty dokumentacyjne zgodne z pracą opartą o pliki `.md` (np. `AGENTS.md`, `docs/architektura-mvc.md`, `docs/przeplywy.md`, `docs/decyzje/`), jeśli zakres v2 ich dotyczy.
>
> Najpierw przedstaw krótki plan zmian, listę plików do utworzenia lub modyfikacji oraz ewentualne rozbieżności względem aktualnej struktury MVC. Nie edytuj plików przed akceptacją planu.

**Rzeczywisty rezultat:**

Powstał plan ograniczający v2 przede wszystkim do warstwy prezentacji i dokumentacji. Założono zachowanie logiki F01–F03, istniejącego schematu bazy oraz podziału MVC. Wskazano potrzebę dodania katalogu `static/` na CSS, JavaScript i logo SVG.

---

## P2 – Implementacja zaakceptowanego planu v2.0

**Prompt (uporządkowana rekonstrukcja):**

> Na podstawie zaakceptowanego planu zmodernizuj przesłany projekt „Ostatnia Prosta” do wersji v2.0. Najpierw przeanalizuj aktualne pliki i zachowaj ich działające elementy.
>
> Wykonaj następujące zmiany:
> - przygotuj spójny, monochromatyczny interfejs dla istniejących widoków W01, W02 i W03;
> - dodaj przełącznik light / dark mode, zapis wyboru użytkownika w `localStorage` i początkowe uwzględnienie `prefers-color-scheme`;
> - zadbaj o zachowanie wybranego motywu po przechodzeniu między stronami i ponownym otwarciu aplikacji;
> - dodaj proste logo SVG z motywem drogi, uchylonej bramy i światła, pasujące do obu motywów;
> - umieść style, skrypt i grafikę w katalogu `static/`, a wspólne elementy interfejsu w bazowym szablonie Jinja2;
> - dostosuj istniejące szablony bez przenoszenia logiki biznesowej ani zapytań SQL do widoków.
>
> Nie zmieniaj funkcji F01–F03, nazw endpointów, kontrolerów, modeli, schematu tabel ani sposobu przechowywania rezerwacji. Nie dodawaj jeszcze F04 ani F05. Zachowaj istniejącą dokumentację v1 i rozszerz ją o informacje dotyczące v2, zamiast zastępować ją nowymi treściami.
>
> Zwróć kompletny projekt lub pełne treści wszystkich zmienionych plików oraz podsumowanie zmian. Wyraźnie wskaż, których testów nie udało się wykonać.

**Rzeczywisty rezultat:**

Do projektu dodano zasoby statyczne (CSS, JavaScript i SVG), wspólną obsługę motywu w szablonie bazowym oraz dostosowano widoki. Założeniem było pozostawienie backendu i bazy danych bez zmian. W dokumentacji opisano nowy interfejs i decyzje projektowe.

---

## P3 – Poprawka rozjechanego przycisku

**Prompt / zgłoszenie:**

> Przycisk się rozjechał. Sprawdź układ formularza dostępności po zmianach w v2 i popraw wyrównanie przycisku względem pól formularza. Zmiana ma być możliwie mała i ograniczona do CSS. Nie modyfikuj logiki F01–F03 ani kodu backendu.

**Rzeczywisty rezultat:**

Poprawiono odstępy w polu formularza filtra dostępności. Reguła `.filter-form .form-field` otrzymała `margin-bottom: 0`, aby dodatkowy dolny margines pola nie przesuwał przycisku względem pozostałych elementów formularza.

---

## P4 – Uzupełnienie dokumentacji o zakres v2.0 i plan v3.0

**Prompt / zgłoszenie:**

> Zaktualizuj README i pozostałą dokumentację projektu tak, aby uwzględniały elementy dodane lub zmienione w v2.0 oraz planowane prace w v3.0. Zachowaj dotychczasowy opis v1.0, instrukcję uruchamiania, informacje o projekcie i wszystkie istniejące sekcje README. Nie zastępuj README v1 nowym, skróconym opisem.
>
> Wyraźnie oddziel funkcjonalności już dostępne od planów. F01–F03 pozostają zakresem MVP, v2 obejmuje modernizację interfejsu, logo, tryb jasny/ciemny i dokumentację, natomiast F04 i F05 pozostają zaplanowane na v3.0. Nie przedstawiaj F04 ani F05 jako zaimplementowanych.
>
> Zachowaj istniejące dokumenty v1, w szczególności prompty i historyczne scenariusze testowe. Nowe informacje dopisuj w odpowiednich miejscach, a testy v2 opisuj osobno. Sprawdź spójność odnośników i nazw plików Markdown.

**Rzeczywisty rezultat:**

README zachowuje opis i sekcje przygotowane dla v1, a dodatkowo opisuje modernizację v2 i plan v3. Dokumentację uporządkowano tak, aby historia MVP, zmiany interfejsu i przyszłe funkcjonalności nie były ze sobą mylone.

---

## Ustalenia zachowane w v2.0

- F01, F02 i F03 pozostają działającym zakresem MVP i nie powinny być przebudowywane bez uzasadnionej potrzeby.
- Model odpowiada za reguły biznesowe i SQL, kontroler za HTTP oraz walidację, a widoki Jinja2 za prezentację.
- Tryb jasny/ciemny jest odpowiedzialnością warstwy frontendowej (CSS i JavaScript), a nie modelu lub kontrolera.
- Schemat tabel `uzytkownik`, `sala` i `rezerwacja` pozostaje bez zmian.
- F04 i F05 są przeznaczone do rozważenia i specyfikacji w v3.0; nie są częścią implementacji v2.0.
- Dokumentacja v1 jest rozszerzana, a nie usuwana przy kolejnych aktualizacjach.
