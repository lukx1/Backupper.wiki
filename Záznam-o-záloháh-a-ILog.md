ILog je klíčová třída poskytující jednoduchý a lehce rozšiřitelný způsob odesílání souborů na server. Pomocí ILogu a dalších tříd je možné parsovat oběma směry. Tímto je dovolena vytvořit záznam o téměr jakékoliv akci.

# Implementace
![ILog](https://github.com/lukx1/Backupper/blob/master/docs/ILog%20odes%C3%ADl%C3%A1n%C3%AD.png)
LogType určuje závažnost záznamu podle
Code je využit k parsování jsonu uloženého uvnitř contentu. Každá třída implementující ILog musí využívat staticky unikátní Code(smí se opakovat pouze u stejných objektů), tohoto bude dosaženo pomocí Guid. Je nutnost vytvořit vlastní řádku v LogContentType se Jménem svojí třídy a unikátním Guid.
Id v concreto logu je nastaveno na -1 protože pokuď je log odevzdán serveru, tak server sám rozhodne jak ID logu udělí. Pokud by však tento log byl přijat od serveru tak by ID bylo nastaveno na existující hodnotu
T Content implementace v Concrete logu naznačuje na to jak by měla být použita. T musí být třídou

# Databázová závyslost
![DB](https://github.com/lukx1/Backupper/blob/master/docs/ILog.png)