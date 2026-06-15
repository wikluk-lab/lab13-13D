# Wiktor Luksik

## POLECENIA ZOSTALY WYKONANE NA COMPOSE BEZ SECRETOW NIE WKLEJAŁEM DRUGI RAZ TEGO SAMEGO JAK ZROBIŁEM TO Z SECRETAMI
Polecenia 

## Uruchomienie środowiska

### 1. Start kontenerów

```powershell
docker compose up -d
```

To polecenie uruchamia wszystkie usługi z pliku `docker-compose.yaml` w tle.

**Wynik działania / zrzut ekranu:**

![WSTAW_TUTAJ_SCREEN_UP](tu_wklej_zdjecie_lub_usun_ten_wiersz)

### 2. Sprawdzenie stanu kontenerów

```powershell
docker compose ps
```

To polecenie wyświetla listę usług Compose oraz ich aktualny stan działania.

**Wynik działania / zrzut ekranu:**

![WSTAW_TUTAJ_SCREEN_PS](tu_wklej_zdjecie_lub_usun_ten_wiersz)

## Logi usług

### 3. Logi usługi Nginx

```powershell
docker compose logs nginx
```

To polecenie pokazuje logi kontenera `nginx`, co pozwala sprawdzić, czy serwer WWW uruchomił się poprawnie.

**Wynik działania / zrzut ekranu:**

![WSTAW_TUTAJ_SCREEN_LOGS_NGINX](tu_wklej_zdjecie_lub_usun_ten_wiersz)

### 4. Logi usługi PHP

```powershell
docker compose logs php
```

To polecenie pokazuje logi kontenera `php`, dzięki czemu można zweryfikować działanie PHP-FPM.

**Wynik działania / zrzut ekranu:**

![WSTAW_TUTAJ_SCREEN_LOGS_PHP](tu_wklej_zdjecie_lub_usun_ten_wiersz)

### 5. Logi usługi MySQL

```powershell
docker compose logs mysql
```

To polecenie pokazuje logi kontenera `mysql`, co umożliwia sprawdzenie poprawnej inicjalizacji serwera bazy danych.

**Wynik działania / zrzut ekranu:**

![WSTAW_TUTAJ_SCREEN_LOGS_MYSQL](tu_wklej_zdjecie_lub_usun_ten_wiersz)

### 6. Logi usługi phpMyAdmin

```powershell
docker compose logs phpmyadmin
```

To polecenie pokazuje logi kontenera `phpmyadmin`, co pozwala sprawdzić, czy interfejs do zarządzania bazą został uruchomiony poprawnie.

**Wynik działania / zrzut ekranu:**

![WSTAW_TUTAJ_SCREEN_LOGS_PMA](tu_wklej_zdjecie_lub_usun_ten_wiersz)

## Weryfikacja działania bez secrets

### 7. Strona aplikacji

Adres:

```text
http://localhost:4001
```

Ten adres prowadzi do usługi Nginx, która powinna wyświetlić startową stronę `index.php` aplikacji LEMP.

**Zrzut ekranu:**

![WSTAW_TUTAJ_SCREEN_HTTP_4001_BEZ_SECRETS](tu_wklej_zdjecie_lub_usun_ten_wiersz)

### 8. phpMyAdmin

Adres:

```text
http://localhost:6001
```

Ten adres prowadzi do phpMyAdmin, który powinien umożliwić zalogowanie się do serwera MySQL.

**Zrzut ekranu:**

![WSTAW_TUTAJ_SCREEN_HTTP_6001_BEZ_SECRETS](tu_wklej_zdjecie_lub_usun_ten_wiersz)

## Weryfikacja działania z secrets

### 9. Strona aplikacji

Adres:

```text
http://localhost:4001
```

Ten adres ponownie potwierdza poprawne działanie stosu LEMP po wdrożeniu mechanizmu secrets.

**Zrzut ekranu:**

![WSTAW_TUTAJ_SCREEN_HTTP_4001_Z_SECRETS](tu_wklej_zdjecie_lub_usun_ten_wiersz)

### 10. phpMyAdmin

Adres:

```text
http://localhost:6001
```

Ten adres potwierdza, że po wdrożeniu secrets nadal możliwy jest dostęp do phpMyAdmin i połączenie z bazą danych.

**Zrzut ekranu:**

![WSTAW_TUTAJ_SCREEN_HTTP_6001_Z_SECRETS](tu_wklej_zdjecie_lub_usun_ten_wiersz)

## Inicjalizacja testowej bazy danych

### 11. Logowanie do MySQL w kontenerze

```powershell
docker exec -it lemp-mysql mysql -uroot -p
```

To polecenie uruchamia klienta MySQL wewnątrz kontenera i pozwala zalogować się na konto `root`, aby ręcznie sprawdzić lub utworzyć bazę danych.

**Wynik działania / zrzut ekranu:**

![WSTAW_TUTAJ_SCREEN_LOGIN_MYSQL](tu_wklej_zdjecie_lub_usun_ten_wiersz)

### 12. Wyświetlenie listy baz danych

```sql
SHOW DATABASES;
```

To polecenie wyświetla listę wszystkich baz danych dostępnych na serwerze MySQL.

**Wynik działania / zrzut ekranu:**

![WSTAW_TUTAJ_SCREEN_SHOW_DATABASES](tu_wklej_zdjecie_lub_usun_ten_wiersz)

### 13. Utworzenie testowej bazy danych

```sql
CREATE DATABASE moja_testowa_baza;
```

To polecenie tworzy nową testową bazę danych na serwerze MySQL.

**Wynik działania / zrzut ekranu:**

![WSTAW_TUTAJ_SCREEN_CREATE_DATABASE](tu_wklej_zdjecie_lub_usun_ten_wiersz)

### 14. Ponowne sprawdzenie listy baz danych

```sql
SHOW DATABASES;
```

To polecenie pozwala potwierdzić, że nowo utworzona baza danych jest widoczna na liście.

**Wynik działania / zrzut ekranu:**

![WSTAW_TUTAJ_SCREEN_SHOW_DATABASES_AFTER_CREATE](tu_wklej_zdjecie_lub_usun_ten_wiersz)

## Uwagi

W wersji z secrets dane wrażliwe, takie jak hasła do MySQL, są przekazywane do kontenera z wykorzystaniem mechanizmu `secrets`, zamiast wpisywania ich bezpośrednio w `environment`.

W sprawozdaniu warto zaznaczyć, że:
- stos LEMP działa poprawnie i wyświetla stronę startową `index.php`,
- phpMyAdmin jest dostępny pod portem `6001`,
- baza `testdb` może zostać utworzona automatycznie przy inicjalizacji MySQL,
- testową bazę danych można również utworzyć ręcznie poleceniem SQL.