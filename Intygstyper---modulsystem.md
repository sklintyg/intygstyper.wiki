Intygstyper är strukturerade på ett sätt som håller samman intygsspecifika detaljer och implementationer i en och samma modul. I samma artefakt (jar) paketeras resurser och funktionalitet som sedan används av de "host" applikationer (Mina Intyg, Webcert och Intygstjänsten) som hanterar olika aspekter i ett intygs livscykel.

![intygsmodules](https://github.com/sklintyg/intygstyper/wiki/img/modules.png)

1. Webcert laddar klientresurser (css, js, html) som används inuti webcerts webbapp för att _författa_ och _visa intyg_ (för intygstypen fk7263 även hantera frågor och svar mot Försäkringskassan). Webcert applikationen i sig själv har ingen intygsspecifik funktionalitet.

2. Mina intyg applikationen hämtar och använder även den statiska klientresurser från intygsmoduler för att kunna _titta_ på intygen av typen.

3. Intygstjänsten använder sig av funktionalitet utvecklat i java för att bla. persistera, validera, konvertera intygets innehåll. Inga klientresurser är inblandade här eftersom intygstjänsten är en ren backendtjänst)

Syfter med denna modulära paketering och uppdelning av ansvarsområden är för att lättare kunna ändra och skapa nya intygstyper som de respektive "host" applikationerna kan hantera utan vidare utveckling eftersom de hanterar intyg på ett generiskt sätt.
