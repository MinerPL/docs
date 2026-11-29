---
title: "Rust – Konfiguracja serwera"
description: "Jak uruchomić serwer Rust na Craftserve i dołączyć do niego."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>Hasło administratora (RCON) generuje się automatycznie przy pierwszym starcie.</li>
    <li>Uruchom serwer i poczekaj, aż konsola zgłosi gotowość – pierwszy start pobiera pliki gry i może potrwać kilka minut.</li>
    <li>Naciśnij <code>F1</code> w menu głównym i wpisz <code>client.connect &lt;adres serwera&gt;</code>.</li>
  </ul>
</div>

# Rust – Konfiguracja serwera

## Zanim zaczniesz

- **Hasło administratora (RCON)** jest generowane automatycznie przy pierwszym starcie (16 znaków) i zapisywane w zmiennej środowiskowej serwera `RCON_PASSWORD`. Użyj go do dostępu administratora i RCON.

## Uruchamianie serwera

1. Otwórz panel serwera i uruchom serwer.
2. Pierwszy start pobiera pliki gry, więc może potrwać kilka minut (serwer ma na uruchomienie do 10 minut).
3. Serwer jest gotowy, gdy w konsoli pojawi się `Connection to Steam servers successful`.

## Konfiguracja

- Dodatkowe parametry startowe podaj w zmiennej środowiskowej `ADDITIONAL_ARGS`, np. `+server.hostname "Mój serwer" +server.maxplayers 50`.
- Ustaw `UPDATE=true`, aby zaktualizować pliki serwera przy następnym starcie.

Przed edycją plików konfiguracyjnych zatrzymaj serwer, a następnie uruchom go ponownie, aby zastosować zmiany.

## Dołączanie do serwera

Naciśnij `F1` w menu głównym i wpisz `client.connect <adres serwera>`.

## Zapis i zatrzymywanie

Wpisz `server.save` w konsoli panelu, aby ręcznie zapisać świat. Użyj przycisku **Stop**, aby bezpiecznie wyłączyć serwer.

Ta gra przyjmuje polecenia konsolowe wyłącznie przez RCON – polecenia wpisane w konsoli panelu są automatycznie przekazywane do serwera.
