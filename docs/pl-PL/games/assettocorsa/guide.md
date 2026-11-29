---
title: "Assetto Corsa – Konfiguracja serwera"
description: "Jak uruchomić serwer Assetto Corsa na Craftserve i dołączyć do niego."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>Uruchom serwer i poczekaj, aż konsola zgłosi gotowość – pierwszy start pobiera pliki gry i może potrwać kilka minut.</li>
    <li>Użyj Content Managera lub listy <strong>Online</strong> w grze i wyszukaj serwer albo dodaj <code>&lt;adres serwera&gt;</code>.</li>
  </ul>
</div>

# Assetto Corsa – Konfiguracja serwera

## Uruchamianie serwera

1. Otwórz panel serwera i uruchom serwer.
2. Pierwszy start pobiera pliki gry, więc może potrwać kilka minut (serwer ma na uruchomienie do 10 minut).
   Ta gra działa przez warstwę zgodności z Windows (Wine/Proton), więc start może być wolniejszy niż w przypadku natywnych serwerów Linux.
3. Serwer jest gotowy, gdy w konsoli pojawi się `Connection to Steam servers successful`.

## Konfiguracja

- Ustawienia serwera znajdują się w `cfg/server_cfg.ini`, a samochody i sloty w `cfg/entry_list.ini`.

Przed edycją plików konfiguracyjnych zatrzymaj serwer, a następnie uruchom go ponownie, aby zastosować zmiany.

## Dołączanie do serwera

Użyj Content Managera lub listy **Online** w grze i wyszukaj serwer albo dodaj `<adres serwera>`.

## Zapis i zatrzymywanie

Użyj przycisku **Stop** w panelu, aby bezpiecznie wyłączyć serwer i zapisać świat.
