## Předpoklady
* Minimální požadavky stanoveny v [README.md](https://github.com/lukx1/Backupper/blob/master/README.md)
* Administrátorský účet
* Přístup k síti
* Základní schopnosti práce s počítačem
* MySQL server s možností tvořit databáze a mít nad nimi plnou kontrolu
* 5 minut pro instalaci Backupper serveru pomocí IIS
* 15 minut pro instalaci Backupper serveru pomocí IIS Express
* 5 minut pro instalaci jednoho Backupper klienta

## Předmluva o IIS Express
Instalace Backupper serveru pomocí IIS Express je určena pouze pro pokročilé uživatele. Pokud i přesto chcete využít tento způsob použijte návod na [Server Setup pomocí IIS Express](https://github.com/lukx1/Backupper/wiki/Server-Setup-pomoc%C3%AD-IIS-Express).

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

Stahované soubory většinou končí dvojčíslím. 86 značí kompatibilitu s 32-bitovým operačním systémem, ale je kompatibilní i s 64-bitovým. 64 je kompatibilní pouze s 64-bitovým operačním systémem. Pokud nevíte kolika bitový operační systém máte, použijte verze končící s 86. Pokud soubor nekončí žádným číslem, poté je na všechny operační systémy.

Pro plnou instalaci serveru je nutno si stáhnout:
* WebSetup
* db.sql
Pro plnou instalaci Backupper klienta:
* DaemonSetup

## 2. Instalace IIS
Je doporučeno použít návod přímo od Microsoftu:
1.  [Server 2008](https://docs.microsoft.com/en-us/iis/install/installing-iis-7/installing-iis-7-and-above-on-windows-server-2008-or-windows-server-2008-r2)
2. [Server 2012](https://docs.microsoft.com/en-us/iis/get-started/whats-new-in-iis-8/installing-iis-8-on-windows-server-2012)
Pokud není váš návod pro váš operační systém uveden, je nutno abyste našli jiný zdroj pro instalaci IIS.
Při instalaci IIS je nutno zaškrtnout možnost ASP.NET.

## 3. MySQL Setup
Tento návod počítá s tím, že MySQL už máte stažené a funkční. Přihlašte se na váš server a vytvořte novou databázi s enginem InnoDB a vše ostatní nechte základní. Na vámi nově vytvořené databázi spusťte soubor db.sql.

## 4. Instalace Backupper serveru
Spusťte WebSetup a následujte instrukce. Backupper se zobrazí v IIS Manageru. Podle vašich potřeb můžete v IIS nastavit SSL, vazby a další nastavení podle vašich potřeb.

## 5. Nastavení Backupper serveru
Pokud používáte plnou verzi Backupperu (takovou,která není beta/alfa), poté se připojte na serveru pomocí webového prohlížeče(Pokud jste v IIS nastavili vazbu na server.cz a port 3393 poté napište http://server.cz:3393).Následujte instrukce na obrazovce pro první spušťění.

Pokud používáte beta či alfa verzi v C:\Users\<USERNAME>\AppData\Local\Backupper je vytvořte soubor SQLConnect.ini s
následujícím formátem
```
server=[]
database=[]
userid=[]
password=[]
```
kde [] je nahrazeno údaji pro připojení k MySQL databázi.
Ověřte funkčnost tím, že se přihlásíte. Klikněte na odkaz Admin a zadejte `Server` jako jméno a `123456` jako heslo. Poté co jste přihlášen, vstupte do sekce Users a u uživatele Server klikněte na Edit a změňte heslo. Je doporučeno vytvořit nového uživatele s novým heslem a nevyužívat server pro vytváření daemonů.

## 6. Instalace Backupper klienta
Spusťte DaemonSetup a postupujte podle instrukcí instaleru. Objeví se Daemon Setup okno, do kterého vložíte:
1. Adresu serveru (v našem případě http://server.cz:3393)
2. Vlastníka a jeho heslo (`Server` a nové heslo)
Poté klikněte na dokončit.

## 7. Spuštení Backupper klienta
Na serveru v Admin sekci najdete odkaz Pending Daemons, ve kterém bude požadavek na vytvoření. Klikněte na OK a nový daemon bude vytvořen. Poté můžete jít do sekce Daemons a upravit jeho úlohy.

Kroky 6 a 7 můžou být opakovány pro každý nový počítač ve Vaší síti.