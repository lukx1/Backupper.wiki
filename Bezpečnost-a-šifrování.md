Backupper využívá vícero algoritmů k zabezpečení přenosu dat a hesel. Pro více informací o jejich implementaci přejděte na požadovanou sekci

## Sekce
1. Vysvětlení
2. Klient
3. Server
4. Databáze
5. Ostatní

## Vysvětlení
![sifrovani](https://github.com/lukx1/Backupper/blob/master/docs/Asymetrick%C3%A9%C5%A0ifrov%C3%A1n%C3%AD.png)
### Klient(v tomto smyslu uživatel) ku serveru

Vlastní svoje heslo **`P`** které používá k přihlášení se na portál Backupper serveru.
Heslo/a pro přihlášení se do externí účtů, např. FTP účtu. 

## Klient
Klient může využívat HTTPS, pokud je zadáno při instalaci daemona(pokud byla daná adresa `https://...`). Klient také drží Private klíč jeho majitele. Toto je nutno, jelikož je vyžadován k dešifrování hesel.