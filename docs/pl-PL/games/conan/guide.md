---
title: "Conan Exiles – Konfiguracja serwera"
description: "Jak uruchomić serwer Conan Exiles na Craftserve i dołączyć do niego."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>Hasło administratora (RCON) generuje się automatycznie przy pierwszym starcie.</li>
    <li>Uruchom serwer i poczekaj, aż konsola zgłosi gotowość – pierwszy start pobiera pliki gry i może potrwać kilka minut.</li>
    <li>Wybierz <strong>Online</strong> → <strong>Server Browser</strong> i wyszukaj serwer albo użyj <strong>Direct Connect</strong>, wpisując <code>&lt;adres serwera&gt;</code>.</li>
  </ul>
</div>

# Conan Exiles – Konfiguracja serwera

## Zanim zaczniesz

- **Hasło administratora (RCON)** jest generowane automatycznie przy pierwszym starcie (16 znaków) i zapisywane w zmiennej środowiskowej serwera `RCON_PASSWORD`. Użyj go do dostępu administratora i RCON.
- Wygenerowane hasło jest jednocześnie **hasłem administratora** – w grze otwórz menu ustawień, wybierz **Make me Admin** i wpisz je.

## Uruchamianie serwera

1. Otwórz panel serwera i uruchom serwer.
2. Pierwszy start pobiera pliki gry, więc może potrwać kilka minut (serwer ma na uruchomienie do 10 minut).
   Ta gra działa przez warstwę zgodności z Windows (Wine/Proton), więc start może być wolniejszy niż w przypadku natywnych serwerów Linux.
3. Serwer jest gotowy, gdy w konsoli pojawi się `Connection to Steam servers successful`.

## Konfiguracja

- Ustawienia serwera (nazwa, hasło, zasady) znajdują się w pliku `ServerSettings.ini`.

Przed edycją plików konfiguracyjnych zatrzymaj serwer, a następnie uruchom go ponownie, aby zastosować zmiany.

## Dołączanie do serwera

Wybierz **Online** → **Server Browser** i wyszukaj serwer albo użyj **Direct Connect**, wpisując `<adres serwera>`.

## Zapis i zatrzymywanie

Użyj przycisku **Stop** w panelu, aby bezpiecznie wyłączyć serwer i zapisać świat.

Ta gra przyjmuje polecenia konsolowe wyłącznie przez RCON – polecenia wpisane w konsoli panelu są automatycznie przekazywane do serwera.
