# Dokumentacja i Kompendium Projektu: PhotoZineForge 🧠🤖

Niniejszy plik `GEMINI.md` stanowi oficjalną dokumentację techniczną, rejestr zmian (Changelog) oraz bazę wiedzy projektu **PhotoZineForge**. Jest to kompletny zapis ewolucji oprogramowania, decyzji architektonicznych oraz planów rozwojowych, wypracowany wspólnie przez **Zbigniewa Pietrasa** (Autora projektu) oraz **Gemini** (Asystenta AI ds. Architektury i DTP).

---

## 1. O Aplikacji (Idea i Założenia)

**PhotoZineForge** to wyspecjalizowane, lekkie narzędzie webowe służące do automatycznego składu i impozycji (elektronicznego rozłożenia stron na arkuszu drukarskim) mikro-zinów fotograficznych (*photo-zines*). 

Aplikacja pozwala na stworzenie kompletnej, 8-stronicowej publikacji (wliczając okładkę oraz stronę tylną) z **jednego arkusza papieru zadrukowanego jednostronnie**.

### 🧩 Istota Problemu DTP
Aby po wydrukowaniu, nacięciu i złożeniu strony układały się w prawidłowej kolejności, na arkuszu muszą zostać rozmieszczone w specyficznej, nieliniowej konfiguracji, gdzie górny rząd stron jest obrócony o 180°. **PhotoZineForge automatyzuje ten proces całkowicie.**

### 🔒 Prywatność i Technologia
Aplikacja działa w 100% po stronie klienta (Vanilla JavaScript). Zdjęcia są przetwarzane wyłącznie w pamięci przeglądarki (Canvas/Blob). Żadne dane nie opuszczają urządzenia użytkownika.

---

## 2. Funkcjonalności Zrealizowane i Historia Zmian

### v3.1.0
* **Skalowanie podglądu zgodne z PDF (`--px-per-mm`):** Dodanie funkcji `syncPreviewScale()` (aktualizowanej przy renderze i na `window.resize`), dzięki której margines bezpieczny `5 mm`, nakładka okładki, podpisy (captions) oraz kod QR w podglądzie skalują się proporcjonalnie do rzeczywistych wymiarów arkusza PDF (`A4`/`US Letter`). Poprawka fallbacku rozmiaru QR (`15` → `20 mm`).
* **Spójne skalowanie i detekcja kadru obrazów:** Skalowanie zdjęć (`photoSize`) w podglądzie liczone względem strefy bezpiecznej (`cell - 2 × 5 mm`) oraz aktualizacja `targetRatio` w `handleSingleFile()` / `handleBulkFile()` pod proporcje strefy bezpiecznej (`64.25/95` dla A4, `59.85/97.95` dla Letter), zgodnie z `generatePDF()`.

### v2.3.0
* **Synchronizacja wersji i dokumentacji:** Ujednolicenie numeru wersji do `v2.3.0` w `index.html`, `app.js`, `style.css`, `README.md`, `Readme_EN.md` i `GEMINI.md` oraz aktualizacja dokumentacji względem rzeczywistego stanu kodu (w tym stanu długu technologicznego).

### v2.2.3
* **Poprawka tła tekstu okładki w PDF:** Uzupełnienie palety kolorów tła (`black`, `white`, `red`, `blue`, `green`, `orange`, `purple`, `violet`) w funkcji `generatePDF()` dla okładki zwykłej i obróconej.

### v2.2.2
* **Poprawka podpisów (Captions) w PDF:** Ręczne obliczanie pozycji `capX` i lustrzanego wyrównania `left`/`right` dla stron obróconych o 180° (zamiast opcji `align` w `jsPDF`), aby napis trafiał dokładnie w prostokąt tła przy zewnętrznej krawędzi strony.

