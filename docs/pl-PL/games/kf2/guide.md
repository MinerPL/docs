---
title: "Killing Floor 2 – Konfiguracja serwera"
description: "Jak uruchomić serwer Killing Floor 2 na Craftserve i dołączyć do niego."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>Hasło administratora (RCON) generuje się automatycznie przy pierwszym starcie.</li>
    <li>Uruchom serwer i poczekaj, aż konsola zgłosi gotowość – pierwszy start pobiera pliki gry i może potrwać kilka minut.</li>
    <li>Wyszukaj serwer w <strong>Server Browser</strong> albo otwórz konsolę i wpisz <code>open &lt;adres serwera&gt;</code>.</li>
  </ul>
</div>

# Killing Floor 2 – Konfiguracja serwera

## Zanim zaczniesz

- **Hasło administratora (RCON)** jest generowane automatycznie przy pierwszym starcie (16 znaków) i zapisywane w zmiennej środowiskowej serwera `RCON_PASSWORD`. Użyj go do dostępu administratora i RCON.
- Wygenerowane hasło jest jednocześnie **hasłem administratora**.

## Uruchamianie serwera

1. Otwórz panel serwera i uruchom serwer.
2. Pierwszy start pobiera pliki gry, więc może potrwać kilka minut (serwer ma na uruchomienie do 10 minut).
3. Serwer jest gotowy, gdy w konsoli pojawi się `Connection to Steam servers successful`.

## Konfiguracja

- Nazwa i zasady serwera znajdują się w `KFGame/Config/PCServer-KFGame.ini`.

Przed edycją plików konfiguracyjnych zatrzymaj serwer, a następnie uruchom go ponownie, aby zastosować zmiany.

## Dołączanie do serwera

Wyszukaj serwer w **Server Browser** albo otwórz konsolę i wpisz `open <adres serwera>`.

## Zapis i zatrzymywanie

Użyj przycisku **Stop** w panelu, aby bezpiecznie wyłączyć serwer i zapisać świat.

Ta gra przyjmuje polecenia konsolowe wyłącznie przez RCON – polecenia wpisane w konsoli panelu są automatycznie przekazywane do serwera.
