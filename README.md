![VOLT — lokalne zarządzanie energią](assets/baner.png)

# VOLT

**Lokalne zarządzanie energią w domu**

**Strona projektu:** [volt-os.web.app](https://volt-os.web.app/)

[Pomóż przetestować VOLT](https://github.com/oskaritooo/volt-os/discussions/1) · [Otwórz demo](https://volt-os.web.app/demo). Najpierw napisz, co ostatnio chciałeś sprawdzić o energii w domu.

VOLT to rozwijany system, który łączy w jednym miejscu informacje z fotowoltaiki, ogrzewania, sieci energetycznej i urządzeń domowych.

Celem projektu jest pokazanie użytkownikowi prostego obrazu tego, co dzieje się z energią w całym domu: ile energii jest produkowane, ile zużywane, ile kosztuje pobór z sieci i kiedy można wykorzystać energię lepiej.

## Aktualizacja: wspólny interfejs i sterowanie urządzeniami

Publiczna aktualizacja z 28 września 2026 pokazuje wspólny interfejs desktop/mobile
oraz odczyt i sterowanie wybranymi rzeczywistymi urządzeniami: gniazdkami,
oświetleniem i urządzeniami działającymi przez bramkę. Testowane drogi komunikacji
obejmują m.in. Tasmota, Matter i Zigbee.

Rozwijamy proces „Dodaj do VOLT”, potwierdzanie stanu urządzeń i odporność
na opóźnione odczyty. Następne prace obejmują upraszczanie dodawania sprzętu,
rozszerzanie sprawdzonych integracji i łączenie kolejnych elementów domu.

## Co robi VOLT

- zbiera dostępne dane z różnych urządzeń i usług,
- porządkuje je tak, aby można było analizować je razem,
- pokazuje produkcję, zużycie i koszty w jednym miejscu,
- pomaga ocenić, kiedy warto wykorzystać energię z fotowoltaiki,
- pozwala budować automatyczne działania tam, gdzie urządzenie rzeczywiście umożliwia bezpieczne sterowanie,
- działa przede wszystkim lokalnie, a z usług producenta korzysta wtedy, gdy jest to potrzebne do obsługi konkretnego urządzenia.

## Dlaczego powstał VOLT

Domowe systemy energetyczne najczęściej działają osobno. Fotowoltaika ma własną aplikację, ogrzewanie własną, urządzenia domowe kolejną, a dane o energii i kosztach znajdują się jeszcze gdzie indziej.

VOLT ma połączyć te informacje w jeden spójny system, bez budowania całego rozwiązania pod jednego producenta sprzętu.

## Jak rozwijany jest projekt

VOLT jest testowany na rzeczywistych urządzeniach i domowej instalacji energetycznej.

Podstawowa zasada jest prosta: system pokazuje tylko to, co rzeczywiście wie. Brak danych nie jest traktowany jak zero, a funkcje sterowania są udostępniane tylko wtedy, gdy konkretne urządzenie pozwala wykonać je w bezpieczny i przewidywalny sposób.

Aktualny zakres prac obejmuje m.in.:

- urządzenia domowe i pomiar ich zużycia,
- fotowoltaikę i ocenę dostępnej nadwyżki energii,
- ogrzewanie i pompę ciepła,
- bilans poboru i oddawania energii do sieci,
- taryfy i rzeczywisty koszt energii,
- automatyzację decyzji dotyczących wykorzystania energii.

## Wybrane ekrany

Rzeczywiste screeny z 24 października 2026: siedem widoków na komputerze (1440×900) i telefonie (390×844).

Te same widoki są dostępne na [stronie VOLT](https://volt-os.web.app/#demo). Zachowano rzeczywiste odczyty, oznaczenia braków i oszacowania kosztów.

### Desktop

#### HOME
Monitorowany pobór, temperatury i wybrane urządzenia.

![VOLT — HOME desktop](assets/screenshots/2026-10-24/home-desktop.png)

#### Urządzenia
Urządzenia dostępne w sesji, ich odczyty i stany.

![VOLT — Urządzenia desktop](assets/screenshots/2026-10-24/devices-desktop.png)

#### Panele / Fotowoltaika
Produkcja i historia odczytów fotowoltaiki.

![VOLT — Panele / Fotowoltaika desktop](assets/screenshots/2026-10-24/pv-desktop.png)

#### Pompa KOSPEL
Temperatury i historia odczytów z chmury producenta.

![VOLT — Pompa KOSPEL desktop](assets/screenshots/2026-10-24/kospel-desktop.png)

#### Dom ↔ Sieć
Import ENEA za 6 października 2026, z widocznym zakresem danych.

![VOLT — Dom ↔ Sieć desktop](assets/screenshots/2026-10-24/grid-desktop.png)

#### Portfel
Oszacowanie kosztu importu i koszty monitorowanych punktów.

![VOLT — Portfel desktop](assets/screenshots/2026-10-24/wallet-desktop.png)

#### Rynek
Aktywna taryfa oraz składniki ceny energii.

![VOLT — Rynek desktop](assets/screenshots/2026-10-24/market-desktop.png)

### Mobile

#### HOME
Monitorowany pobór, temperatury i wybrane urządzenia.

<img src="assets/screenshots/2026-10-24/home-mobile.png" alt="VOLT — HOME mobile" width="320">

#### Urządzenia
Urządzenia dostępne w sesji, ich odczyty i stany.

<img src="assets/screenshots/2026-10-24/devices-mobile.png" alt="VOLT — Urządzenia mobile" width="320">

#### Panele / Fotowoltaika
Produkcja i historia odczytów fotowoltaiki.

<img src="assets/screenshots/2026-10-24/pv-mobile.png" alt="VOLT — Panele / Fotowoltaika mobile" width="320">

#### Pompa KOSPEL
Temperatury i historia odczytów z chmury producenta.

<img src="assets/screenshots/2026-10-24/kospel-mobile.png" alt="VOLT — Pompa KOSPEL mobile" width="320">

#### Dom ↔ Sieć
Import ENEA za 6 października 2026, z widocznym zakresem danych.

<img src="assets/screenshots/2026-10-24/grid-mobile.png" alt="VOLT — Dom ↔ Sieć mobile" width="320">

#### Portfel
Oszacowanie kosztu importu i koszty monitorowanych punktów.

<img src="assets/screenshots/2026-10-24/wallet-mobile.png" alt="VOLT — Portfel mobile" width="320">

#### Rynek
Aktywna taryfa oraz składniki ceny energii.

<img src="assets/screenshots/2026-10-24/market-mobile.png" alt="VOLT — Rynek mobile" width="320">

[Uwagi o pochodzeniu i wymiarach obrazów](assets/screenshots/2026-10-24/README.md).

## Stan projektu

VOLT jest aktywnie rozwijanym projektem przed pełnym wdrożeniem produkcyjnym. Poszczególne elementy są wdrażane i sprawdzane etapami na rzeczywistym sprzęcie.

Szczegółowy, uproszczony status znajduje się w [PROJECT_STATUS.md](PROJECT_STATUS.md).

Plan najbliższego rozwoju znajduje się w [ROADMAP.md](ROADMAP.md).

## Współpraca

Projekt jest otwarty na współpracę z:

- producentami urządzeń energetycznych i smart home,
- instalatorami fotowoltaiki i pomp ciepła,
- firmami zainteresowanymi pilotażowym wdrożeniem,
- partnerami technologicznymi,
- inwestorami i programami wspierającymi rozwój nowych rozwiązań energetycznych.

Szczególnie interesują nas możliwości testowania urządzeń, dostęp do dokumentacji integracyjnej oraz rzeczywiste instalacje, na których można sprawdzać kolejne elementy systemu.

**Zobacz działającą stronę projektu:** [VOLT](https://volt-os.web.app/)

## Kod źródłowy

To repozytorium ma pełnić rolę publicznej prezentacji projektu. Główny kod źródłowy VOLT pozostaje prywatny.

---

**VOLT — niezależnie rozwijany system zarządzania energią.**

[English version](README_EN.md)