### v2.2.1
* **Ujednolicenie list rozwijanych (`select`):** Spójny styl `.custom-select` (czarne obramowanie, brak zaokrągleń, niestandardowa strzałka).
* **Zmiana etykiety przycisku PDF:** Etykieta eksportu zmieniona na „EKSPORTUJ ARKUSZ JAKO PDF”.
* **Ujednolicenie wysokości przycisków:** Wysokość `.upload-btn-main` zrównana z `.flat-btn`.
* **Oczyszczenie interfejsu:** Usunięcie opisu pod głównym tytułem makiety w obszarze roboczym.
* **Standaryzacja układu makiety:** Usunięcie dynamicznego skalowania szerokości siatki (wcześniej 94.07% dla US Letter względem A4) w celu zachowania jednakowych marginesów i paddingu; proporcje arkusza są utrzymywane przez `aspect-ratio` (`1.4142` dla A4, `1.2941` dla Letter).
* **Rozszerzona paleta kolorów tła okładki:** Dodanie kolorów `red`, `blue`, `green`, `orange`, `purple`, `violet` do `none`, `black`, `white`.
* **Wyrównanie obszaru roboczego (Workspace):** Zmiana wyrównania pionowego na `flex-start`.
* **Przebudowa nagłówka paska bocznego (Sidebar):** Informacje o wersji i licencji przeniesione bezpośrednio pod rok i nazwisko autora, nad przyciskiem instrukcji.
* **Optymalizacja popupu instrukcji:** Szerokość zwiększona do `80%` okna przeglądarki oraz dodane przewijanie (`overflow-y: auto`) dla wysokości powyżej `80vh`.

### v2.1.2
* **System Ikon SVG:** Zastąpienie tekstowych ikon plikami SVG (`icons/`) dla kontrolek wyrównania (`align`, `valign`).
* **Inteligentny Kontrast:** Filtr `invert(1)` w CSS dla aktywnych przycisków.
* **Optymalizacja Layoutu:** Ujednolicenie przycisków pozycjonowania (H/V) do spójnej siatki poziomej.

### v2.1.1
* **Cover Overlay System:** Przejście z wcześniejszego dzielonego układu okładki (obraz u góry / ciemnoszary blok tekstu u dołu) na system nakładki (overlay). Tytuł i podtytuł są wyświetlane bezpośrednio na zdjęciu zajmującym całą stronę.
* **Proporcjonalne Passe-partout Tekstu:** Dynamiczny `padding` bloku tekstu na okładce skalowany wraz z rozmiarem czcionki.
* **Zoptymalizowana Impozycja Okładki:** Synchronizacja kadrowania (crop) i skalowania zdjęć na okładce w UI i w silniku PDF.

### v2.1.0
* **Black & White Aesthetic:** Minimalistyczny, kontrastowy interfejs czarno-biały.
* **Zoptymalizowany Panel Boczny:** Sekcje funkcyjne (Format, Zdjęcia, Tekst Okładki, Kod QR, Edycja Zdjęć, Podpisy).
* **System Masowego Uploadu:** Wgranie do 8 zdjęć naraz z przypisaniem do kolejnych stron.
* **Interaktywna Makieta v2:** Upload przez kliknięcie w komórkę siatki oraz szybkie usuwanie (`×`).
* **Zaawansowane Pozycjonowanie Okładki:** Kontrola wyrównania H/V oraz kolorystyki tekstu i tła.
* **Lokalne Kody QR:** Generowanie kodów QR w przeglądarce (strona 8) z pozycjonowaniem.
* **Globalny Filtr Monochromatyczny:** Przełącznik wersji czarno-białej (UI i PDF).
* **System Podpisów (Captions):** Opisy na stronach 2–8 z kontrolą wyrównania poziomego.

### v2.0.0 (fundament wersji 2.x)
* **Interaktywny System Reorganizacji (Drag & Drop):** Przeciąganie zdjęć między stronami na makiecie z logiką **Smart Swap** (treść okładki pozostaje przypisana do strony 1).
* **Wieloformatowość DTP (ISO A4 vs US Letter):** Obsługa `A4` oraz `US Letter` w UI i silniku PDF.
* **System Globalnego Passe-partout i Skalowania:** Suwak `Photo Size` (`40–100%`) i wymuszony margines bezpieczny `5 mm`.
* **Podgląd Nawigacyjny (Upright Badges):** Czytelne numery stron w rogu komórki (odwracane w górnym rzędzie).
* **Matryca Impozycji v2:** Góra (180°): str. 7, 6, 5, 4. Dół (0°): str. 8, 1 (Cover), 2, 3.

