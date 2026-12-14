# Spoty: DX Cluster i POTA

## DX Cluster
Menu **Spoty → DX Cluster**. Gotowe węzły (m.in. `dxcluster.pl:7300`), logowanie Twoim znakiem z Profilu stacji,
automatyczne łączenie po starcie, ukrywanie stacji zrobionych na tym paśmie.

**Dodatkowe węzły (do 3)** – przycisk *Dodatkowe węzły* obok *Połącz* (także Ustawienia → DX Cluster): np. RBN CW,
RBN FT8 i drugi DXSpider jednocześnie. Każdy ma swój adres, port, znak, hasło, przycisk *Połącz* i opcję
*Łącz automatycznie* (łączenie po starcie).
Spoty ze wszystkich węzłów trafiają do jednej listy – ten sam znak na tej samej częstotliwości (±1 kHz) w ciągu
10 minut to jeden spot. Konsola, komendy i wysyłane spoty dotyczą głównego węzła.

**Filtry – kafelki z wielowyborem:**
- **Pasma**: *Wszystkie*, *Moje* (pasmo radia) albo dowolne pasma naraz – np. tylko 20, 17, 15, 12 i 10 m pod antenę.
- **Emisje**: *CW*, *Fonia*, *Cyfrowe* – np. tylko CW + fonia; menu *cyfrowe* zawęża do FT8, FT4, RTTY…
- **Kontynenty**: skąd jest spotujący (np. tylko spoty z Europy – co słychać u nas) i skąd jest stacja DX.
- Wybór jest zapamiętywany; licznik „x z y spotów” pokazuje, ile spotów odfiltrowano.

- **Kliknięcie spotu** stroi radio i wpisuje znak do formularza (przełącznik *Kliknięcie stroi radio*; wyłączony –
  kliknięcie tylko wpisuje znak). **Dwuklik** albo **strzałki ↑↓** na liście zawsze stroją radio
  (w emisjach cyfrowych – na częstotliwość wybierania FT8/FT4).
- **Ustawiaj tryb przy strojeniu** – tryb wynika z planu pasm: CW i DATA w swoich odcinkach, fonia LSB poniżej
  10 MHz i USB powyżej, **FM** w odcinkach przemiennikowych i simplex na 10 m, 6 m, 4 m, 2 m, 70 cm i 23 cm.
- Spoty spoza zakresu radia nie przestrajają go, ale znak trafia do formularza.
- Konsola węzła pozwala wysyłać polecenia (np. `sh/dx 20`). Spot własnej łączności przygotujesz z menu prawego
  przycisku w dzienniku → *Wyślij SPOT…*.

## POTA
Menu **Spoty → POTA**. Aktywne aktywacje z publicznego API pota.app, odświeżane automatycznie. Kliknięcie stroi radio,
wpisuje znak i numer parku – zapisana łączność ma pola `SIG=POTA`, `SIG_INFO`, `POTA_REF`.
Pasma wybiera się kafelkami jak w DX Cluster – kilka naraz (np. 20–6 m); przy paśmie liczba spotów. Strzałki ↑↓
na liście od razu stroją radio.

## Bandmapa
Menu **Spoty → Bandmapa**. Pionowa skala pasma, na którym jest radio, z kolorowym planem pasma (uproszczony
IARU Region 1: CW, emisje cyfrowe, fonia, FM, beacony, satelity), czerwoną linią częstotliwości radia i spotami
z DX Cluster (kolor według emisji) i POTA (zielone). Spoty starsze niż 15 minut są przygaszone.

- **Kliknięcie spotu** – strojenie i znak do formularza (jak w panelu klastra albo POTA).
- **Kliknięcie skali** – strojenie radia na tę częstotliwość.
- **Kółko myszy** przesuwa widok (wyłącza *Za radiem*); zakres od 25 kHz do całego pasma; na UKF domyślnie 500 kHz.
- Pasmo można wybrać inne niż w radiu; *Spoty z* – jak stare spoty pokazywać (10 min – 2 h).
- **Część** – *Całe pasmo*, *CW*, *Cyfrowe* albo *Fonia*: wybrany odcinek planu pasma na całą wysokość, np. sam
  odcinek CW, w którym spoty nie są ściśnięte.

Plan pasma jest orientacyjny – obowiązuje aktualny plan IARU / PZK.

## Alerty
Menu **Spoty → Alerty** (dzwonek w nagłówku panelu). Rodzaje: obserwowany znak, nowy kraj DXCC, kraj
niepotwierdzony (także na paśmie), nowy park POTA, ktoś mnie woła (FT8), nowe potwierdzenia QSL. Źródła: DX Cluster,
FT8/FT4, POTA, QSL. Alert może dać dźwięk
i powiadomienie macOS; kliknięcie alertu działa jak kliknięcie spotu.

**Przelot satelity** – alert przed początkiem przelotu ulubionego satelity (gwiazdka w panelu Satelity): w ustawieniach
alertów ile minut wcześniej (2–30, domyślnie 5) i od jakiej najwyższej elewacji (10°–60°, domyślnie 20° – im wyżej,
tym bliżej nad głową). Alert podaje godzinę, elewację, kierunek, czas trwania i częstotliwość; kliknięcie otwiera
panel Satelity z tym satelitą. Jeden alert na przelot.
