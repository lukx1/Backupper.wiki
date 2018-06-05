Server Backuperu může běžet i na ne-serverových Microsoft operačních systémech. Je možné ho spustit podporovaných operačních systémech (viz. README.md).

## Požadavky
Základní požadavky pro server (viz. README.md) + všechny další které Microsoft uvadí pro instalaci vaší požadované verze IIS Express. Administrátorský účet 

## Postup
1. Stažení IIS Express
2. Instalace IIS Express
3. Stažení zdrojových dat pro server
4. Spuštění IIS Express
5. (dobrovolné) Spouštění IIS Express při zapnutí počítače

## 1. Stažení IIS Express
IIS Express je možné stáhnout z oficiální  stránky Microsoftu - [IIS Express 10.0](https://www.microsoft.com/en-ca/download/details.aspx?id=48264). Však je možné, že v tu chvíli co se na tuto stránk díváte, že už vyšla novější verze IIS Express, v tom případě doporučuje stažení této verze, také z oficiálních stránek Microsoftu
## 2. Instalace IIS Express
Po stažení IIS Express dvojklikněte na stažení program a následujte instrukce v dialogovém okně. Pokud se vyskytnou chyby při instalaci navštivte stránku Troubleshooting.
## 3. Stažení zdrojových dat
Na stránce [Releases](https://github.com/lukx1/Backupper/releases) si stáhněte nejnovější stabilní verzi zdrojových dat serveru. Stabilní verze poznáte podle toho že:
1. Nejsou označeny jako pre-release
2. Že jejich tag neobsahuje označení jako alfa nebo beta(např. v0.2-alpha by byla vývojářská verze v alfa fázi)

Zdrojová data jsou vždy pojmenována Server_Source.7z nebo Server_Source.zip. Pokud nejnovější verze neobsahuje zdrojová data serveru, poté najděte druhou stabilní verzi, která je obsahuje. Stažená data extrahujte na vámi zvolenou destinaci např. na C:\server.
## 4. Spuštění IIS Express
Otevřte Okno spuštení pomocí klávesové zkratky [Windows Klávesy]+[R], napiště `cmd` a stiskněte enter. Pokud máte 64 bitový operační systém napiště `C:\Program Files\IIS Express\iisexpress.exe /path:"[CESTA K SERVERU]" /port:3393`.

Pokud máte 32 bitový operační systém napiště `C:\Program Files\IIS Express(x86)\iisexpress.exe /path:"[CESTA K SERVERU]" /port:3393`. Místo [CESTA K SERVERU] do úvozovek napiště vaší cestu k extrahovaným zdrojovým datům serveru(pokud následujete tento příklad zadejte C:\server)
## 5. Spouštění IIS Express při zapnutí počítače
Otevřete notepad a napiště tento text `CALL C:\Program Files\IIS Express\iisexpress.exe /path:"[CESTA K SERVERU]" /port:3393` (zno nahraďte [CESTA K SERVERU] na cestu k datům serveru). Uložte tento soubor do složky `C:\Users\[VAŠE JMÉNO]\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup` se jménem `server_start.bat`