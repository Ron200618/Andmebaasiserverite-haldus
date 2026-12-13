# Andmebaaside haldamise portfoolio

See repositoorium koondab Ron-Sebastian Lübeki SQL-i õppematerjalid ja praktilised harjutused. Näited katavad andmebaasi struktuuri loomise, andmetega töötamise ning kasutajate ja andmebaasiobjektide haldamise.

## Tehnoloogiad ja teemad

- **Microsoft SQL Server** koos SQL Server Management Studioga.
- **MySQL/MariaDB XAMPP-i keskkonnas** ja phpMyAdminis.
- Tabelite loomine ja muutmine, primaar- ja välisvõtmed ning tabelitevahelised seosed.
- Andmete lisamine, muutmine, kustutamine, filtreerimine, järjestamine, ühendamine ja koondamine.
- Vaated, salvestatud protseduurid ja trigerid.
- Kasutajate autentimine ning õiguste määramine `GRANT`- ja `DENY`-käskudega.

## Repositooriumi struktuur

### Dokumentatsioon

| Fail | Sisu |
| --- | --- |
| [Andmebaasi alused](docs/andmebaasi-alused.md) | Mõisted, andmetüübid, piirangud, seosed ja õpetaja/õppeaine näide. |
| [Tabelivõtmed](docs/keys.md) | Primaar-, välis-, unikaal-, liit-, kandidaat- ja muud võtmed. |
| [SELECT-päringud ja vaated](docs/select.md) | Autode näidisandmed, päringud, koondamine ja vaated. |
| [Vaated](docs/vaade.md) | Vaadete loomine, pärimine ja eemaldamine SQL Serveris. |
| [Salvestatud protseduurid](docs/protseduur.md) | Sisend- ja väljundparameetrid ning dünaamilise SQL-i näited. |
| [Trigerid](docs/triger.md) | Lisamise, muutmise ja kustutamise logimine SQL Serveris ja MariaDB-s. |
| [SQL Serveri kasutajad ja õigused](docs/kasutaja.md) | Autentimine, kasutajate loomine, rollid ning õiguste harjutused. |
| [XAMPP-i kasutajaõiguste harjutus](docs/kasutaja_xamp.md) | phpMyAdmini kasutajaõiguste ekraanipildid ja töö käik. |
| [Küsimuste ja DML-i harjutus](docs/kysimused.md) | Harjutuse ekraanipildid, sh DML-i osa. |
| [Praktiline ülesanne](docs/ul.md) | MovieBase'i andmebaasi ja rolli õiguste ülesande kirjeldus. |
| [Lahendatud andmebaasiülesanne](docs/too.md) | Kliendi-, ostu- ja tootetabelite protseduuride, vaadete ning trigerite näited. |

### SQL-skriptid

| Fail | Sisu |
| --- | --- |
| [ALTER TABLE harjutus](sql-scripts/ALTER_TABLEday2.sql) | Tabelite ja veergude muutmine, piirangud ning seosed. |
| [CREATE ja ALTER ülesanne](sql-scripts/CREATE_ALTER-ÜL1.sql) | Kategooria-, toote-, müügi- ja klienditabelid. |
| [Tabelite loomise laused](sql-scripts/CreateTablelaused.sql) | Õpilase- ja tunnitabeli loomine ning andmetega töötamine. |
| [Töötajate päringud ja JOIN-id](sql-scripts/Emloyeers_select_join.sql) | Töötajate, osakondade ja juhtide päringud ja ühendused. |
| [Välisvõtme näide](sql-scripts/Foreignkey.sql) | Seotud tabelite kasutamine ja ridade kustutamine. |
| [Andmebaasi algusharjutus](sql-scripts/algus.sql) | Õpilase- ja tunnitabelite põhitoimingud. |
| [LOGITpe24 andmebaasi skript](sql-scripts/logitpe24baas.sql) | Õpilase, õpetaja ja õppeaine tabelite näited. |
| [Veebipoe andmebaas](sql-scripts/veebipood.sql) | Müügi, toodete, klientide, töötajate ja laoseisu tabelid. |

Dokumentatsioonis olevad ekraanipildid on lisatud GitHubi manustena; eraldi kohalike pildifailide kausta repositooriumis ei ole.

## Kasutamine

Vali skript vastavalt kasutatavale andmebaasimootorile ning käivita see SSMS-is või phpMyAdminis. Skriptid on õppematerjalid, mitte järjest käivitatav migratsioonikomplekt: enne käivitamist vaata üle andmebaasi nimi, objektide sõltuvused ja kasutatud SQL-dialekt. Mõned harjutused sisaldavad `DROP`, `DELETE`, `GRANT` või `DENY` käske; katseta neid ainult sobivas õppekeskkonnas.
