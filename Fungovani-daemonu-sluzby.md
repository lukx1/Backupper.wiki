1. Nainstaluje se sluzba na server s prednastavenou adresou hlavniho serveru
2. Sluzba se podiva do sve konfigurace jestli ma jiz nastavene plate (spravny format) guid
	ne -> 3.
3. Sluzba si vygeneruje guid do konfigu 
4. Sluzba zacne bitchovat server aby ji zaregistroval pomoci sveho guid v konfigu
	uspesne zaregistrovan ?
		ano -> 5.
		ne -> 4.
5. Sluzba posle serveru sve guid v modu zadosti o konfigy
	existuje toto guid v databazi?
		ano -> 6.
		ne -> 4.
6. sluzba vejde do periodickeho loopu kroku 5. a kroku 7.
7. sluzba checkne jestli ma provest nejake backupy a vymaze ty expirovane ty u kterych je zarucene ze se v budoucnu sto procente neprovedou