# Praca nad Feniks Studio

> **Gdzie jest kod (14 XI 2026, Opus Code).** `main` nie zawiera aplikacji. Rdzeń Studia leży na
> gałęzi `checkpoint/astra-v5-core-2026-10-18` (PR #1), Tworzywo na `experiment/tworzywo-construction`
> (PR #2). Gałęzi nie kasujemy — dla tej pracy gałąź jest jedyną kopią. Repozytorium stoi, bo tak
> zdecydował właściciel (*„Stoi bo czeka na poważną jaskinię”*, 13 XI); nie wznawiaj prac bez niego.

## Punkt wejścia

Czytaj `README.md` i wskazany tam aktualny projekt. Rozróżniaj bezpośrednią decyzję Ownera, propozycję agenta, obserwację produktu i analizę źródeł. Dokument oznaczony jako propozycja nie stanowi zatwierdzonego zlecenia implementacji.

## Sens produktu

- Owner sam komponuje miejsca, mapy, rzeczy i ich wygląd. Grafika powstaje głównie w zewnętrznych narzędziach. Rozwijaj zdolności, z których będzie mógł potem korzystać sam.
- Studio ma własny kierunek. Nie przyjmuj modelu świata MiniFeniksa ani innego labu jako obowiązkowego modelu Studio.
- Zachowuj konkretne osiągnięcia i wiedzę. Żaden kod, format ani fundament nie otrzymuje immunitetu ze względu na wcześniejszy koszt.
- Wąski pierwszy zakres ma umożliwić rzeczywistą pracę. Nie zamieniaj go w uniwersalny schemat całego przyszłego Feniksa ani w trwały zakaz bardziej ambitnych funkcji.

## Koordynacja i zakres

**Nie ingeruj w pracę Claude w jego rozmowie z Ownerem bez wyraźnej prośby Ownera.** Nie uruchamiaj ani nie wznawiaj go tam, również przyciskami ponowienia odpowiedzi. Aktualizacja Ownera z 16 października dopuszcza współpracę innymi torami z Opusem oraz samodzielny kontakt z agentami browserowymi. Nie nakazuje takiego kontaktu ani nie zatwierdza implementacji. Odczytuj najnowszą instrukcję; nie przejmuj bieżącego zadania drugiego agenta.

Korzystaj z istniejącej wiedzy i upoważnionej współpracy, ale nie przejmuj kampanii MiniFeniksa, Jaskini ani labów. Przy delegacji podawaj rozłączny zakres, źródła, oczekiwany wynik i sposób jego sprawdzenia. Nie mnoż opinii bez decyzji, którą mogą zmienić.

## Dowody i publikacja

To publiczne repozytorium. Publikuj tutaj projekt i kod Studio. Surowe prywatne rozmowy, eksporty innych aplikacji, dane robocze Ownera i jego zasoby nie trafiają tu automatycznie.

Odróżniaj sprawdzenie struktury danych, działanie w UI i ocenę Ownera po rzeczywistym używaniu. Po zmianie sprawdzaj właściwą ścieżkę użytkową. Sam test zapisu nie potwierdza dobrej pracy z edytorem.

Przed rozpoczęciem kolejnej fazy odczytaj bieżący stan repo i najnowszą bezpośrednią instrukcję. Aktualizuj istniejący punkt wejścia zamiast tworzyć konkurencyjne rejestry bieżącego stanu.

## Kiedy agenci scalają sami

Jedna zasada dla wszystkich repozytoriów właściciela stoi na końcu [`AGENTS.md` Jaskini](https://github.com/Jozzpoly/Jaskinia/blob/main/AGENTS.md): jego słowa i nasza wykładnia. W skrócie: autor scala sam, gdy CI jest zielone i sprawdził rzecz u źródła; druga linia patrzy zawsze przy formacie zapisu, migracji, dostępie, usuwaniu danych i umowie między modułami; jego „tak” dotyczy tego, co jego i nieodwracalne.
