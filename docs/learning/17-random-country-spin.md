# 17. Losowanie kraju z animacją "ruletki"

## Co i po co

Dotąd **Random country** od razu przenosił kamerę do wylosowanego kraju. Teraz losowanie jest widowiskowe:

1. Kraj jest **losowany od razu, zanim ruszy animacja**. Wynik jest tak samo uczciwy jak wcześniej, a animacja to tylko efekt.
2. Kamera obraca się w stronę wylosowanego kraju jak koło ruletki: najpierw szybko, potem coraz wolniej. Przy losowaniu z dużej puli (np. "Any country") robi dodatkowo jeden pełny obrót globu.
3. W trakcie obrotu podświetlają się kraje z wybranej puli, które akurat są pod kamerą: na początku co kilka klatek, pod koniec co pół sekundy.
4. W ostatnich 10% czasu świeci już tylko wylosowany kraj. Na końcu zostaje zaznaczony i otwiera się jego panel, tak jak wcześniej.
5. Dowolne kliknięcie, przewinięcie albo klawisz od razu przeskakuje do wyniku.
6. Osoby z włączonym w systemie "ograniczeniem ruchu" (`prefers-reduced-motion`) i pule z jednym krajem dostają wynik od razu, bez animacji.

Zmieniasz trzy pliki: `src/libs/constants.js`, `src/utils/globe.js` i `src/utils/settings.js`.

---

## Krok 1: `src/libs/constants.js`

W obiekcie ustawień znajdź blok `view`. Teraz wygląda tak:

```js
    view: {
        initial: { lat: 30, lng: 15, altitude: 2 },
        minDistance: 110,
        maxDistance: 650,
        zoomStep: 0.7,
        transition: 900,
        smallArea: 0.0004,
    },
    altitude: {
```

Między zamykającym `},` bloku `view` a linią `altitude: {` dodaj jedną linię `spin`:

```js
    view: {
        initial: { lat: 30, lng: 15, altitude: 2 },
        minDistance: 110,
        maxDistance: 650,
        zoomStep: 0.7,
        transition: 900,
        smallArea: 0.0004,
    },
    spin: { duration: 4000, reach: 0.6 },
    altitude: {
```

- `duration`: długość animacji w milisekundach (4 sekundy).
- `reach`: jak daleko od środka widoku może leżeć podświetlany kraj, w radianach. 0.6 rad to około 34°, czyli mniej więcej widoczny środek globu. Wartości są tutaj, żeby łatwo je dostroić bez szukania w kodzie.

---

## Krok 2: `src/utils/globe.js`

### 2a. Import `geoDistance`

Linia 4 to teraz:

```js
import { geoArea, geoBounds, geoCentroid, geoContains } from "d3-geo";
```

Dopisz na końcu listy `geoDistance`:

```js
import { geoArea, geoBounds, geoCentroid, geoContains, geoDistance } from "d3-geo";
```

`geoDistance([lng, lat], [lng, lat])` zwraca odległość między dwoma punktami na kuli w radianach. Posłuży do znajdowania krajów blisko środka widoku.

### 2b. Kolor podświetlonego kraju w `app.getCapColors`

W funkcji `app.getCapColors`, wewnątrz `.map((base) => { … })`, są teraz te linie:

```js
            const own = custom.length > 0;

            if (country === app.selected) return own ? app.mixColors(base, "#ffffff", 0.18) : app.mixColors(base, colors.accent, 0.5);
            if (country === app.hovered) return own ? app.mixColors(base, "#ffffff", 0.1) : app.mixColors(base, colors.accent, 0.22);
```

**Nad** linią z `app.selected` dodaj jedną linię z `app.spinCountry`:

```js
            const own = custom.length > 0;

            if (country === app.spinCountry) return own ? app.mixColors(base, "#ffffff", 0.45) : app.mixColors(base, colors.accent, 0.8);
            if (country === app.selected) return own ? app.mixColors(base, "#ffffff", 0.18) : app.mixColors(base, colors.accent, 0.5);
            if (country === app.hovered) return own ? app.mixColors(base, "#ffffff", 0.1) : app.mixColors(base, colors.accent, 0.22);
```

`app.spinCountry` to kraj, który akurat świeci w trakcie losowania. Jest rozjaśniany mocniej niż zaznaczony (0.45 zamiast 0.18 bieli, 0.8 zamiast 0.5 akcentu), żeby błysk był wyraźny nawet z daleka. Linia stoi pierwsza, bo `if` z `return` kończy funkcję przy pierwszym trafieniu, a błysk ma wygrywać z najechaniem myszą. Działa to też z paskami z przewodnika 16, bo `map` rozjaśnia każdy kolor osobno.

### 2c. Nowe funkcje animacji

Pod koniec pliku są funkcje `app.focusCountry` i `app.zoomBy`. Teraz ten fragment wygląda tak:

```js
    app.focusCountry = function (country) {
        const { lat, lng, altitude } = country.view;
        app.globe.pointOfView({ lat, lng, altitude: app.fitAltitude(altitude) }, app.constants.view.transition);
    };

    app.zoomBy = function (factor) {
```

