# piotr-idzczak-hub

Statyczny prototyp strony autorskiej „Piotr Idźczak” pod GitHub Pages. Jeden plik `index.html` (HTML/CSS/vanilla JS) i manifest `data/manifest.json` z ogólnymi placeholderami. Bez serwera, bez zależności.

## Struktura

```
index.html            # cała strona: motywy, nawigacja, boot, matrix, audio, addContent()
data/manifest.json    # treści, linki, placeholdery, klucz archiwum (tu podmieniasz teksty)
assets/
  img/watcher/        # grafiki do The Watcher Innsmouth
  img/library/        # okładki i ilustracje do Biblioteki
  img/code/           # postery/zrzuty do CODE
  video/watcher/      # klipy do The Watcher Innsmouth
  video/code/         # zwiastuny prototypów do CODE
  audio/              # opcjonalnie ambient.mp3
scripts/              # miejsce na skrypty pomocnicze (np. check-assets.mjs)
README.md
```

## Co gdzie podmieniać

- **Teksty, linki, karty, pozycje biblioteki, zwiastuny, archiwum:** `data/manifest.json`.
- **Linki zewnętrzne** (hub, linki społecznościowe, oferta zbioru, projekty): pola `url`, `hub`, `link` w manifeście. Dopóki zostaje `"#"`, link nic nie robi i nie przełącza zakładki.
- **Grafika albo wideo:** wstaw plik do `assets/...`, a w pozycji manifestu ustaw `"src": "assets/img/watcher/kadr-01.jpg"` (dla wideo `poster` do podglądu) oraz `"placeholder": false`. Dopóki `placeholder` to `true` albo `src` to `null`, pokazuje się kafel zastępczy z nazwą slotu i nie ma żadnego żądania do pliku, więc nie ma 404.
- **Dźwięk:** ustaw `"audio.present": true` i wgraj `assets/audio/ambient.mp3`. Gdy plik nie istnieje albo się nie odtwarza, strona przełącza się na syntetyczny dźwięk Web Audio.
- **Klucz archiwum:** `archive.key` w manifeście. Zmień placeholder przed publikacją.

## Fallback manifestu

`index.html` zawiera wbudowaną kopię manifestu jako `window.DEFAULT_MANIFEST` (pierwszy blok `<script>`). Dzięki temu strona działa po otwarciu z dysku (`file://`), gdzie przeglądarka nie czyta `data/manifest.json`. **Jeśli zmieniasz `manifest.json`, zmień też ten blok, gdy strona ma działać bez serwera.** Na GitHub Pages wystarczy sam `data/manifest.json`.

## Dopisywanie wpisów (eksport do repozytorium)

1. Zakładka **Archiwum** → podaj klucz → formularz „Dopisywanie wpisów do manifestu”.
2. Dodaj wpis (sekcje: archiwum, biblioteka, prototypy, dziennik, CODE, karta The Watcher).
3. Kliknij **Pobierz manifest.json** (albo **Kopiuj JSON**).
4. Podmień nim `data/manifest.json` w repozytorium i zrób commit.

Z konsoli przeglądarki działa też `addContent(sekcja, wpis)` oraz `exportManifest()`. Wpisy żyją w pamięci karty, więc po odświeżeniu znikają, dopóki nie wyeksportujesz manifestu.

**Uwaga:** klucz archiwum jest sprawdzany w przeglądarce, więc nie jest zabezpieczeniem. Nie trzymaj tam treści, które mają być naprawdę prywatne.

## Działanie i zachowanie

- **Boot:** pokazuje się raz na sesję. Pominiesz go przyciskiem „Pomiń”, Enter, spacją albo Esc. Przy `prefers-reduced-motion` jest pomijany.
- **Matrix:** tło w `#matrix`. Wyłączysz je przyciskiem w topbarze (zapamiętywane w `localStorage`). Na mobile ma mniejszą gęstość i rzadsze klatki.
- **Wygląd (przełącznik w topbarze):** Dark Editorial / HUD (domyślny), Raw (czerń, kość słoniowa, akcent `#facc15`) i Czytnik (spokojna, ciepła ciemność z szeryfem, bez matrixa). Wybór zapamiętywany w `localStorage`. Fonty wyłącznie systemowe, bez zewnętrznych żądań.
- **Motywy zakładek:** każda zakładka ustawia `data-theme` na `<body>`, a zmienne CSS (`--accent`, `--rgb`) zmieniają akcent.
- **Brak 404:** strona nie odwołuje się do żadnych plików, których może nie być. Favicon jest wbudowany jako data URI.

## Publikacja na GitHub Pages

Repozytorium → **Settings → Pages → Deploy from a branch** → gałąź `main`, katalog `/ (root)`. Adres to `https://<login>.github.io/piotr-idzczak-hub/`.
