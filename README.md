# PhotoZineForge // A4 & US Letter ✂️📸

**PhotoZineForge** (`v2.3.0`) to lekkie, minimalistyczne narzędzie webowe służące do automatycznego składu i impozycji (rozłożenia składek na arkuszu) mikro-photo-zinów. Aplikacja pozwala szybko przygotować 8-stronicową publikację fotograficzną z jednego arkusza papieru formatu **A4** lub **US Letter**, zadrukowanego jednostronnie.

Aplikacja działa w 100% w przeglądarce użytkownika (client-side) – zdjęcia nie są wysyłane na żaden serwer zewnętrzny, co gwarantuje pełną prywatność i szybkie działanie.

---

## 🚀 Główne funkcje

* **Automatyczna impozycja drukarska (A4 / US Letter):** automatyczny układ i rotacja stron zgodnie ze schematem składania zinu z jednej kartki (górny rząd obrócony o 180°: str. 7, 6, 5, 4; dolny rząd 0°: str. 8, 1, 2, 3) z bezpiecznym marginesem **5 mm** (passe-partout).
* **Masowy i pojedynczy upload zdjęć:** możliwość wgrania do 8 zdjęć naraz lub przypisania pojedynczego pliku przez kliknięcie w wybraną stronę makiety oraz szybkie usuwanie zdjęć (`×`).
* **Interaktywne Drag & Drop (Smart Swap):** przeciąganie i zamiana zdjęć między stronami bezpośrednio na makiecie bez utraty tekstu okładki przypisanego do strony 1.
* **Kadrowanie i skalowanie zdjęć:** automatyczna detekcja osi kadrowania (`X`/`Y`) na podstawie proporcji pliku i formatu papieru, suwak pozycji kadru oraz skalowanie zdjęcia w zakresie **40–100%**.
* **Personalizacja okładki (Overlay):** tytuł i podtytuł umieszczone bezpośrednio na zdjęciu, wybór kroju (`Sans-Serif`, `Serif`, `Monospace`), rozmiaru (`18–62 pt`), wyrównania bloku (H/V), koloru tekstu (czarny/biały) oraz 9 wariantów tła (brak + 8 kolorów).
* **Podpisy (Captions):** dodawanie podpisów na stronach 2–8 z wyborem wyrównania poziomego (poprawnie pozycjonowanych także na stronach odwróconych o 180°).
* **Kod QR na stronie 8:** generowanie lokalnego kodu QR w przeglądarce za pomocą `EasyQRCodeJS` (canvas 1024×1024 px) z wyborem rozmiaru (`20 / 27 / 35 / 40 mm`) i pozycji (H/V).
* **Filtr monochromatyczny:** globalny przełącznik zmieniający wszystkie zdjęcia na czarno-białe w podglądzie i w pliku PDF.
* **Instrukcja składania:** wbudowany popup z opisem krok po kroku i schematem `instrukcja.jpg`.
* **Eksport do PDF (`jsPDF`):** generowanie pliku gotowego do druku (`zine-forge-a4.pdf` / `zine-forge-letter.pdf`). Linie cięcia oraz teksty są wektorowe, zdjęcia są rasteryzowane przez Canvas jako JPEG (~254 DPI), a kod QR jako PNG.

---

## 🛠️ Uruchomienie

Aplikacja nie wymaga instalacji ani procesu budowania – wystarczy otworzyć plik `index.html` w przeglądarce. Do działania eksportu PDF i generatora kodów QR wymagane jest połączenie z internetem (biblioteki `jsPDF 2.5.1` oraz `EasyQRCodeJS 4.5.0` są ładowane z CDN).

---

## 📁 Struktura projektu

```text
photo-zine-forge/
├── index.html          # Struktura interfejsu użytkownika (DOM)
├── style.css           # Warstwa wizualna i układ makiety
├── app.js              # Logika biznesowa, stan, Canvas, QR i eksport PDF
├── icons/              # Ikony SVG przycisków wyrównania i instrukcji
├── instrukcja.jpg      # Graficzny schemat techniczny składania zina
├── README.md           # Dokumentacja projektu (PL)
├── Readme_EN.md        # Dokumentacja projektu (EN)
└── GEMINI.md           # Kompendium techniczne, changelog i dług technologiczny
```

---

## 📄 Licencja

MIT © 2026 Zbigniew Pietras
