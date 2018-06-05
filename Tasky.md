Tasky dovolují Daemonům vykonává zálohovací úlohy. Není žádné omezení na to kolik tasků jeden daemon může mít ani jaké musí být.

## Kde jsou tasky
Stránka pro tvoření a modifikaci tasků se nachází v sekci Daemons, která je přístupná buď skrz hlavičku každé stránky, či Admin Panel pod jménem Daemon List. Uvnitř stránky Daemonů stačí kliknout na Show Tasks. Zde jsou viditelné tasky patřící vybranému Daemonovi a je zde i možnost vytvořit nové
![Kde najít tasky](https://github.com/lukx1/Backupper/blob/master/docs/Wiki/Pics/Finalni/KdeNajitTasky.png)

## Jak přidat task Daemonovi
Daemonovi lze přidat task na Daemons stránce(AdminDaemons) kliknutím na Show Tasks a poté klikáním na New Task. Task se však neskládá pouze z informací uvedených v meny na tvorbu nového tasku.
![Daemon](https://github.com/lukx1/Backupper/blob/master/docs/Wiki/Pics/Finalni/JakVytvoritDaemona.png)

### Task
Základní zálohovací jednotka.
* Name - Jméno
* Description - Popis
* ZipAlgorith - Algoritmus na zálohování
* CompressionLevel - Úron zálohy, je záleží na algoritmu
* Backup Type - Způsob zálohy
  * NORM - Zkopíruje všechny složky a podsložky z zdroje na cíl
  * DIFF - Vytváří rozdíl mezi poslední normální zálohou a nově změněnými daty
  * INCR - Vytváří rozdíl mezi jakoukoliv poslední zálohou a nově změněnými daty
* Action Before/After - Batch skript

### Location
Značí jedno místo v souborovém systému. Například Windows(Vista a vyšší) ho uvádí ve File Exploreru. Diskové lokace vypadají tímto stylem `C:/Složka/Podsložka/Soubor.přípona`. Kde `C` značí disk, Podsložky jsou organizační jednotky a Soubor.přípona obsahují samotná data.
Položka protocol značí jakým spůsobem se má na lokaci přistoupit. Druhy protokolů jsou
* WND - Jakákoliv lokace co je na vašem disku, což znamená fyzicky na vašem počítači
* WRD - Do lokace je možné přistoupit před Windows systém na vašem počítači, však fyzicky na něm není
* FTP - Lokace je na vzdáleném serveru bežícím na FTP protokolu
* SFTP - Lokace je na vzdáleném serveru bežícím na bezpečném SFTP protokolu
* MYSQL - Lokace je samotná databáze typu MySQL

Některé protokoly požadují přihlašovací údaje nebo extra údaje o připojení více o tom jak je nastavit je v sekci Credentials. Pokud používáte protokol MYSQL, poté značí lokace databázi uvnitř MySQL serveru

### TaskLocation
Váže na sebe dva locationy a značí ze kterého na který přenáší. Například `C:/Obrázky`-> `E:/Zálohy/Obrázky`. Je možné mít vícero tasklocationů pro jeden task

### Times
Značí kdy bude záloha provedena.
* Interval - Perioda v sekundách mezi dvěma zálohami
* StartTime - Kdy má proběhnout první(popřípadě i poslední) záloha
* EndTime - Kdy má zálohování skončit
* Repeat - Zda se má zálohování, s časem v rozmezí mezi StartTime a EndTime opakovat
Vzoroví obrázek pro nastavení času
![Cas](https://github.com/lukx1/Backupper/blob/master/docs/Wiki/Pics/Finalni/JakNastavitCas.png)

### Credentials
Informace pro připojení se na žádanou lokaci
* Host - Host či server poskytující žádanou službu, například FTP host
* Port - Skrz který port se připojit, platí pouze pro FTP,SFTP a MySQL
* Logon Type - Spůsob ověření identity platí pouze pro FTP a SFTP
    * NO LOGON TYPE - Značí že není nutno se příhlásit
    * Anonymous - klient vyžádá anonymní připojení
    * Normal - serveru je poskytnuto jméno a heslo k přihlášení
    * Ostatní - neplatí pro daemona, budou vyhodnoceny stejně jako NO LOGON TYPE

Obrázek pro znázornění
![Credentials](https://github.com/lukx1/Backupper/blob/master/docs/Wiki/Pics/Finalni/Credentials.png)