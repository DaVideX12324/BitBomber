# Changelog — BitBomber

Istotne zmiany widoczne dla gracza i zmiany kompatybilności. Zasady numerów i etapów: `docs/wersjonowanie.md`
w repo hosta (Artefakt Wiedzy). Plany są w roadmapie README / liście zadań (notatki prywatne), nie tutaj.

## [Unreleased]

### Naprawiono
- Edytor pytań: liczba pytań odmieniana („2 pytania” zamiast „2 pytań”), błąd JSON przy imporcie podaje linię od 1 (było „linia 0”).

## [1.0.2] — 2026-11-24

### Dodano
- Wszystkie zestawy pytań z Artefaktu Wiedzy także w grze samodzielnej: biologia, fizyka i chemia, geografia, historia Polski, język angielski, język polski, matematyka, wiedza ogólna (włącza się je w edytorze pytań).

### Zmieniono
- Gra samodzielna: domyślnie „w grze” oba zestawy informatyki (szkoła podstawowa i technikum / studia) — ustawienie projektu `application/quiz/default_active_sets`.
- Quiz rywalizacji czytelniejszy: odpowiedzi oznaczone [1]–[4], a klawisze graczy w jednej linii w skrócie („Gracz 1: 1–4   Gracz 2: Num 1–4 lub 7–0”).

## [1.0.1] — 2026-11-24

### Dodano
- Zmiana klawiszy w Opcjach → Sterowanie (oba gracze, odpowiedzi i pauza; zajęty klawisz zamienia się miejscami, „Przywróć domyślne”). Zapis w user:// gry samodzielnej; w Artefakcie Wiedzy klawisze zmienia się w opcjach hosta.
- Wybór kilku zestawów pytań naraz (pola wyboru: jeden, kilka albo wszystkie).
- Pytania z power-upów czekają w kolejce: ❓ albo zamknięty power-up zebrany w trakcie innego pytania pojawia się po nim (wcześniej ❓ przepadał, a zamknięty power-up dawał się bez pytania). Kolejka przepada po śmierci.
- Edytor pytań (przycisk „✎ Edytuj” przy wyborze pytań w menu): zestawy włączane „w grze”, własne pytania, import i eksport JSON — także bez Artefaktu Wiedzy (wybór zapisany w user://; domyślnie w grze tylko „Informatyka – szkoła podstawowa”).
- Wyjaśnienia pytań w quizie ostatniej szansy: po odpowiedzi pytanie może pokazać „Wyjaśnienie: …” (pole `explanation`, edytor pytań); pauza wydłuża się wg długości tekstu (do 8 s). Pytania na polu w trakcie gry — bez wyjaśnień.

### Zmieniono
- Opcje gry samodzielnej w stylu menu (zakładki Ekran / Dźwięk / Sterowanie); głośność zapisuje się.
- Podpowiedź sterowania pod menu pokazuje aktualne klawisze.

### Naprawiono
- Gra samodzielna: teksty z tłumaczeń (instrukcja, ekran końca rundy, HUD, opcje) pokazywały klucze typu `bb.help.body`.
- Gra samodzielna: pauza nie miała przypisanego klawisza w opcjach (Esc działał tylko jako „wstecz”).
- Gracz 2: odpowiedzi na klawiaturze numerycznej były przesunięte (Num 1 odpowiadał „C”), bomba była pod Ctrl zamiast Num 0; nazwy klawiszy numerycznych przy wyłączonym NumLocku (End, Insert…).
- Instrukcja: pogrubione nagłówki mniejsze niż tekst.

## [1.0.0] — 2026-11-17

Pierwsze stabilne wydanie: zakres gry meczowej (dwa tryby, 28 map, boty na 3 poziomach, quizy w grze, oprawa, sesja z hostem).

### Zmieniono
- Boty łatwe i średnie słabsze, żeby dało się je pokonać: myślą rzadziej (co 0,3 / 0,15 s zamiast 0,04), wolniej chodzą, rzadziej atakują i przez chwilę (0,6 / 0,35 s) nie widzą świeżo położonej bomby przeciwnika — można je złapać w pułapkę. Trudne bez zmian.
- Zasięg bomby rośnie najwyżej do 5 pól (było 7) — pod koniec rundy wybuchy nie zajmują całej planszy; po dojściu do limitu nad graczem „Zasięg maks.”.
- Wybór zestawu pytań w menu pokazuje nazwę zestawu zamiast nazwy pliku.
- Odpowiedzi na pytania po śmierci (Last Chance, quiz odrodzenia) tylko klawiszami 1–4 (Gracz 2: Num 1–4 lub 7–0) — klawisze ruchu już nie odpowiadają przypadkiem.

### Naprawiono
- Uruchomienie samodzielne: muzyka w menu (odtwarzacz dodawany, zanim scena startowa była gotowa).

## [0.9.1-beta] — 2026-11-05

### Dodano
- `credits.json` z autorami assetów (pole `credits` w manifeście, ekran „Autorzy” w hoście).
- Zamknięte power-upy: część power-upów ma znaczek ❓ — po zebraniu pytanie, power-up tylko za dobrą odpowiedź.

### Zmieniono
- Nazwa power-upu nad graczem po zebraniu; w Instrukcji opis zamkniętych power-upów.
- Ruch: mniejsze ciało gracza (52 zamiast 62 px) i wyrównywanie do korytarza z pełną prędkością — mniej „przyciągania” do kratek.

### Naprawiono
- Motyw UI nie ładował się na świeżym klonie (font z folderu z `.gdignore`).

## [0.9.0-beta] — 2026-10-24

Pierwsza wersjonowana Beta — punkt odniesienia. Zakres gry meczowej jest kompletny; dalej testy i balans.
Opisuje stan gry, nie zmiany względem poprzedniego wydania (wcześniej moduł miał zastępczy numer `0.1.0`).

### Zawartość
- **Gra:** 1–2 graczy lokalnie + 0–3 botów (do 4), trzy poziomy trudności botów i pytań.
- **Tryby:** Ostatni żywy i Zabójstwa (odradzanie, dogrywka); warunek meczu „pierwszy do X” albo „najwięcej w Y rundach”;
  nagła śmierć po 3 minutach.
- **Mapy:** 28 — 27 układów z Bomb It 7 (9 motywów × 3 warianty) + klasyczna 17×17.
- **Rozgrywka:** reakcja łańcuchowa, kopanie bomb, power-upy (bomba, zasięg, szybkość, życie, kopanie, tarcza, gwiazdka)
  z wagami i dorzucaniem jak w Bomb It.
- **Quizy w grze:** ostatnia szansa (Ostatni żywy), pytanie-bonus ❓ bez pauzy, quiz odrodzenia (Zabójstwa).
- **Boty:** profile zachowań z Bomb It 7 (`resources/ai/bot_profiles.json`), ucieczka z czasem do wybuchu.
- **Oprawa:** grafika, 12 efektów i muzyka (menu, walka) generowane skryptami; UI w stylu arcade (motyw `bb_theme.tres`).
- **Host:** konfiguracja sesji z Artefaktu Wiedzy, wynik i statystyki do historii sesji („Ostatnio: …” w menu hosta).

### Kompatybilność
- Tryb embedded wymaga hosta z `ModuleHostApi.session_config` / `finish_session` i `SessionResults` (host `0.8.0-alpha`).
  Działa też samodzielnie.

### Znane ograniczenia
- Brak dłuższego grania ręcznego — trudność botów, czytelność pytań w biegu i muzyka do sprawdzenia.
- Bot nie kopie bomb celowo; brak kampanii (rozszerzenia po 1.0).
