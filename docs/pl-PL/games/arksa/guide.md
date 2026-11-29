---
title: "ARK: Survival Ascended – Konfiguracja serwera"
description: "Jak uruchomić serwer ARK: Survival Ascended na Craftserve i dołączyć do niego."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>Hasło administratora (RCON) generuje się automatycznie przy pierwszym starcie.</li>
    <li>Uruchom serwer i poczekaj, aż konsola zgłosi gotowość – pierwszy start pobiera pliki gry i może potrwać kilka minut.</li>
    <li>Wybierz <strong>Join Game</strong>, przełącz na <strong>Unofficial</strong> i wyszukaj serwer albo połącz się bezpośrednio z <code>&lt;adres serwera&gt;</code>.</li>
  </ul>
</div>

# ARK: Survival Ascended – Konfiguracja serwera

## Zanim zaczniesz

- **Hasło administratora (RCON)** jest generowane automatycznie przy pierwszym starcie (16 znaków) i zapisywane w zmiennej środowiskowej serwera `RCON_PASSWORD`. Użyj go do dostępu administratora i RCON.

## Uruchamianie serwera

1. Otwórz panel serwera i uruchom serwer.
2. Pierwszy start pobiera pliki gry, więc może potrwać kilka minut (serwer ma na uruchomienie do 10 minut).
3. Serwer jest gotowy, gdy w konsoli pojawi się `Connection to Steam servers successful`.

## Konfiguracja

- Ustawienia rozgrywki znajdują się w plikach `GameUserSettings.ini` i `Game.ini` (zakładka **Pliki**).

Przed edycją plików konfiguracyjnych zatrzymaj serwer, a następnie uruchom go ponownie, aby zastosować zmiany.

## Dołączanie do serwera

Wybierz **Join Game**, przełącz na **Unofficial** i wyszukaj serwer albo połącz się bezpośrednio z `<adres serwera>`.

## Zapis i zatrzymywanie

Wpisz `saveworld` w konsoli panelu, aby ręcznie zapisać świat. Użyj przycisku **Stop**, aby bezpiecznie wyłączyć serwer.

Ta gra przyjmuje polecenia konsolowe wyłącznie przez RCON – polecenia wpisane w konsoli panelu są automatycznie przekazywane do serwera.
