# AthleteApp

> Polska aplikacja PWA łącząca dietę, trening, analizę postępów i współpracę z trenerem w jednym środowisku.

[![Aplikacja](https://img.shields.io/badge/aplikacja-athleteapp.pl-ffc107?style=for-the-badge)](https://athleteapp.pl/)
[![PWA](https://img.shields.io/badge/typ-PWA-56e0c5?style=for-the-badge)](#technologie)
[![Język](https://img.shields.io/badge/język-polski-e9eef3?style=for-the-badge)](#o-projekcie)

## O projekcie

AthleteApp to rozwijana aplikacja treningowo-dietetyczna dla osób, które chcą prowadzić swoje wyniki samodzielnie albo współpracować z trenerem. Użytkownik i trener pracują na tych samych ekranach aplikacji, dzięki czemu dieta, treningi, pomiary, wykresy, wiadomości i terminy nie są rozproszone pomiędzy plikami PDF, arkuszami i komunikatorami.

Najważniejszym wyróżnikiem AthleteApp jest **wspólne środowisko pracy użytkownika i trenera**. Użytkownik zachowuje własne konto oraz kontrolę nad dostępem do danych, a trener otrzymuje dostęp wyłącznie w ramach zaakceptowanej relacji trener–podopieczny.

Repozytorium ma charakter wyłącznie prezentacyjny. **Nie zawiera kodu źródłowego aplikacji, konfiguracji serwera ani danych użytkowników.**

## Funkcje użytkownika

- prowadzenie dziennika treningowego, sesji siłowych, cardio i interwałów;
- zapisywanie oraz ponowne wykorzystywanie treningów i całych dni treningowych;
- prowadzenie diety z kalorycznością i makroskładnikami;
- własne produkty, potrawy, ulubione pozycje i zapisane dni diety;
- zapisywanie sposobu przygotowania potraw;
- pomiary sylwetki, waga, wzrost i historia zmian;
- rekordy własne oraz wykresy postępów;
- kaloryka i kalkulatory pomocnicze;
- wybór trenera i wysłanie prośby o prowadzenie;
- kontrola dostępu trenera do zakładki z wymiarami;
- wiadomości tekstowe z trenerem podczas aktywnej współpracy;
- kalendarz spotkań, akceptowanie terminów i proponowanie innych dat;
- historia autorstwa wpisów dodanych lub zmienionych przez trenera;
- powiadomienia w aplikacji;
- dostęp do nowości, potraw administratora, wpisów blogowych i kodów rabatowych;
- instalacja PWA na obsługiwanym urządzeniu bez sklepu z aplikacjami.

## Funkcje trenera

- publiczny profil trenera ze specjalizacją, opisem, doświadczeniem i zdjęciem;
- przyjmowanie lub odrzucanie próśb o prowadzenie;
- lista podopiecznych i archiwum zakończonych współprac;
- praca w trybie trenerskim na tych samych ekranach, które widzi użytkownik;
- prowadzenie treningów, diety, kaloryki, pomiarów i rekordów podopiecznego;
- import własnych produktów, potraw oraz treningów do konta podopiecznego;
- oznaczenie autorstwa operacji wykonanych przez trenera;
- wspólna skrzynka wiadomości ze wszystkimi podopiecznymi;
- kalendarz spotkań z propozycjami, cyklicznością i wykrywaniem zajętych godzin;
- zmiana i odwoływanie terminów oraz obsługa propozycji podopiecznego;
- prywatne notatki o podopiecznym;
- prywatne rozliczenia, terminy płatności, wpłaty i zaległości;
- możliwość zakończenia współpracy;
- zachowanie danych profilu po wygaśnięciu płatnego dostępu trenerskiego.

## Bezpieczeństwo i kontrola dostępu

- trener nie otrzymuje dostępu do całej bazy użytkowników;
- relacja wymaga zgody użytkownika i akceptacji trenera albo działania administratora;
- dostęp trenera jest ograniczony do aktywnych podopiecznych;
- użytkownik może kontrolować udostępnienie swoich wymiarów;
- operacje trenera i administratora są rejestrowane;
- wiadomości można zgłaszać administratorowi;
- formularze i operacje modyfikujące dane korzystają z ochrony dostępu i CSRF;
- aplikacja posiada odrębną zgodę dotyczącą przetwarzania danych zdrowotnych.

## Galeria

### Konto użytkownika

<p align="center">
  <img src="screenshots/athleteapp-profil-uzytkownika.jpg" alt="Profil użytkownika AthleteApp" width="320">
</p>

### Dieta i trening

<p align="center">
  <img src="screenshots/athleteapp-dieta.jpg" alt="Prowadzenie diety w AthleteApp" width="320">
  <img src="screenshots/athleteapp-dziennik-treningowy.jpg" alt="Dziennik treningowy AthleteApp" width="320">
</p>

### Postępy i profil trenera

<p align="center">
  <img src="screenshots/athleteapp-wykresy-postepow.jpg" alt="Wykresy postępów w AthleteApp" width="320">
  <img src="screenshots/athleteapp-profil-trenera.jpg" alt="Profil trenera AthleteApp" width="320">
</p>

Kolejne zrzuty prezentujące komunikator, kalendarz, pomiary i panel administracyjny zostaną dodane w następnych aktualizacjach repozytorium.

## Technologie

AthleteApp jest rozwijana jako aplikacja webowa/PWA. W projekcie wykorzystywane są między innymi:

- Python i Flask;
- SQLAlchemy;
- Flask-Migrate i Alembic;
- Jinja2;
- JavaScript;
- Tailwind CSS;
- Flask-SocketIO z mechanizmem awaryjnego odpytywania serwera;
- Service Worker i manifest PWA;
- relacyjna baza danych;
- testy kontroli dostępu i bezpieczeństwa.

Szczegółowa architektura, konfiguracja infrastruktury oraz kod źródłowy pozostają prywatne.

## Status projektu

AthleteApp jest aktywnie rozwijana i dostępna pod adresem [athleteapp.pl](https://athleteapp.pl/). Funkcje mogą być rozbudowywane i zmieniać się wraz z kolejnymi wersjami aplikacji.

## Autor

Projekt rozwija **Tomek** — [@tomek_ats](https://www.instagram.com/tomek_ats/).

## Prawa do projektu

Kod źródłowy AthleteApp nie jest częścią tego repozytorium. Nazwa projektu, opisy, układ aplikacji, grafiki i zrzuty ekranu nie są udostępniane na licencji open source. Szczegóły znajdują się w pliku [RIGHTS.md](RIGHTS.md).

