# 18. Losowanie: kręcenie bez zdradzania wyniku i przełącznik animacji

Ten przewodnik zaczyna się tam, gdzie kończy się przewodnik 17 (z poprawką `app.spinToCountry` w `settings.js`).

## Co się zmienia i dlaczego

**1. Animacja nie zdradza wyniku.** W wersji z przewodnika 17 kamera od początku leciała w stronę wylosowanego kraju: zmieniała szerokość geograficzną i przybliżała się, więc po kilku sekundach było widać, gdzie wyląduje. Teraz:
- glob kręci się na wschód przez cały `duration`, w stałym, szerokim widoku (bez przybliżania i bez przechylania w stronę wyniku);
- robi pełny obrót co `turnTime` ms (przy 8 s i 2,5 s to 3 obroty) i zwalnia jak koło ruletki;
- zatrzymuje się tak, że wylosowany kraj jest na wprost kamery (ta sama długość geograficzna);
- błyskają tylko kraje z puli, które są **widoczne**, czyli blisko środka widocznej strony globu. Gdy pod kamerą jest ocean albo żaden kraj z puli nie jest widoczny, nic nie świeci (wcześniej świecił najbliższy kraj, nawet z drugiej strony globu);
- przybliżenie na wylosowany kraj dzieje się **dopiero po zatrzymaniu**. To jest moment odkrycia.

**2. Przełącznik animacji.** W oknie **Random country**, obok przycisku Cancel, jest pole wyboru **Spin the globe**. Po odznaczeniu wynik pokazuje się od razu, jak przed przewodnikiem 17. Ustawienie jest zapisywane razem z motywem (`settings.randomSpin`), więc zostaje po odświeżeniu strony i trafia do eksportu.

Zmieniasz sześć plików: `src/libs/constants.js`, `src/utils/globe.js`, `src/utils/storage.js`, `src/utils/settings.js`, `index.html` i `src/styles/main.css`.

---

## Krok 1: `src/libs/constants.js`

Linia `spin` (pod blokiem `view`) wygląda teraz tak:

```js
    spin: { duration: 8000, reach: 0.6 },
```

Zamień ją na:

```js
    spin: { duration: 8000, turnTime: 2500, reach: 0.9 },
```

- `turnTime`: ile milisekund ma trwać jeden pełny obrót globu. Liczba obrotów to `duration / turnTime` zaokrąglone, ale co najmniej 1.
- `reach` rośnie z 0.6 do 0.9 radiana (około 52°). Teraz to granica "widoczności": kraje dalej od środka widoku leżą przy krawędzi albo za horyzontem i nie błyskają. Przy 0.6 błyski byłyby rzadkie, bo glob kręci się w szerokim widoku i dużo krajów jest przy brzegu.

---

## Krok 2: `src/utils/globe.js`

Zamieniasz dwie funkcje: `app.spinToCountry` i `app.findNearbyCandidate`. Funkcje `app.flashCountry`, `app.stopSpin` i `app.finishSpin` zostają bez zmian.

Znajdź fragment, który zaczyna się od komentarza:

```js
    // The drawn country is decided before the animation starts; the camera turns towards it and slows down like a
    // roulette wheel, lighting up candidates that pass under it, so the flashes are only for show
    app.spinToCountry = function (country, candidates) {
```

i kończy się na końcu `app.findNearbyCandidate`, czyli tuż przed `app.flashCountry`:

```js
        if (nearby.length) return nearby[Math.floor(Math.random() * nearby.length)];
        return others.reduce((best, candidate) => (distance(candidate) < distance(best) ? candidate : best));
    };

    app.flashCountry = function (country) {
```

Zaznacz wszystko **od linii `// The drawn country is decided…` do `};` kończącego `app.findNearbyCandidate` włącznie** (linia `let spin = null;` nad komentarzem i `app.flashCountry` pod spodem zostają) i wklej w to miejsce:

```js
    // The drawn country is decided before the animation starts. The globe spins at a fixed wide view and slows down
    // like a roulette wheel while visible candidates light up, so neither the tilt nor the zoom gives the result away;
    // only after it stops does the camera zoom in on the drawn country
    app.spinToCountry = function (country, candidates) {
        app.stopSpin();
        app.clearSelection();

        const animate = app.store.settings.randomSpin && candidates.length > 1 && !matchMedia("(prefers-reduced-motion: reduce)").matches;
        if (!animate) return app.selectCountry(country, true);

        const { duration, turnTime } = app.constants.spin;
        const start = app.globe.pointOfView();
        const view = {
            lat: Math.max(-30, Math.min(30, start.lat)),
            altitude: Math.max(start.altitude, app.fitAltitude(app.constants.view.initial.altitude)),
        };
        // Always east, a full turn every turnTime, and stopping with the drawn country in front of the camera
        const turns = Math.max(1, Math.round(duration / turnTime));
        const deltaLng = ((((country.view.lng - start.lng) % 360) + 360) % 360) + 360 * turns;
        const began = performance.now();
        let nextFlash = 0;

        const step = (now) => {
            const t = Math.min(1, (now - began) / duration);
            const eased = 1 - (1 - t) ** 3;
            // The camera settles into the wide view during the first 15% of the spin
            const settle = Math.min(1, t / 0.15);
            const lat = start.lat + (view.lat - start.lat) * settle;
            const lng = start.lng + deltaLng * eased;
            const altitude = start.altitude + (view.altitude - start.altitude) * settle;

            app.globe.pointOfView({ lat, lng, altitude }, 0);
            if (t >= 1) return app.finishSpin();

            // Flashes start every few frames and stretch to half a second, near the end only the drawn country is lit
            if (now - began >= nextFlash) {
                app.flashCountry(t > 0.92 ? country : app.findVisibleCandidate(candidates, lat, lng));
                nextFlash = now - began + 40 + 460 * t ** 2;
            }

            spin.frame = requestAnimationFrame(step);
        };

        // Any click, scroll or key press skips straight to the result
        const skip = () => app.finishSpin();
        spin = { country, skip, frame: requestAnimationFrame(step) };
        for (const type of ["pointerdown", "wheel", "keydown"]) window.addEventListener(type, skip, { capture: true });
    };

    // A random candidate on the visible side of the globe near the camera's center, or none while the camera is over
    // the ocean or the candidates are all on the far side
    app.findVisibleCandidate = function (candidates, lat, lng) {
        const visible = candidates.filter(
            (candidate) => candidate !== app.spinCountry && geoDistance([candidate.view.lng, candidate.view.lat], [lng, lat]) < app.constants.spin.reach,
        );
        return visible.length ? visible[Math.floor(Math.random() * visible.length)] : null;
    };
```

Uwaga: koniec `app.spinToCountry` to teraz `};` ze średnikiem. W Twojej wersji był sam `}`.

### Co się zmieniło w `app.spinToCountry`

**Warunek animacji.** Zamiast dwóch warunków w jednym `if` jest zmienna `animate` z trzema:
- `app.store.settings.randomSpin`: nowy przełącznik (kroki 3–6);
- `candidates.length > 1`: przy jednym kraju nie ma czego losować;
- brak systemowego ograniczenia ruchu.

Jeśli którykolwiek warunek nie jest spełniony, od razu `selectCountry(country, true)`, czyli lot prosto do wyniku.

**Neutralny widok (`view`) zamiast celu (`end`).** Wcześniej kamera zmierzała do `end`, czyli szerokości geograficznej i przybliżenia wylosowanego kraju. To zdradzało wynik. Teraz zmierza do `view`:
- `lat`: obecna szerokość geograficzna, przycięta do zakresu od -30° do 30°. `Math.max(-30, Math.min(30, x))` to przycięcie do przedziału: jeśli ktoś patrzył na biegun, kamera zjedzie bliżej równika i widać więcej lądów. Nie zależy to od wyniku.
- `altitude`: oddalenie co najmniej takie jak przy starcie strony (`view.initial.altitude`, czyli cały glob w kadrze). Gdy ktoś był przybliżony na jeden kraj, kamera się oddala. Gdy był już daleko, zostaje.