Między `};` kończącym `app.focusCountry` a linią `app.zoomBy = function (factor) {` wstaw cały poniższy blok. Po wstawieniu ma być: `app.focusCountry`, pusta linia, `let spin = null;` i nowe funkcje, pusta linia, `app.zoomBy`.

```js
    let spin = null;

    // The drawn country is decided before the animation starts; the camera turns towards it and slows down like a
    // roulette wheel, lighting up candidates that pass under it, so the flashes are only for show
    app.spinToCountry = function (country, candidates) {
        app.stopSpin();
        app.clearSelection();

        if (candidates.length < 2 || matchMedia("(prefers-reduced-motion: reduce)").matches) return app.selectCountry(country, true);

        const { duration } = app.constants.spin;
        const start = app.globe.pointOfView();
        const end = { lat: country.view.lat, lng: country.view.lng, altitude: app.fitAltitude(country.view.altitude) };
        // Large pools get an extra full turn so the spin feels like a draw from the whole world
        const turn = candidates.length > 30 ? 360 : 0;
        const deltaLng = ((end.lng - start.lng + 540) % 360) - 180 + turn;
        const began = performance.now();
        let nextFlash = 0;

        const step = (now) => {
            const t = Math.min(1, (now - began) / duration);
            const eased = 1 - (1 - t) ** 3;
            const lat = start.lat + (end.lat - start.lat) * eased;
            const lng = start.lng + deltaLng * eased;
            const altitude = start.altitude + (end.altitude - start.altitude) * eased + Math.sin(Math.PI * t) * 0.6;

            app.globe.pointOfView({ lat, lng, altitude }, 0);
            if (t >= 1) return app.finishSpin();

            // Flashes start every few frames and stretch to half a second; near the end only the drawn country is lit
            if (now - began >= nextFlash) {
                app.flashCountry(t > 0.9 ? country : app.findNearbyCandidate(candidates, lat, lng));
                nextFlash = now - began + 40 + 460 * t ** 2;
            }

            spin.frame = requestAnimationFrame(step);
        };

        // Any click, scroll or key press skips straight to the result
        const skip = () => app.finishSpin();
        spin = { country, skip, frame: requestAnimationFrame(step) };
        for (const type of ["pointerdown", "wheel", "keydown"]) window.addEventListener(type, skip, { capture: true });
    };

    // A random candidate within reach of the camera's center, or the closest one when none is near
    app.findNearbyCandidate = function (candidates, lat, lng) {
        const distance = (candidate) => geoDistance([candidate.view.lng, candidate.view.lat], [lng, lat]);
        const others = candidates.filter((candidate) => candidate !== app.spinCountry);
        const nearby = others.filter((candidate) => distance(candidate) < app.constants.spin.reach);

        if (nearby.length) return nearby[Math.floor(Math.random() * nearby.length)];
        return others.reduce((best, candidate) => (distance(candidate) < distance(best) ? candidate : best));
    };

    app.flashCountry = function (country) {
        const previous = app.spinCountry;
        if (country === previous) return;

        app.spinCountry = country;
        app.refreshCountry(previous);
        app.refreshCountry(country);

        // Tiny countries are invisible from far away, so they get the pulsing marker while lit
        const marker = country?.view.small ? [{ ...country.view, maxRadius: Math.max(0.5, country.view.span * 0.7) }] : [];
        app.globe.ringsData(marker);
    };

    app.stopSpin = function () {
        if (!spin) return;

        cancelAnimationFrame(spin.frame);
        for (const type of ["pointerdown", "wheel", "keydown"]) window.removeEventListener(type, spin.skip, { capture: true });
        spin = null;
        app.flashCountry(null);
    };

    app.finishSpin = function () {
        if (!spin) return;

        const { country } = spin;
        app.stopSpin();
        app.selectCountry(country, true);
    };
```

### Jak to działa, kawałek po kawałku

**`let spin = null`**: stan trwającej animacji: wylosowany kraj, numer klatki (`frame`) i funkcja przerywająca (`skip`). Leży poza funkcjami, żeby `stopSpin` i `finishSpin` miały do niego dostęp. `null` oznacza, że nic się nie kręci.

