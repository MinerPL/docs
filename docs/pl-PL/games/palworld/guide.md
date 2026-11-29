---
title: "Palworld – Konfiguracja serwera"
description: "Jak uruchomić serwer Palworld na Craftserve i dołączyć do niego."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>Hasło administratora (RCON) generuje się automatycznie przy pierwszym starcie.</li>
    <li>Uruchom serwer i poczekaj, aż konsola zgłosi gotowość – pierwszy start pobiera pliki gry i może potrwać kilka minut.</li>
    <li>Wybierz <strong>Join Multiplayer Game</strong> i wpisz <code>&lt;adres serwera&gt;</code>.</li>
  </ul>
</div>

# Palworld – Konfiguracja serwera

## Zanim zaczniesz

- **Hasło administratora (RCON)** jest generowane automatycznie przy pierwszym starcie (16 znaków) i zapisywane w zmiennej środowiskowej serwera `RCON_PASSWORD`. Użyj go do dostępu administratora i RCON.
- Wygenerowane hasło jest **hasłem administratora** (`AdminPassword`). W grze wpisz na czacie `/AdminPassword <hasło>`, aby zostać adminem.

## Uruchamianie serwera

1. Otwórz panel serwera i uruchom serwer.
2. Pierwszy start pobiera pliki gry, więc może potrwać kilka minut (serwer ma na uruchomienie do 10 minut).
3. Serwer jest gotowy, gdy w konsoli pojawi się `Connection to Steam servers successful`.

## Konfiguracja

- Ustawienia serwera (nazwa, hasło do wejścia `ServerPassword`, mnożniki, limit graczy) znajdują się w `PalWorldSettings.ini` (`Pal/Saved/Config/LinuxServer`).

Przed edycją plików konfiguracyjnych zatrzymaj serwer, a następnie uruchom go ponownie, aby zastosować zmiany.

## Dołączanie do serwera

Wybierz **Join Multiplayer Game** i wpisz `<adres serwera>`.

## Zapis i zatrzymywanie

Wpisz `Save` w konsoli panelu, aby ręcznie zapisać świat. Użyj przycisku **Stop**, aby bezpiecznie wyłączyć serwer.

Ta gra przyjmuje polecenia konsolowe wyłącznie przez RCON – polecenia wpisane w konsoli panelu są automatycznie przekazywane do serwera.
