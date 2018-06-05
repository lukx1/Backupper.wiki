## Předmluva
Není doporučeno sdílet jeden účet mezi vícero lidmi. Účet `Server` by měl být využíván pouze pro správu, nikoliv pro vytváření Daemonů. Zásady databáze také nedovolují vícero účtů se stejným přihlašovacím jménem(Nicknameem), však uživatelské jméno(Full name) žádné zásady nemá.

## Vytváření nových uživatelů
Administrátoři(včetně samotného uživatele `Server`) mají pravomoc vytvářet nové uživatele. Vytvořit nového uživatele je možné pomocí následujících kroků.

1. V Admin Panelu vstupte do sekce User List
2. Klikněte na New User
3. Zadejte požadované údaje

![Uzivatele](https://github.com/lukx1/Backupper/blob/master/docs/Wiki/Pics/Finalni/JakDelatUzivatele.png)

## Zabezpečení a delegace
Administrátoři mohou zařadit jakéhokoliv uživatele do skupiny. Skupiny je shrnutí různých povolení a zákazů. Například skupina Administrators dovolí naprostou kontrolu nad serverem. Na stránce AdminGroups je možné upravovat a vytvářet nové skupiny jak pro uživatele, tak pro daemoni. Kliknutím na Permission uvnitř AdminGroups lze přiřadit skupině, a tím je uživatelům kterí do ní patří, permise.