# Polityka prywatności — HearNow

**Aplikacja:** HearNow (`io.hearnow.radio`)
**Wydawca:** Krzysztof Leszczyński
**Kontakt:** multivision75@gmail.com
**Data wejścia w życie:** 23 lipca 2026
**Ostatnia aktualizacja:** 23 lipca 2026

## 1. Podsumowanie

HearNow to odtwarzacz radia internetowego. Aplikacja **nie zbiera, nie przechowuje ani nie
przesyła danych osobowych** na serwery wydawcy. Nie ma kont użytkownika, logowania, reklam
ani narzędzi analitycznych czy śledzących. Wydawca nie prowadzi żadnego serwera, na który
aplikacja mogłaby wysyłać dane.

## 2. Dane przechowywane na urządzeniu

Wszystkie dane aplikacji pozostają wyłącznie w pamięci urządzenia i nigdy nie opuszczają go
za sprawą HearNow:

- **Lista stacji radiowych** (nazwa, adres strumienia, logo) — plik `radios.json` w prywatnym
  katalogu aplikacji.
- **Ustawienia aplikacji** — np. widok startowy, włączenie pobierania metadanych, mini
  odtwarzacz — zapisywane w standardowym magazynie preferencji systemu.
- **Log diagnostyczny** (`hearnow.log`) — techniczne zdarzenia odtwarzania i ewentualne błędy
  aplikacji. Nie zawiera danych osobowych. Plik jest rotowany po ok. 1 MB, zapisuje się
  wyłącznie lokalnie i **nie jest nigdzie wysyłany**. Możesz go w każdej chwili usunąć,
  usuwając dane aplikacji.

Odinstalowanie aplikacji usuwa wszystkie powyższe dane.

## 3. Połączenia sieciowe z usługami zewnętrznymi

Do działania aplikacja łączy się z następującymi usługami. Każde połączenie internetowe
oznacza, że odbiorca widzi Twój adres IP oraz standardowe nagłówki HTTP — jest to nieodłączna
cecha komunikacji sieciowej, a nie dane zbierane przez HearNow.

| Usługa | Cel | Co jest wysyłane |
|---|---|---|
| Serwery stacji radiowych (adresy dodane przez Ciebie lub wybrane z katalogu) | Odtwarzanie strumienia audio i odbiór metadanych ICY | Żądanie strumienia, adres IP |
| Radio Browser (`api.radio-browser.info`) | Wyszukiwanie stacji w publicznym katalogu oraz zgłaszanie odsłuchów do publicznego licznika popularności stacji | Wpisana fraza wyszukiwania, identyfikator odtwarzanej stacji z katalogu, adres IP |
| iTunes Search API (`itunes.apple.com`) | Pobranie okładki albumu dla aktualnie granego utworu | Tytuł utworu/wykonawca z metadanych ICY, adres IP |

Zapytanie o okładkę wysyłane jest wyłącznie wtedy, gdy w ustawieniach włączone jest pobieranie
metadanych — możesz tę funkcję wyłączyć w każdej chwili.

Usługi te mają własne polityki prywatności, na które wydawca HearNow nie ma wpływu:

- Radio Browser: https://api.radio-browser.info
- Apple (iTunes Search API): https://www.apple.com/legal/privacy/

## 4. Uprawnienia

Aplikacja na Androidzie korzysta z uprawnień:

- `INTERNET`, `ACCESS_NETWORK_STATE` — pobieranie strumienia audio i wykrywanie utraty sieci.
- `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`, `WAKE_LOCK` — odtwarzanie w tle
  oraz obsługa ekranu blokady i Android Auto.

Aplikacja **nie prosi** o dostęp do lokalizacji, kontaktów, mikrofonu, aparatu, plików
użytkownika ani identyfikatorów reklamowych.

## 5. Dzieci

HearNow nie jest kierowana do dzieci poniżej 13. roku życia i nie zbiera świadomie żadnych
danych od dzieci. Treść odtwarzanych stacji pochodzi od zewnętrznych nadawców i nie jest
kontrolowana przez wydawcę.

## 6. Twoje prawa

Ponieważ wydawca nie przetwarza żadnych Twoich danych osobowych, nie posiada danych, które
mógłby udostępnić, poprawić lub usunąć. Pełną kontrolę nad danymi lokalnymi masz Ty — możesz
je skasować, czyszcząc dane aplikacji lub ją odinstalowując.

## 7. Zmiany polityki

W razie zmiany zasad zaktualizowana wersja zostanie opublikowana pod tym samym adresem wraz z
nową datą aktualizacji.

## 8. Kontakt

Pytania dotyczące prywatności: **multivision75@gmail.com**

---

# Privacy Policy — HearNow (English)

**App:** HearNow (`io.hearnow.radio`)
**Publisher:** Krzysztof Leszczyński
**Contact:** multivision75@gmail.com
**Effective date:** 23 July 2026

## 1. Summary

HearNow is an internet radio player. The app **does not collect, store or transmit any
personal data** to the publisher. There are no user accounts, no sign-in, no ads, and no
analytics or tracking SDKs. The publisher operates no server that the app sends data to.

## 2. Data stored on your device

All app data stays on your device and is never uploaded by HearNow:

- **Station list** (name, stream URL, logo) — `radios.json` in the app's private storage.
- **App settings** (startup view, metadata fetching, mini player) — stored in the system
  preference store.
- **Diagnostic log** (`hearnow.log`) — playback events and errors, no personal data, rotated
  at ~1 MB, kept locally and **never uploaded**.

Uninstalling the app deletes all of the above.

## 3. Third-party network connections

The app connects to the following services. Any internet connection means the recipient can
see your IP address and standard HTTP headers — this is inherent to networking, not data
collected by HearNow.

| Service | Purpose | What is sent |
|---|---|---|
| Radio station servers (URLs you add or pick from the directory) | Audio streaming and ICY metadata | Stream request, IP address |
| Radio Browser (`api.radio-browser.info`) | Searching the public station directory and reporting plays to its public station popularity counter | Your search term, the directory id of the station you play, IP address |
| iTunes Search API (`itunes.apple.com`) | Fetching album artwork for the current track | Track/artist text from ICY metadata, IP address |

Artwork lookups only happen when metadata fetching is enabled in settings; you can turn it
off at any time.

## 4. Permissions

Android: `INTERNET`, `ACCESS_NETWORK_STATE` (streaming and network-loss detection);
`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`, `WAKE_LOCK` (background playback,
lock screen, Android Auto). The app does **not** request location, contacts, microphone,
camera, user files, or advertising identifiers.

## 5. Children

HearNow is not directed to children under 13 and knowingly collects no data from children.
Station content comes from third-party broadcasters and is not controlled by the publisher.

## 6. Your rights

The publisher holds no personal data about you, so there is nothing to access, correct or
delete on our side. You control all local data by clearing app data or uninstalling the app.

## 7. Changes

Updated versions will be published at this same URL with a new date.

## 8. Contact

**multivision75@gmail.com**
