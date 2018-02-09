Zálohovací SW
-	Zálohovat soubory
-	Na PC bude nějaká služba co bude spravovat zálohování, a bude se to moc spravovat z jednoho bodu
-	Budu chtít zálohovat soubory do libovolný destinace
o	Lokální disk, třeba z C:/ na D:/
o	Záloha na externí FTP Server
o	SFTP, SCP (SSH)
o	Síťový disk
Zálohovat budu chtít soubory. Ty budu chtít zálohovat Plain, prostě tak jak jsou, nebo ZIP (Archiv), ideálně i možnost zvolit kompresy.
Zvolit si kdy zálohovat, jednorázová, opakovaná, na určitý čas (jednou za měsíc/rok/den/týden…) Prostě mít možnost definovat periodicitu, specifikovat třeba každý Pondělí od třeaba 10.4 do 24.5.
Jak zálohovat.
-	Full-Backup (1 k 1) (100 GB se proste zkopiruje)
-	Differencialni
o	Na začátku stejná jako full-backup
o	Další bude backupovat jen rozdíly mezi backupem a posledním full-backupem
o	1[A,B,C], 2[D], 3[D,E,F]
o	Možnost definovat kolik těch Diferencí se bude moct dělat před novým FULL
	Maximálně nějaký count, nebo nějaký určitý čas (třeba každou neděli) reset
	Kolik záloh chci schovávat (posledních 30 dnů, nebo posledních 30 záloh)
-	Incrementialni
o	Na začátku jako full-backup
o	Pak se zálohuje jen to co přibyde
o	1[A,B,C], 2[D], 3[E,F]
o	Možnost definovat kolik těch Incrementů se bude moct dělat před novým FULL
	Maximálně nějaký count, nebo nějaký určitý čas (třeba každou neděli) reset
	Kolik záloh chci schovávat (posledních 30 dnů, nebo posledních 30 záloh)
Targetů může být víc, třeba I na Lokál, i na FTP
Mailem notifikace jestli záloha prošla nebo neprošla, aby přišlo v definovaných intervalech shrnutí, ne SPAM po každé záloze.
Zálohovat i Databáze, MySQL. MySQL DUMP, vyflusne soubor který se pak zazálohuje.
Definovat server atd.
Možnost definovat co se má stát předtím taskem, a co po tom tasku (před taskem restartovat server atd.)
Server poběží pořád
Administrační APP(sama nebude mít témě žádné funkce)
Daemon – téměř žádné GUI, jen se bude ptát jestli má něco dělat
Uživatelský účty

Architektura:  [Databáze] < [SERVER, RestAPI .net] < Administrační Aplikace(Konfigurovat klienty)
						   < Daemon(Client)
Admin vyrobí objekt Konfigurace co se uloží do databáze, ten Daemon se bude v rozumných intervalech dotazovat serveru na konfiguraci, jestli nebude na Daemonovy aktuální tak si ji stáhne. Daemon pojede podle konfigurace. Kdybi se o něm dlouho nevědělo tak se o něm dá vědět.
Admin si může stáhnout informace o Daemonech, kdy se naposledy ozvaly atd.
Daemon by měl mít svůj identifikátor. Daemon se dá zabanovat/ignorovat, ideálně aby měl Daemon přihlašovací token. Aby se to logovalo.
Technologie: Daemon(služba, Windows Service, multiplatformní) Admin(Webovej, Angular)


