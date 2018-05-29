## Předpoklady
* Minimální požadavky stanoveny v [README.md](https://github.com/lukx1/Backupper/blob/master/README.md)
* Administrátorský účet
* Přístup k síti
* Základní schopnosti práce s počítačem
* MySQL server s možností tvořit databáze a mít nad nimi plnou kontrolu
* 5 Minut pro instalaci Backupper serveru pomocí IIS
* 15 Minut pro instalaci Backupper serveru pomocí IIS Express
* 5 Minut pro instalaci jednoho Backupper klienta

## Předmluva o IIS Express
Instalace Backupper serveru pomocí IIS Express je určena pouze pro pokročilé uživatele. Pokud i přesto chcete využít tento způsob následujte návod na [Server Setup pomocí IIS Express](https://github.com/lukx1/Backupper/wiki/Server-Setup-pomoc%C3%AD-IIS-Express).

## Postup
1. Stažení
2. Instalace IIS
3. MySQL setup
4. Instalace Backupper serveru
5. Nastavení Backupper serveru
6. Instalace Backupper klienta
7. Spuštění Backupper klienta

## 1. Stažení
Na stránce [Releases](https://github.com/lukx1/Backupper/releases) si stáhněte nejnovější stabilní verzi zdrojových dat serveru. Stabilní verze poznáte podle toho že:

* Nejsou označeny jako pre-release
* Tag neobsahuje označení jako alfa nebo beta(např. v0.2-alpha by byla vývojářská verze v alfa fázi)
Zdrojová data jsou vždy pojmenována Server_Source.7z nebo Server_Source.zip.

Stahované soubory většinou končí dvojčíslím. 86 značí kompatibilitu s 32-bitovým operačním systémem, ale je kompatibilní i s 64-bitovým. 64 je kompatibilní pouze s 64-bitovým operačním systémem. Pokud nevíte kolika bitový operační systém máte použijte verze končící s 86

Pro plnou instalaci je nutno si stáhnout:
* WebSetup
* DaemonSetup
* db.sql