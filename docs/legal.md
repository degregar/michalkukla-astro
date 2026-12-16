# Dokumenty prawne i zgodność: michalkukla-astro

Opiekun: lead (Sternik), bo repo nie ma opiekuna · Ostatnia aktualizacja: 2026-12-16 · Zgłoszenia do CLO: `assistants/legal/komunikacja.md` w repo zespołu

Plik ma tylko kategorie danych, nazwy usług i ścieżki, bez danych osobowych i sekretów. Stan faktów: odczyt gałęzi `main` (commit 901a4d7 z 2026-10-13), DNS i nagłówków HTTP w dniu aktualizacji. Repo jest publiczne.

## 1. System i rola wobec danych
- Co robi system, jednym zdaniem: blog michalkukla.pl zbudowany w Astro i publikowany na Firebase Hosting (`firebase.json`, `.firebaserc`), z formularzem newslettera, okienkiem zgłoszenia zainteresowania artykułem i analityką Umami.
- Administrator danych (spółka, klient albo osoba): zob. punkt 7.
- Nasza rola: administrator (strona własna); procesorem dla klienta nie jesteśmy.
- Wpis w rejestrze czynności (ID z rodo-kukla-tech albo rodo-jama-tour): najbliższe to RCP poz. 8 (marketing własny i newsletter) i poz. 4 (analityka) w `rodo-kukla-tech/rejestry/rejestr-czynnosci.md`; uwagi: zob. punkt 7.

## 2. Dane osobowe
| Kategoria danych | Czyje (kategoria osób) | Skąd | Gdzie leżą (usługa, region) | Retencja | Podstawa (art. 6) |
|---|---|---|---|---|---|
| Adres e-mail subskrybenta | czytelnicy zapisujący się na newsletter | formularz `src/components/Subscribe.astro`, wysyłka do Kit (ConvertKit) z `src/data/site-config.ts` | Kit (ConvertKit), USA | zob. punkt 7 | zob. punkt 7 |
| Adres e-mail i slug artykułu ze zgłoszenia zainteresowania | czytelnicy | okienko w `public/umami-interest-modal.js` (zdarzenie `Interest Submitted` w Umami, kopia w localStorage przeglądarki) | Umami pod data.michalkukla.pl, serwer Hetzner, Niemcy (whois adresu IP) | zob. punkt 7 | zgoda w tekście okienka; zob. punkt 7 |
| Dane wizyt: adres strony, referer, przeglądarka, adres IP w żądaniu | odwiedzający | skrypt Umami w `src/layouts/BaseLayout.astro` | Umami pod data.michalkukla.pl, Niemcy | zob. punkt 7 | zob. punkt 7 |
| Adres IP w logach hostingu | odwiedzający | żądania HTTP | Firebase Hosting (Google) | wg Google | zob. punkt 7 |
| Adres IP w żądaniach do Google Fonts i YouTube | odwiedzający | `src/components/BaseHead.astro` (fonty), osadzone filmy w `src/content/` (`youtube.com/embed`) | Google, USA możliwe | wg Google | zob. punkt 7 |

## 3. Podprocesorzy i usługi zewnętrzne
| Usługa | Do czego | Dane | Umowa powierzenia lub DPA (link) | Transfer poza EOG i podstawa |
|---|---|---|---|---|
| Kit (ConvertKit) | lista newslettera | adres e-mail | zob. punkt 7 | USA; podstawa: zob. punkt 7 |
| Google: Firebase Hosting | hosting strony | adres IP, żądania | zob. punkt 7 | możliwy transfer do USA; podstawa: zob. punkt 7 |
| Google Fonts, YouTube | fonty, osadzone filmy | adres IP, cookies YouTube | zob. punkt 7 | USA; podstawa: zob. punkt 7 |
| Hetzner (serwer z Umami) | analityka | dane wizyt, e-mail ze zgłoszenia zainteresowania | zob. punkt 7 | UE (Niemcy) |
| GitHub (repo publiczne) | kod i treść bloga | brak danych odwiedzających | rejestr, wiersz GitHub | nie dotyczy |

