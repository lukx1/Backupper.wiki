Daemoni provádějí tasky získané od serveru. Uživatelé mají možnost svým daemonům přiřadit tasky, nastavit lokace, časy a další hodnoty.

## Vytváření Daemonů
Daemony nelze ručne vytvořit. Pokud používáte OCI, poté stačí pouze nainstalovat Daemona na zvoleném počítači a požadavek na vytvoření Daemona se zobrazí v Pending for approval. Pokud OCI nepoužíváte, poté je nutné vystavit nový Preshared Key na stránce Preshared Keys, tento klíč Dameonovi předáte a bude automaticky poté vytvořen. Stejný výsledek má přijmutí Daemona pomocí OCI

## Permise
Všichni Daemoni podléhají permisím jím uděleným skrz skupiny do kterých patří, pokud jste Daemona nezařadili do žádné skupiny, poté bude pouze v základní skupině Daemons. Více o skupinách najdete v sekci Zabezpečení a delegace na stránce [https://github.com/lukx1/Backupper/wiki/U%C5%BEivatel%C3%A9](Uživatelé).

## Banování
Daemon může být zabanován upravením skupin do kterých daemon patří a vyřazením ho ze skupiny Daemons. Tímto strátí práva na přihlášení. Není však možné zajistit že daemon přestane fungovat. Pokud používá neoficiální kód, poté může stále běžet i bez kontaktu se serverem.