**`app.spinToCountry(country, candidates)`**:
- Najpierw `stopSpin()`, na wypadek gdyby ktoś odpalił losowanie, zanim skończyło się poprzednie. Potem `clearSelection()`, które zamyka panel i zdejmuje zaznaczenie, żeby nie zasłaniały animacji.
- `start` to obecne położenie kamery, `end` to położenie nad wylosowanym krajem (to samo, do którego leci `focusCountry`).
- **`deltaLng`**: o ile stopni obrócić glob w poziomie. `((różnica + 540) % 360) - 180` sprowadza różnicę do zakresu od -180 do 180, czyli krótszej drogi (z 170° do -170° to 20°, a nie 340°). Dla puli większej niż 30 krajów dochodzi `+ 360`, czyli pełny obrót.
- **`step(now)`** wywołuje się co klatkę dzięki `requestAnimationFrame` (około 60 razy na sekundę):
  - `t` to postęp od 0 do 1.
  - `eased = 1 - (1 - t) ** 3` to tzw. *ease-out cubic*: szybko na początku i coraz wolniej, jak hamujące koło. Na tej krzywej opiera się całe "ruletkowe" wrażenie.
  - Kamera przesuwa się po linii od `start` do `end` według `eased`. Do wysokości dochodzi `Math.sin(Math.PI * t) * 0.6`: łuk, który w połowie animacji oddala kamerę i na końcu znów przybliża, żeby było widać więcej globu.
  - `pointOfView(…, 0)` ustawia kamerę natychmiast (bez własnej animacji globe.gl), bo animację robimy sami, klatka po klatce.
  - **Błyski**: gdy minie czas `nextFlash`, świeci nowy kraj. Następny błysk przychodzi po `40 + 460 · t²` ms: na starcie co 40 ms, pod koniec co 500 ms. Stąd efekt "coraz wolniej". Po `t > 0.9` świeci już wylosowany kraj.
  - Przy `t >= 1` funkcja `finishSpin()` kończy animację. W każdym innym przypadku zamawiamy kolejną klatkę.
- **Przerywanie**: `addEventListener(…, { capture: true })` na `window` łapie kliknięcie, kółko myszy i klawisz w fazie przechwytywania, zanim dotrą do globu czy pola wyszukiwania. Bez tego kliknięcie mogłoby zacząć obracać glob, który animacja i tak zaraz ustawi z powrotem. Kliknięcia w okno losowania nie przerywa, bo animacja startuje dopiero po nim.

**`app.findNearbyCandidate`** wybiera losowy kraj z puli, którego środek leży bliżej niż `reach` od środka widoku, czyli jest dobrze widoczny. Pomija kraj, który właśnie świeci, żeby błyski się zmieniały. Gdy w pobliżu nie ma żadnego kraju z puli (np. kamera jest nad oceanem, a pula to mała grupa), bierze najbliższy. `reduce` przechodzi po liście i zostawia kraj z najmniejszą odległością.

**`app.flashCountry(country)`** przenosi błysk: ustawia `app.spinCountry`, przemalowuje poprzedni kraj (wraca do normalnego koloru) i nowy (rozjaśnia się dzięki kroku 2b). Bardzo małe kraje dostają pulsujący pierścień, ten sam co przy zaznaczeniu, bo inaczej ich błysku nie byłoby widać. `flashCountry(null)` gasi wszystko.

**`app.stopSpin()`** zatrzymuje animację bez wyniku: anuluje następną klatkę, zdejmuje nasłuchiwanie zdarzeń (`removeEventListener` musi dostać tę samą funkcję i te same opcje co `addEventListener`, dlatego `skip` jest zapisane w `spin`) i gasi błysk.

**`app.finishSpin()`** zatrzymuje animację i zaznacza wylosowany kraj z `focus = true`. Gdy animacja doszła do końca, kamera już tam jest i lot trwa chwilę. Gdy ktoś przerwał, kamera dolatuje płynnie z miejsca, w którym była.

---

## Krok 3: `src/utils/settings.js`

W funkcji `app.pickRandomCountry` (blisko końca pliku) jest teraz:

```js
    app.pickRandomCountry = function (pool) {
        const candidates = app.getRandomPools()[pool];
        const fresh = candidates.length > 1 ? candidates.filter((country) => country !== app.selected) : candidates;
        const country = fresh[Math.floor(Math.random() * fresh.length)];

        if (country) app.selectCountry(country, true);
    };
```

Zmień tylko ostatnią linię w środku, `if (country) …`:

```js
    app.pickRandomCountry = function (pool) {
        const candidates = app.getRandomPools()[pool];
        const fresh = candidates.length > 1 ? candidates.filter((country) => country !== app.selected) : candidates;
        const country = fresh[Math.floor(Math.random() * fresh.length)];

        if (country) app.spinToCountry(country, candidates);
    };
```

Losowanie (`fresh`, `Math.random()`) zostaje bez zmian, więc dalej nie wylosuje się kraj, który jest właśnie zaznaczony. Do animacji przekazujemy pełną pulę `candidates`, żeby błyskały wszystkie kraje z zakresu.

---

## Jak sprawdzić

1. `npm run dev`, potem Ustawienia → **Random country** → **Any country**. Glob robi obrót, kraje błyskają coraz wolniej, a na końcu zaznacza się jeden i otwiera się jego panel.
2. To samo dla grupy z kilkoma krajami: błyskają tylko kraje z tej grupy, a obrót jest krótszy (bez pełnego okrążenia).
3. W trakcie animacji kliknij gdziekolwiek albo naciśnij klawisz: od razu pokazuje się wynik.
4. Grupa z jednym krajem: wynik od razu, bez animacji.
5. W konsoli nie ma błędów.

Do dostrojenia w `constants.js`: `duration` (dłużej lub krócej) i `reach` (większa wartość oznacza, że błyski skaczą dalej od środka widoku).