## 4. Dokumenty prawne
| Dokument | Ścieżka w repo | URL publikacji | Wersja i data | Kto zatwierdził |
|---|---|---|---|---|
| Regulamin | `src/content/pages/terms.md`; stan treści: zob. punkt 7 | https://michalkukla.pl/terms | „January 11, 2024” w pliku | zob. punkt 7 |
| Polityka prywatności | zob. punkt 7 | zob. punkt 7 | zob. punkt 7 | zob. punkt 7 |
| Cookies i zgody (baner, formularze) | zob. punkt 7 | zob. punkt 7 | zob. punkt 7 | zob. punkt 7 |
| Umowy powierzenia (wzór dla klientów) | nie dotyczy: strona własna, bez klientów | nie dotyczy | nie dotyczy | nie dotyczy |
| Klauzule informacyjne (art. 13, 14) | zob. punkt 7 | zob. punkt 7 | zob. punkt 7 | zob. punkt 7 |
| Inne (oceny LIA, DPIA, TIA) | zob. punkt 7 | zob. punkt 7 | zob. punkt 7 | zob. punkt 7 |

## 5. Procedury i procesy
| Proces | Procedura (link) | Kto wykonuje | Jak często |
|---|---|---|---|
| Zmiana tekstu prawnego (makieta, CLO, wdrożenie) | `rodo-kukla-tech/procedury/przeglad-serwisow-www.md` (przegląd); wdrożenie przez PR w tym repo | CPO Studio, CLO | przy zmianie, przegląd co kwartał |
| Żądania osób (dostęp, usunięcie, sprzeciw) | `rodo-kukla-tech/docs/polityka-ochrony-danych.md`; usunięcie z Kit i Umami ręcznie w panelach | właściciel | na żądanie |
| Naruszenie danych (zgłoszenie do CLO, 72 h) | `rodo-kukla-tech/docs/polityka-ochrony-danych.md` (rozdział 5), `rodo-kukla-tech/rejestry/rejestr-naruszen.md` | właściciel, CLO | na zdarzenie |
| Kopie zapasowe i ich usuwanie | kod i treść są w git; Umami i Kit: zob. punkt 7 | zob. punkt 7 | zob. punkt 7 |
| Usuwanie kont i danych po terminie | zob. punkt 7 | zob. punkt 7 | zob. punkt 7 |
| Dostęp do produkcji (kto, jak nadawany i odbierany) | Firebase (projekt w `.firebaserc`), panel Kit, panel Umami; lista osób: zob. punkt 7 | właściciel | zob. punkt 7 |

## 6. Gdzie w kodzie
| Co | Ścieżka |
|---|---|
| Formularze zbierające dane osobowe | `src/components/Subscribe.astro` (adres formularza w `src/data/site-config.ts`), `public/umami-interest-modal.js` |
| Zapis i wycofanie zgód | wyłączenie Umami dla siebie: `src/pages/hidden.astro` (localStorage); zgody: zob. punkt 7 |
| Logi z danymi osobowymi i ich maskowanie | brak logów w repo; zdarzenia trafiają do Umami (`src/layouts/BaseLayout.astro`) |
| Retencja i usuwanie (crony, skrypty) | zob. punkt 7 |
| Integracje z podprocesorami | `src/layouts/BaseLayout.astro` (Umami), `src/components/BaseHead.astro` (Google Fonts), `src/data/site-config.ts` (Kit), `src/content/**` (YouTube) |

## 7. Otwarte sprawy i znane rozbieżności
Braki i otwarte sprawy: w prywatnym rejestrze (repo rodo-kukla-tech, `serwisy/serwisy-i-polityki.md`).

## 8. Historia zmian
- 2026-12-16: pierwsza wersja pliku według szablonu CLO (T-1479)
- 2026-12-16: braki i otwarte sprawy przeniesione do prywatnego rejestru; punkty 1–6 odsyłają do punktu 7
