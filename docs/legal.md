# Dokumenty prawne i zgodność: michalkukla-astro

Opiekun: lead (Sternik), bo repo nie ma opiekuna · Ostatnia aktualizacja: 2026-12-16 · Zgłoszenia do CLO: `assistants/legal/komunikacja.md` w repo zespołu

Plik ma tylko kategorie danych, nazwy usług i ścieżki, bez danych osobowych i sekretów. Stan faktów: odczyt gałęzi `main` (commit 901a4d7 z 2026-10-13), DNS i nagłówków HTTP w dniu aktualizacji. Repo jest publiczne.

## 1. System i rola wobec danych
- Co robi system, jednym zdaniem: blog michalkukla.pl zbudowany w Astro i publikowany na Firebase Hosting (`firebase.json`, `.firebaserc`), z formularzem newslettera, okienkiem zgłoszenia zainteresowania artykułem i analityką Umami.
- Administrator danych (spółka, klient albo osoba): nie ustalony; wybór między osobą a spółką czeka na właściciela (`rodo-kukla-tech/serwisy/serwisy-i-polityki.md`, wiersz Blog).
- Nasza rola: administrator (strona własna); procesorem dla klienta nie jesteśmy.
- Wpis w rejestrze czynności (ID z rodo-kukla-tech albo rodo-jama-tour): brak osobnej pozycji; najbliższe to RCP poz. 8 (marketing własny i newsletter) i poz. 4 (analityka) w `rodo-kukla-tech/rejestry/rejestr-czynnosci.md`.

## 2. Dane osobowe
| Kategoria danych | Czyje (kategoria osób) | Skąd | Gdzie leżą (usługa, region) | Retencja | Podstawa (art. 6) |
|---|---|---|---|---|---|
| Adres e-mail subskrybenta | czytelnicy zapisujący się na newsletter | formularz `src/components/Subscribe.astro`, wysyłka do Kit (ConvertKit) z `src/data/site-config.ts` | Kit (ConvertKit), USA | brak ustalonej | brak oceny: formularz nie ma klauzuli art. 13 (punkt 7) |
| Adres e-mail i slug artykułu ze zgłoszenia zainteresowania | czytelnicy | okienko w `public/umami-interest-modal.js` (zdarzenie `Interest Submitted` w Umami, kopia w localStorage przeglądarki) | Umami pod data.michalkukla.pl, serwer Hetzner, Niemcy (whois adresu IP) | brak ustalonej | zgoda w tekście okienka; brak oceny CLO (punkt 7) |
| Dane wizyt: adres strony, referer, przeglądarka, adres IP w żądaniu | odwiedzający | skrypt Umami w `src/layouts/BaseLayout.astro` | Umami pod data.michalkukla.pl, Niemcy | brak ustalonej | brak oceny: do CLO |
| Adres IP w logach hostingu | odwiedzający | żądania HTTP | Firebase Hosting (Google) | wg Google | brak oceny: do CLO |
| Adres IP w żądaniach do Google Fonts i YouTube | odwiedzający | `src/components/BaseHead.astro` (fonty), osadzone filmy w `src/content/` (`youtube.com/embed`) | Google, USA możliwe | wg Google | brak: ładują się bez zgody (punkt 7) |

## 3. Podprocesorzy i usługi zewnętrzne
| Usługa | Do czego | Dane | Umowa powierzenia lub DPA (link) | Transfer poza EOG i podstawa |
|---|---|---|---|---|
| Kit (ConvertKit) | lista newslettera | adres e-mail | brak; rejestr ma wiersz „Dostawca mailingu `[NAZWA]`” bez nazwy (`rodo-kukla-tech/rejestry/rejestr-umow-powierzenia.md`) | USA; podstawa nieustalona |
| Google: Firebase Hosting | hosting strony | adres IP, żądania | brak w rejestrze dla Firebase; rejestr ma tylko Google Workspace | możliwy transfer do USA; podstawa nieustalona |
| Google Fonts, YouTube | fonty, osadzone filmy | adres IP, cookies YouTube | brak | USA; podstawa nieustalona |
| Hetzner (serwer z Umami) | analityka | dane wizyt, e-mail ze zgłoszenia zainteresowania | brak w rejestrze | UE (Niemcy) |
| GitHub (repo publiczne) | kod i treść bloga | brak danych odwiedzających | rejestr, wiersz GitHub | nie dotyczy |

