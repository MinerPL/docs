---
title: "V Rising – Konfiguracja serwera"
description: "Jak uruchomić serwer V Rising na Craftserve i dołączyć do niego."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>Hasło administratora (RCON) generuje się automatycznie przy pierwszym starcie.</li>
    <li>Uruchom serwer i poczekaj, aż konsola zgłosi gotowość – pierwszy start pobiera pliki gry i może potrwać kilka minut.</li>
    <li>Wybierz <strong>Play</strong> → <strong>Online Play</strong>, wyszukaj serwer po nazwie albo użyj <strong>Direct Connect</strong> z <code>&lt;adres serwera&gt;</code>.</li>
  </ul>
</div>

# V Rising – Konfiguracja serwera

## Zanim zaczniesz

- **Hasło administratora (RCON)** jest generowane automatycznie przy pierwszym starcie (16 znaków) i zapisywane w zmiennej środowiskowej serwera `RCON_PASSWORD`. Użyj go do dostępu administratora i RCON.

## Uruchamianie serwera

1. Otwórz panel serwera i uruchom serwer.
2. Pierwszy start pobiera pliki gry, więc może potrwać kilka minut (serwer ma na uruchomienie do 10 minut).
   Ta gra działa przez warstwę zgodności z Windows (Wine/Proton), więc start może być wolniejszy niż w przypadku natywnych serwerów Linux.
3. Serwer jest gotowy, gdy w konsoli pojawi się `Connection to Steam servers successful`.

## Konfiguracja

- Nazwa serwera i hasło do wejścia (`Password`) znajdują się w `ServerHostSettings.json`, a zasady rozgrywki w `ServerGameSettings.json` (`save-data/Settings`).

Przed edycją plików konfiguracyjnych zatrzymaj serwer, a następnie uruchom go ponownie, aby zastosować zmiany.

## Dołączanie do serwera

Wybierz **Play** → **Online Play**, wyszukaj serwer po nazwie albo użyj **Direct Connect** z `<adres serwera>`.

## Zapis i zatrzymywanie

Wpisz `save` w konsoli panelu, aby ręcznie zapisać świat. Użyj przycisku **Stop**, aby bezpiecznie wyłączyć serwer.

Ta gra przyjmuje polecenia konsolowe wyłącznie przez RCON – polecenia wpisane w konsoli panelu są automatycznie przekazywane do serwera.
