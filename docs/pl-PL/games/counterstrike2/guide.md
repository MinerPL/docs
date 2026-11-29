---
title: "Counter-Strike 2 – Konfiguracja serwera"
description: "Jak uruchomić serwer Counter-Strike 2 na Craftserve i dołączyć do niego."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>Uruchom serwer i poczekaj, aż konsola zgłosi gotowość – pierwszy start pobiera pliki gry i może potrwać kilka minut.</li>
    <li>Otwórz konsolę w grze (<code>~</code>) i wpisz <code>connect &lt;adres serwera&gt;</code>.</li>
  </ul>
</div>

# Counter-Strike 2 – Konfiguracja serwera

## Zanim zaczniesz

- Aby serwer był widoczny na publicznej liście, możesz potrzebować tokenu Steam **Game Server Login Token (GSLT)** utworzonego dla CS2 (App ID 730).

## Uruchamianie serwera

1. Otwórz panel serwera i uruchom serwer.
2. Pierwszy start pobiera pliki gry, więc może potrwać kilka minut (serwer ma na uruchomienie do 10 minut).
3. Serwer jest gotowy, gdy w konsoli pojawi się `Connection to Steam servers successful`.

## Konfiguracja

- Mapa startowa to domyślnie `de_dust2` – zmienisz ją zmienną środowiskową `CS_MAP`.
- Ustawienia serwera dodaj w pliku `game/csgo/cfg/server.cfg`.

Przed edycją plików konfiguracyjnych zatrzymaj serwer, a następnie uruchom go ponownie, aby zastosować zmiany.

## Dołączanie do serwera

Otwórz konsolę w grze (`~`) i wpisz `connect <adres serwera>`.

## Zapis i zatrzymywanie

Użyj przycisku **Stop** w panelu, aby bezpiecznie wyłączyć serwer i zapisać świat.