**Obroty (`turns`, `deltaLng`).** `deltaLng` to łączny obrót w stopniach. Działanie `((x % 360) + 360) % 360` sprowadza różnicę długości do zakresu od 0 do 360. Samo `%` w JS potrafi dać wynik ujemny (`-20 % 360` daje `-20`), a `+ 360` i drugie `% 360` to naprawia (wychodzi `340`). Dzięki temu glob zawsze kręci się w jedną stronę (na wschód) i staje dokładnie na długości wylosowanego kraju. Do tego dochodzi `360 * turns`, czyli pełne obroty.

**Klatka (`step`).**
- `lng` dalej podąża za `eased` (ease-out cubic): szybko na początku i coraz wolniej. Przy kilku obrotach daje to efekt kręcącego się i hamującego koła.
- `lat` i `altitude` używają `settle`, który rośnie od 0 do 1 w pierwszych 15% czasu, a potem stoi na 1. Kamera płynnie przechodzi do szerokiego widoku na początku i potem już się nie zmienia, więc nic nie podpowiada wyniku. Zniknął też "łuk" z `Math.sin`.
- Ostatni błysk wylosowanego kraju zaczyna się przy `t > 0.92` (wcześniej 0.9). Glob już prawie stoi, a ten kraj jest na wprost kamery.
- Po `t >= 1` funkcja `finishSpin()` wywołuje `selectCountry(country, true)`, a `focusCountry` dopiero wtedy przybliża kamerę. To jest zaskoczenie na koniec. Tę funkcję masz już z przewodnika 17.

### `app.findVisibleCandidate` zamiast `app.findNearbyCandidate`

Bierze z puli kraje (bez tego, który właśnie świeci), których środek jest bliżej niż `reach` od środka widoku, i losuje jeden z nich. Jeśli takich nie ma, zwraca `null`, a `flashCountry(null)` gasi błysk. Stara wersja w takiej sytuacji brała najbliższy kraj z całego globu, czyli często niewidoczny, z drugiej strony. Nowa nazwa mówi, co funkcja robi.

---

## Krok 3: `src/utils/storage.js` (zapamiętanie ustawienia)

### 3a. Wartość domyślna w `app.createEmptyStore`

W funkcji `app.createEmptyStore` jest teraz linia:

```js
            settings: { theme: document.documentElement.dataset.theme || "dark" },
```

Zamień ją na:

```js
            settings: { theme: document.documentElement.dataset.theme || "dark", randomSpin: true },
```

Nowe dane (i stare, które nie mają tego pola) zaczynają z włączoną animacją.

### 3b. Odczyt w `app.normalizeStore`

W funkcji `app.normalizeStore` jest linia z motywem:

```js
        if (["light", "dark"].includes(data.settings?.theme)) store.settings.theme = data.settings.theme;
```

**Pod nią** dodaj jedną linię, tak żeby było:

```js
        if (["light", "dark"].includes(data.settings?.theme)) store.settings.theme = data.settings.theme;
        if (typeof data.settings?.randomSpin === "boolean") store.settings.randomSpin = data.settings.randomSpin;
```

`normalizeStore` buduje dane od zera (z `createEmptyStore`) i przepisuje tylko to, co jest poprawne. Bez tej linii zapisane `false` ginęłoby przy każdym odświeżeniu i animacja znów byłaby włączona. `typeof … === "boolean"` przepuszcza tylko `true` albo `false`, więc śmieci z ręcznie edytowanego pliku zostaną zignorowane.

---

## Krok 4: `index.html` (pole wyboru w oknie losowania)

Na dole okna `random-dialog` jest teraz:

```html
            <div class="dialog-actions">
                <span class="dialog-spacer"></span>
                <button class="button" id="random-cancel">Cancel</button>
            </div>
        </dialog>
```

Dodaj `<label>` z polem wyboru **przed** `dialog-spacer`, tak żeby było:

