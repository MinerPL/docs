---
title: "Factorio – Konfiguracja serwera"
description: "Jak uruchomić serwer Factorio na Craftserve i dołączyć do niego."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>Uruchom serwer i poczekaj, aż konsola zgłosi gotowość – pierwszy start pobiera pliki gry i może potrwać kilka minut.</li>
    <li>Wybierz <strong>Multiplayer</strong> → <strong>Connect to address</strong> i wpisz <code>&lt;adres serwera&gt;</code>.</li>
  </ul>
</div>

# Factorio – Konfiguracja serwera

## Uruchamianie serwera

1. Otwórz panel serwera i uruchom serwer.
2. Pierwszy start pobiera pliki gry, więc może potrwać kilka minut (serwer ma na uruchomienie do 10 minut).
3. Serwer jest gotowy, gdy w konsoli pojawi się `Hosting game at`.

## Konfiguracja

- Jeśli zapis nie istnieje, serwer utworzy nowy przy pierwszym starcie, korzystając z plików `data/map-gen-settings.json` i `data/map-settings.json`.

Przed edycją plików konfiguracyjnych zatrzymaj serwer, a następnie uruchom go ponownie, aby zastosować zmiany.

## Dołączanie do serwera

Wybierz **Multiplayer** → **Connect to address** i wpisz `<adres serwera>`.

## Zapis i zatrzymywanie

Wpisz `/save` w konsoli panelu, aby ręcznie zapisać świat. Użyj przycisku **Stop**, aby bezpiecznie wyłączyć serwer.