---

## 3. Plany Rozwojowe i Nadchodzące Funkcje

### 3.1. Zaawansowane Systemy Passe-partout
* Implementacja wyboru koloru passe-partout (Białe / Czarne).
* **Asymetryczne Przesunięcie Y:** Możliwość przesuwania zdjęcia w pionie wewnątrz pola strony.

### 3.2. Podpisy *(Zrealizowane w v2.1.0)*
* Wdrożone w systemie Captions.

### 3.3. Interaktywna Wizualizacja Finalna (Zine Preview)
* Moduł pozwalający na podejrzenie zina w formie cyfrowej „książeczki” (strona po stronie 1–8) w popupie z opcją przewijania.

### 3.4. Zmiana informacji o formacie w `<div class="workspace-header">` *(Zrealizowane w v2.1.0)*

### 3.10. Angielska wersja aplikacji *(Częściowo: dodano `Readme_EN.md`)*
* Interfejs aplikacji (`index.html`, `app.js`) jest obecnie nadal wyłącznie w języku polskim; brak przełącznika języka.

### 3.11. Ikona aplikacji (Favicon / ikony mobilne)
* Dodanie ikonki widocznej w zakładce przeglądarki oraz na urządzeniach mobilnych.

---

## 4. Baza Wiedzy i Rozwiązywanie Problemów

### 4.1. Poprawka Skalowania Czcionki w jsPDF
* **Rozwiązanie:** Przelicznik `0.6` dla tytułu okładki (`0.6` jego wartości dla podtytułu) oraz kalkulator interlinii oparty na milimetrach (`1 pt = 0.3527 mm`).

### 4.2. Synchronizacja Layoutu (Race Condition)
* **Rozwiązanie:** Zastosowanie `requestAnimationFrame` oraz nasłuchiwania `onload` dla obrazów, aby obliczenia wymiarów następowały po załadowaniu obrazu / wyrenderowaniu DOM.

### 4.3. Problem „Białego Ekranu” (Shadow Overflow)
* **Rozwiązanie:** Zamiana masywnych cieni typu spread na bezpieczne `inset box-shadow: 5mm`, co zapobiega zakrywaniu elementów interfejsu poza siatką makiety.

### 4.4. Obsługa QR i Captions w PDF (v2.1.0)
* **Rozwiązanie:** Generowanie QR do Canvas i renderowanie podpisów wewnątrz Safe Area (z korektą wyrównania dla stron odwróconych w v2.2.2).

### 4.5. Poprawka Kadrowania Okładki (v2.1.1)
* **Rozwiązanie:** Zsynchronizowanie obliczania `cropMode` (`X`/`Y`) dla okładki w `handleSingleFile` oraz `handleBulkFile` dla pełnostronicowego układu overlay (`targetRatio` spójny z pozostałymi stronami).

### 4.6. Poprawka utraty fokusu pola QR Code URL oraz ulepszenie renderowania QR
* **Fokus:** Pomijanie `renderEditors()` przy aktualizacji pola `url` w `handleQR`, co zapobiega przeładowywaniu DOM i utracie fokusu podczas wpisywania adresu.
* **Jakość, rozmiar i wyrównanie:**
    * Przejście na **EasyQRCodeJS** (canvas `1024×1024 px`).
    * Wybór rozmiaru z listy (`20`, `27`, `35`, `40 mm`; domyślnie `20 mm` w `zineState`).
    * Centrowanie kodu QR względem jego środka geometrycznego (zamiast lewego górnego rogu).

---

## 5. Aktualna Struktura Stanu Aplikacji (`zineState`)