## 4. Dokumenty prawne
| Dokument | Ścieżka w repo | URL publikacji | Wersja i data | Kto zatwierdził |
|---|---|---|---|---|
| Regulamin | `src/content/pages/terms.md`: niewypełniony szablon motywu po angielsku | https://michalkukla.pl/terms | „January 11, 2024” w szablonie | nikt |
| Polityka prywatności | brak | brak: `/polityka-prywatnosci` i `/privacy` zwracają 404 (sprawdzone 2026-12-16) | brak | brak |
| Cookies i zgody (baner, formularze) | brak banera; zgoda na e-mail tylko w tekście okienka `public/umami-interest-modal.js` | nie dotyczy | brak | brak |
| Umowy powierzenia (wzór dla klientów) | nie dotyczy: strona własna, bez klientów | nie dotyczy | nie dotyczy | nie dotyczy |
| Klauzule informacyjne (art. 13, 14) | brak przy formularzu newslettera i w okienku zainteresowania | brak | brak | brak |
| Inne (oceny LIA, DPIA, TIA) | brak | brak | brak | brak |

## 5. Procedury i procesy
| Proces | Procedura (link) | Kto wykonuje | Jak często |
|---|---|---|---|
| Zmiana tekstu prawnego (makieta, CLO, wdrożenie) | `rodo-kukla-tech/procedury/przeglad-serwisow-www.md` (przegląd); wdrożenie przez PR w tym repo | CPO Studio, CLO | przy zmianie, przegląd co kwartał |
| Żądania osób (dostęp, usunięcie, sprzeciw) | `rodo-kukla-tech/docs/polityka-ochrony-danych.md`; usunięcie z Kit i Umami ręcznie w panelach | właściciel | na żądanie |
| Naruszenie danych (zgłoszenie do CLO, 72 h) | `rodo-kukla-tech/docs/polityka-ochrony-danych.md` (rozdział 5), `rodo-kukla-tech/rejestry/rejestr-naruszen.md` | właściciel, CLO | na zdarzenie |
| Kopie zapasowe i ich usuwanie | brak opisu dla Umami i Kit; kod i treść są w git | brak | brak |
| Usuwanie kont i danych po terminie | brak: retencja Umami i Kit nie jest ustawiona w dokumentach | brak | brak |
| Dostęp do produkcji (kto, jak nadawany i odbierany) | Firebase (projekt w `.firebaserc`), panel Kit, panel Umami; lista osób z dostępem nie jest spisana | właściciel | brak |

## 6. Gdzie w kodzie
| Co | Ścieżka |
|---|---|
| Formularze zbierające dane osobowe | `src/components/Subscribe.astro` (adres formularza w `src/data/site-config.ts`), `public/umami-interest-modal.js` |
| Zapis i wycofanie zgód | brak; wyłączenie Umami dla siebie: `src/pages/hidden.astro` (localStorage) |
| Logi z danymi osobowymi i ich maskowanie | brak logów w repo; zdarzenia trafiają do Umami (`src/layouts/BaseLayout.astro`) |
| Retencja i usuwanie (crony, skrypty) | brak |
| Integracje z podprocesorami | `src/layouts/BaseLayout.astro` (Umami), `src/components/BaseHead.astro` (Google Fonts), `src/data/site-config.ts` (Kit), `src/content/**` (YouTube) |

## 7. Otwarte sprawy i znane rozbieżności
| Sprawa | Karta | Termin |
|---|---|---|
| Krótka polityka prywatności (administrator, Umami, Kit, logi, kontakt) | T-1363 (CPO Studio) | 2026-12-18 |
| Wybór administratora bloga: osoba albo spółka | brak karty; `rodo-kukla-tech/serwisy/serwisy-i-polityki.md` | brak |
| Fonty lokalnie, YouTube po kliknięciu, okienko zainteresowania bez wysyłki e-maila do Umami: gałąź `wdrozenie/2026-10-prywatnosc-b1` istnieje tylko w lokalnym klonie, nie ma jej w GitHub | brak karty | brak |
| Szablon `src/content/pages/terms.md` jest opublikowany bez treści | brak karty | brak |
| Kit, Firebase Hosting i Hetzner nie mają wiersza w rejestrze umów powierzenia | brak karty | brak |

## 8. Historia zmian
- 2026-12-16: pierwsza wersja pliku według szablonu CLO (T-1479)
