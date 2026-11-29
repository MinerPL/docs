---
title: "Mordhau – Konfiguracja serwera"
description: "Jak uruchomić serwer Mordhau na Craftserve i dołączyć do niego."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>Hasło administratora (RCON) generuje się automatycznie przy pierwszym starcie.</li>
    <li>Uruchom serwer i poczekaj, aż konsola zgłosi gotowość – pierwszy start pobiera pliki gry i może potrwać kilka minut.</li>
    <li>Wyszukaj serwer w <strong>Server Browser</strong> albo dodaj go do ulubionych, używając <code>&lt;adres serwera&gt;</code>.</li>
  </ul>
</div>

# Mordhau – Konfiguracja serwera

## Zanim zaczniesz

- **Hasło administratora (RCON)** jest generowane automatycznie przy pierwszym starcie (16 znaków) i zapisywane w zmiennej środowiskowej serwera `RCON_PASSWORD`. Użyj go do dostępu administratora i RCON.

## Uruchamianie serwera

1. Otwórz panel serwera i uruchom serwer.
2. Pierwszy start pobiera pliki gry, więc może potrwać kilka minut (serwer ma na uruchomienie do 10 minut).
3. Serwer jest gotowy, gdy w konsoli pojawi się `Connection to Steam servers successful`.

## Konfiguracja

- Nazwa, hasło i zasady serwera znajdują się w `Game.ini` (`Mordhau/Saved/Config/LinuxServer`).

Przed edycją plików konfiguracyjnych zatrzymaj serwer, a następnie uruchom go ponownie, aby zastosować zmiany.

## Dołączanie do serwera

Wyszukaj serwer w **Server Browser** albo dodaj go do ulubionych, używając `<adres serwera>`.

## Zapis i zatrzymywanie

Użyj przycisku **Stop** w panelu, aby bezpiecznie wyłączyć serwer i zapisać świat.

Ta gra przyjmuje polecenia konsolowe wyłącznie przez RCON – polecenia wpisane w konsoli panelu są automatycznie przekazywane do serwera.