```html
            <div class="dialog-actions">
                <label class="dialog-check">
                    <input type="checkbox" id="random-spin" />
                    Spin the globe
                </label>
                <span class="dialog-spacer"></span>
                <button class="button" id="random-cancel">Cancel</button>
            </div>
        </dialog>
```

`<input>` w środku `<label>` sprawia, że kliknięcie w napis też przełącza pole. `dialog-spacer` (`flex: 1`) zajmuje wolne miejsce, więc pole jest po lewej, a Cancel po prawej.

---

## Krok 5: `src/styles/main.css`

Znajdź regułę:

```css
.dialog-spacer {
    flex: 1;
}
```

i **pod nią** (przed `.button {`) dodaj:

```css
.dialog-check {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    color: var(--text-muted);
    font-size: 14px;
    cursor: pointer;
}

.dialog-check input {
    width: 16px;
    height: 16px;
    margin: 0;
    accent-color: var(--accent);
    cursor: pointer;
}
```

`accent-color` koloruje systemowe pole wyboru kolorem akcentu strony, bez budowania własnego. `--text-muted` to przygaszony kolor tekstu, który już jest w motywie (nie `--muted`, takiej zmiennej w tym pliku nie ma).

---

## Krok 6: `src/utils/settings.js`

### 6a. Element na liście w `app.bindSettings`

Na liście id na początku `app.bindSettings` jest:

```js
            "random-groups",
            "random-group-options",
            "theme",
```

Dodaj `"random-spin",` pod `"random-group-options",`:

```js
            "random-groups",
            "random-group-options",
            "random-spin",
            "theme",
```

### 6b. Zapis po kliknięciu

Dalej w `app.bindSettings` jest linia:

```js
        elements["random-cancel"].addEventListener("click", () => app.closeDialog(elements["random-dialog"]));
```

**Pod nią** dodaj pustą linię i obsługę pola, tak żeby było:

```js
        elements["random-cancel"].addEventListener("click", () => app.closeDialog(elements["random-dialog"]));

        elements["random-spin"].addEventListener("change", () => {
            app.store.settings.randomSpin = elements["random-spin"].checked;
            app.saveState();
        });
```

Zdarzenie `change` przychodzi po każdym przełączeniu pola. `saveState()` zapisuje dane w przeglądarce, tak jak przy zmianie motywu.

### 6c. Stan pola przy otwarciu okna

Na końcu `app.openRandomDialog` są linie:

```js
        app.openDialog(elements["random-dialog"]);
        elements["random-dialog"].querySelector(".option:not(:disabled)")?.focus();
    };
```

**Nad** `app.openDialog(…)` dodaj jedną linię:

```js
        elements["random-spin"].checked = app.store.settings.randomSpin;
        app.openDialog(elements["random-dialog"]);
        elements["random-dialog"].querySelector(".option:not(:disabled)")?.focus();
    };
```

Pole jest ustawiane przy każdym otwarciu okna, a nie raz przy starcie. Dzięki temu pokazuje dobry stan także po imporcie danych albo resecie, które zmieniają `app.store`.

---

## Jak sprawdzić

1. Ustawienia → **Random country**: pod listą, po lewej, jest zaznaczone **Spin the globe**.
2. **Any country**: glob przechodzi do szerokiego widoku i kręci się około 3 razy, coraz wolniej. Błyskają tylko kraje na widocznej stronie, a nad oceanem nic nie świeci. Do końca nie widać, gdzie wyląduje. Po zatrzymaniu kamera przybliża się na wylosowany kraj i otwiera się panel.
3. Kliknięcie albo klawisz w trakcie: od razu wynik.
4. Odznacz **Spin the globe** i wylosuj: wynik od razu, bez kręcenia. Odśwież stronę i otwórz okno ponownie: pole dalej jest odznaczone.
5. W konsoli nie ma nowych błędów.

Do dostrojenia w `constants.js`: `duration` (cała animacja), `turnTime` (krótszy daje więcej obrotów, czyli szybsze kręcenie) i `reach` (większy oznacza błyski także bliżej krawędzi globu).
