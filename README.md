# PHP seadistamine ja .htaccess juhend

See õppematerjal on mõeldud PHP õppijale mõistmaks, kuidas muuta serveri ja PHP käitumist vastavalt vajadusele. Siin on kaetud kolm peamist konfigureerimise taset ja lisaks praktilised `.htaccess` näited.

## Sisukord

1. [PHP konfigureerimise tasandid](#php-konfigureerimise-tasandid)
2. [Tabel: Enimkasutatud seadete muutmine](#tabel-enimkasutatud-seadete-muutmine)
3. [Praktiline .htaccess veebiarenduses](#praktiline-htaccess-veebiarenduses)
4. [Turvalisus ja optimeerimine](#turvalisus-ja-optimeerimine)

---

## PHP konfigureerimise tasandid

PHP sätteid saab muuta kolmes põhiliises kohas, sõltuvalt sellest, kui suured on sinu õigused ja kui lokaalset muudatust vajad.

### 1. Globaalne konfiguratsioon (`php.ini`)

See on serveri põhihäälestus. Muudatused siin mõjutavad **kõiki** veebilehti selles serveris. Tavaliselt vajab serveri restarti.

*   **Asukoht:** Sõltub serverist (nt XAMPP: `xampp/php/php.ini`, Ubuntu: `/etc/php/8.1/apache2/php.ini`).
*   **Süntaks:** `võti = väärtus`

```ini
; Näide php.ini failist
display_errors = On
max_execution_time = 30
memory_limit = 128M
```

### 2. Kaustapõhine konfiguratsioon (`.htaccess`)

Kasutatav Apache serverites. Mõjutab ainult seda kausta (ja alamkaustu), kus fail asub. Ei vaja serveri restarti.

*   **Süntaks:**
    *   Tõeväärtused (sisse/välja): `php_flag seade on/off`
    *   Väärtused (numbrid/tekst): `php_value seade väärtus`

```apache
# Näide .htaccess failist
php_flag display_errors on
php_value upload_max_filesize 10M
```

### 3. Käitusaegne konfiguratsioon (PHP koodis)

Seda kasutatakse skripti alguses, et muuta seadeid ainult selle konkreetse skripti tööajaks.

*   **Piirang:** Kõiki seadeid ei saa koodis muuta (nt `upload_max_filesize` on koodis muutmiseks juba liiga hilja).
*   **Funktsioon:** `ini_set('võti', 'väärtus');`

```php
<?php
// Näide PHP faili algusest
ini_set('display_errors', 1);
ini_set('memory_limit', '256M');
?>
```

---

## Tabel: Enimkasutatud seadete muutmine

Siin on spikker levinud seadete muutmiseks erinevates keskkondades.

| Seade | Kirjeldus | PHP koodis (`ini_set`) | .htaccess |
| :--- | :--- | :--- | :--- |
| **Vigade kuvamine** | Arenduses oluline, *lives* ohtlik. | `ini_set('display_errors', 1);` | `php_flag display_errors on` |
| **Vigade logimine** | Vigade salvestamine faili. | `ini_set('log_errors', 1);` | `php_flag log_errors on` |
| **Mälu limiit** | Maksimaalne mälu skriptile. | `ini_set('memory_limit', '256M');` | `php_value memory_limit 256M` |
| **Üleslaadimise suurus** | Max faili suurus (upload). | ❌ *Ei saa muuta* | `php_value upload_max_filesize 20M` |
| **POST andmete maht** | Max vormi andmete maht. | ❌ *Ei saa muuta* | `php_value post_max_size 20M` |
| **Ajalimiit** | Max skripti täitmise aeg (sek). | `set_time_limit(60);` | `php_value max_execution_time 60` |

> **NB!** `upload_max_filesize` ja `post_max_size` muutmine PHP koodis `ini_set()` kaudu ei toimi, sest faili üleslaadimine toimub enne, kui skripti koodi lugema hakatakse. Neid tuleb muuta `.htaccess` või `php.ini` kaudu.

---

## Praktiline .htaccess veebiarenduses

Lisaks PHP häälestamisele on `.htaccess` võimas tööriist URL-ide ja ligipääsude haldamiseks. Need toimivad Apache serveril.

### Ilusad URL-id (Friendly URLs)

Suunab kõik päringud `index.php` failile, võimaldades luua teekondi nagu `example.com/tooted/särgid` faili `tooted.php?kat=särgid` asemel.

```apache
RewriteEngine On
# Kui faili või kausta füüsiliselt ei eksisteeri...
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
# ... suuna päring index.php failile
RewriteRule ^(.*)$ index.php?url=$1 [QSA,L]
```

### Ümbersuunamised (Redirects)

Kasulik, kui oled muutnud faili nime või struktuuri.
*   **301** = Püsiv (Permanent) - otsingumootorid uuendavad lingi.
*   **302** = Ajutine (Temporary).

```apache
# Vana fail uuele (301)
Redirect 301 /vana-leht.php /uus-aadress.php

# Suuna kogu liiklus HTTPS peale
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

### Oma vealehed (Custom Error Pages)

Asenda igav serveri veateade oma disainiga.

```apache
ErrorDocument 404 /404.php
ErrorDocument 500 /500.php
```

---

## Turvalisus ja optimeerimine

### Kaustade sisu peitmine

Keelab failide nimekirja kuvamise ("Index of /"), kui kaustas puudub `index.php` või `index.html`. Väga oluline turvameede.

```apache
Options -Indexes
```

### Konkreetsete failide blokeerimine

Ära luba veebist ligi pääseda konfiguratsioonifailidele, git repositooriumile või logidele.

```apache
# Keela ligipääs .git, .env, .log failidele
<FilesMatch "(\.(git|env|log)|composer\.json|package\.json)$">
    Order allow,deny
    Deny from all
</FilesMatch>
```

### Brauseri vahemälu (Browser Caching)

Käsib brauseril pilte ja stiile meeles pidada, et leht laeks korduval külastusel kiiremini.

```apache
<IfModule mod_expires.c>
    ExpiresActive On
    # Pildid vahemällu 1 kuuks
    ExpiresByType image/jpg "access plus 1 month"
    ExpiresByType image/jpeg "access plus 1 month"
    ExpiresByType image/gif "access plus 1 month"
    ExpiresByType image/png "access plus 1 month"
    # CSS ja JS 1 nädalaks
    ExpiresByType text/css "access plus 1 week"
    ExpiresByType application/javascript "access plus 1 week"
</IfModule>
```