Stan odpowiada dokładnie definicji w `app.js` (linie 20–62):

```javascript
const zineState = {
    config: {
        paperFormat: "A4",       // "A4" | "LETTER"
        globalMonochrome: false,
        qrCode: {
            url: "",
            enabled: false,
            alignH: "center",    // "left" | "center" | "right"
            alignV: "bottom",    // "top" | "center" | "bottom"
            size: 20             // 20 | 27 | 35 | 40 (mm)
        }
    },
    // Strona 1: Okładka Przednia
    1: {
        isCover: true,
        text: "MÓJ ZIN",
        subtitle: "Podtytuł albumu",
        fontSize: 32,
        fontFamily: "sans-serif",
        imgObject: null,
        imgSrc: null,
        cropPercent: 50,
        cropMode: 'X',           // 'X' | 'Y'
        photoSize: 100,
        alignH: "center",
        alignV: "bottom",
        textColor: "white",
        textBgColor: "black"
    },
    // Strony 2–8
    2: {
        isCover: false,
        imgObject: null,
        imgSrc: null,
        cropPercent: 50,
        cropMode: 'X',
        photoSize: 100,
        caption: "",
        captionAlignH: "center"
    }
};
```

---

## 6. Dług Techniczny i Znane Problemy

### 6.1. Niezgodność Wyrównania Tekstu w PDF (Captions) *(Poprawione w v2.2.2)*
* **Opis:** Tekst podpisów na stronach odwróconych o 180° był błędnie umieszczany przy zgięciu i przesuwany przez opcję `align`. Po poprawce pozycja `capX` jest obliczana ręcznie i napis ląduje przy zewnętrznej krawędzi strony.

### 6.2. Brak natywnego wsparcia dla PDF/X
* **Status:** Ograniczenie biblioteki `jsPDF`.
* **Opis:** `jsPDF` nie generuje natywnie standardów PDF/X ani PDF/A wymaganych przez część drukarni.
* **Obejście:** Post-processing wygenerowanego pliku PDF narzędziami zewnętrznymi (np. Ghostscript, Adobe Acrobat) do standardu PDF/X-1a:2001.

### 6.3. Centralizacja definicji kolorów tła okładki *(Rozwiązane)*
* **Opis:** Usunięto duplikację definicji kolorów tła okładki — `renderEditors()`, `updatePreview()` oraz oba bloki w `generatePDF()` korzystają obecnie bezpośrednio ze stałej `COVER_BG_COLORS` (ujednolicono też przezroczystość na `0.8`). Usunięto martwy kod (`handleCoverTheme`, `zineState[1].theme`).

### 6.4. Pozostałe zidentyfikowane problemy w kodzie
* **Polskie znaki diakrytyczne w PDF:** standardowe fonty `jsPDF` (`helvetica`, `times`, `courier`) nie pokrywają pełnego zestawu polskich znaków (wymagane ew. osadzenie fontu TTF).
* **Wielolinijkowe teksty okładki w PDF:** w podglądzie działa `whiteSpace: "pre-line"`, a `generatePDF()` oblicza szerokość i wysokość bloku jak dla jednej linii.
* **Brak escapowania HTML w `renderEditors()`:** wartości pól (`text`, `subtitle`, `url`, `caption`) są wstawiane bezpośrednio do `innerHTML`.
* **Drobiazgi:** `setTimeout(..., 500)` przy `doc.save()` nie chroni przed opóźnionym renderem QR (canvas jest odczytywany wcześniej); startowy nagłówek `Makieta impozycji (składka drukarska)` w `index.html` zmienia się po przełączeniu formatu na `Makieta impozycji (A4)` / `(LETTER)`.

---

## 7. Metadane Projektu

* **Nazwa:** PhotoZineForge
* **Wersja:** v3.1.0 (Current Stable)
* **Autor:** Zbigniew Pietras
* **Licencja:** MIT
* **Technologie:** HTML5, CSS3, JS (ES6+), jsPDF 2.5.1, EasyQRCodeJS 4.5.0
