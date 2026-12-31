# Sunset — karta aplikacji

Plik studia: czytaj go zanim zaczniesz pracę nad aplikacją, a po każdej istotnej zmianie dopisz linijkę do **Historii**.

| | |
|---|---|
| Slug / folder | `sunset` · `studio/apps/sunset` (stara ścieżka `~/sunset` to symlink) |
| iOS bundle ID | `com.tobob.sunset` · widget `com.tobob.sunset.widget` · app group `group.com.tobob.sunset` |
| Android package | `com.tobob.sunset` (skonfigurowany, nigdy nie budowany) |
| EAS | konto `tobobu`, projectId `283e4f3d-a8b7-4072-805c-73b83b8a1197` |
| Repo | `git@github.com:tobob/sunset.git` (publiczne, MIT) |
| Expo SDK | 58 |

## Co robi

Godziny wschodu i zachodu słońca dla bieżącej lokalizacji, liczone offline na urządzeniu. Widget iOS na ekran główny (small/medium) i ekran blokady (rectangular/inline). Lokalizacja nie opuszcza telefonu (polityka: `PRIVACY.md`).

## Architektura i pułapki

- `src/hooks/use-sun-location.ts`: najpierw `getLastKnownPositionAsync` → zapis + push do widgetu od razu, potem świeża pozycja (`Accuracy.Low`, timeout 15 s), na końcu geokodowanie nazwy. Na powrocie z tła odświeża, jeśli lokalizacja starsza niż 30 min.
- Widget: `expo-widgets`, layout `src/widgets/SunWidget.tsx`, dane przez UserDefaults app group. Testując na symulatorze czytaj przez `xcrun simctl spawn booted defaults read <ścieżka>` (plik plist jest cache'owany przez cfprefsd).
- `ios/` jest generowany (CNG, w `.gitignore`). Po przeniesieniu folderu albo dziwnych błędach Pods: `npx expo prebuild --clean -p ios`.
- Brak `expo-updates` → każda poprawka wymaga nowego buildu sklepowego.

## Sklepy

- **iOS:** w App Store jako „Sunset Info” 1.0 (READY_FOR_SALE), 1.0.1 (build 3) czeka na review od 2026-12-31: https://apps.apple.com/app/id6829735608 · ASC app 6829735608.
- **Android:** nie wydana (brak konta Google Play / service account w EAS).

## Historia

- 2026-11-02 — build 1 (1.0.0) → App Store Review
- 2026-11-03 — fix: widget od razu po pierwszym starcie pokazywał „Open Sunset to set location”; build 2 (1.0.0) na EAS (`eedf796d`)
- 2026-11-16 — przeniesiona do studio (`studio/apps/sunset`)
- 2026-11-16 — 1.0 opublikowana w App Store (Sunset Info); link w README i jako homepage repo
- 2026-12-28 17:17 — ASO 2026-12-28: nowe słowa kluczowe/podtytuły na następną wersję w repo, czekają na OK Boba; studio metadata nie uruchamiane (studio/docs/ASO-2026-12-28.md)
- 2026-12-30 — fix widgetu blokady: ucięte godziny („07…”). Przyczyna: `Image` z `@expo/ui` bez modyfikatora `font` ma stałe 24 pt, więc ikony zabierały miejsce tekstom; każda ikona w widgecie musi mieć `font` albo `size`. Niewydane (następna wersja 1.0.1)
- 2026-12-31 — 1.0.1 (build 3) wysłana do App Review (Waiting for Review, wydanie automatyczne). Build lokalny `xcodebuild archive` + upload (nie EAS, więc licznik buildNumber na EAS nadal 2; numer jest w `app.json` `ios.buildNumber`). Nagranie dla App Review nie przenosi się na nową wersję: trzeba je dodać ponownie (mp4 < 10 MB). Stan przed następnym wydaniem: nowe pytania o age rating (termin w ASC 2027-01-15), strony support/marketing nadal na GitHubie
