---
title: "Assetto Corsa Competizione – Konfiguracja serwera"
description: "Jak uruchomić serwer Assetto Corsa Competizione na Craftserve i dołączyć do niego."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>Uruchom serwer i poczekaj, aż konsola zgłosi gotowość – pierwszy start pobiera pliki gry i może potrwać kilka minut.</li>
    <li>Wybierz <strong>Multiplayer</strong> i wyszukaj serwer po nazwie lub użyj dołączania bezpośredniego, podając adres serwera.</li>
  </ul>
</div>

# Assetto Corsa Competizione – Konfiguracja serwera

## Uruchamianie serwera

1. Otwórz panel serwera i uruchom serwer.
2. Pierwszy start pobiera pliki gry, więc może potrwać kilka minut (serwer ma na uruchomienie do 10 minut).
   Ta gra działa przez warstwę zgodności z Windows (Wine/Proton), więc start może być wolniejszy niż w przypadku natywnych serwerów Linux.
3. Serwer jest gotowy, gdy w konsoli pojawi się `Connection to Steam servers successful`.

## Konfiguracja

- Ustawienia serwera to pliki JSON w folderze `cfg`: `configuration.json` (sieć), `settings.json` (nazwa, hasła) oraz `event.json` (weekend wyścigowy).

Przed edycją plików konfiguracyjnych zatrzymaj serwer, a następnie uruchom go ponownie, aby zastosować zmiany.

## Dołączanie do serwera

Wybierz **Multiplayer** i wyszukaj serwer po nazwie lub użyj dołączania bezpośredniego, podając adres serwera.

## Zapis i zatrzymywanie

Użyj przycisku **Stop** w panelu, aby bezpiecznie wyłączyć serwer i zapisać świat.
