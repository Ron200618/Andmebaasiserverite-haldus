# Salvestatud protseduurid

**Eesmärk:** näidata SQL Serveri protseduure, mis lisavad andmeid, tagastavad väljundparameetreid, muudavad tabeli struktuuri või esitavad arvutatud tulemusi.

Kõik näited on mõeldud SQL Serverile. Protseduuride kasutamist kajastab ka [praktiline ülesanne](too.md).

## Andmete lisamine

```sql
CREATE PROCEDURE lisaToode
    @nimetus varchar(20),
    @tootja varchar(20),
    @kogus int,
    @hind money
AS
BEGIN
    INSERT INTO toode(toodeNimi, tootja, toodeHind, toodeKogus)
    VALUES (@nimetus, @tootja, @hind, @kogus);

    SELECT * FROM toode;
END;
```
## Väljundparameetrid: minimaalne ja maksimaalne väärtus

```sql
CREATE PROCEDURE minmaxHind
    @minHind MONEY OUTPUT,
    @maxHind MONEY OUTPUT
AS
BEGIN
    SELECT
        @minHind = MIN(toodeHind),
        @maxHind = MAX(toodeHind)
    FROM toode;
END;
```
## Dünaamiline SQL tabeli muutmiseks

```sql
CREATE PROCEDURE muudatus
    @tegevus varchar(10),
    @tabelinimi varchar(25),
    @veerunimi varchar(25),
    @tyyp varchar(25) = NULL
AS
BEGIN
    DECLARE @sqltegevus varchar(max);

    SET @sqltegevus = CASE
        WHEN @tegevus = 'add' THEN
            CONCAT('ALTER TABLE ', @tabelinimi, ' ADD ', @veerunimi, ' ', @tyyp)

        WHEN @tegevus = 'drop' THEN
            CONCAT('ALTER TABLE ', @tabelinimi, ' DROP COLUMN ', @veerunimi)
    END;

    PRINT @sqltegevus;
    EXEC (@sqltegevus);
END;
```
## Veeru lisamine või kustutamine

See näide kasutab dünaamilist SQL-i tabeli struktuuri muutmiseks.

```sql
CREATE PROCEDURE muudatus
    @tegevus varchar(10),
    @tabelinimi varchar(25),
    @veerunimi varchar(25),
    @tyyp varchar(25) = NULL
AS
BEGIN
    DECLARE @sqltegevus varchar(max);

    SET @sqltegevus = CASE
        WHEN @tegevus = 'add' THEN
            CONCAT('ALTER TABLE ', @tabelinimi, ' ADD ', @veerunimi, ' ', @tyyp)

        WHEN @tegevus = 'drop' THEN
            CONCAT('ALTER TABLE ', @tabelinimi, ' DROP COLUMN ', @veerunimi)
    END;

    PRINT @sqltegevus;
    EXEC (@sqltegevus);
END;

```
## Toodete hinnakategooria kuvamine

Protseduur liigitab tooted hinnaväärtuse põhjal soodsaks või kalliks.

```sql
CREATE PROCEDURE kuvaTootedHinnaKategooriaga
AS
BEGIN
    SELECT
        toodeNimi,
        toodeHind,
        CASE
            WHEN toodeHind < 2 THEN 'soodne'
            ELSE 'kallis'
        END AS hinnaKategooria
    FROM toode;
END;
```
## Olulised mõisted

- `@parameeter` – protseduuri sisendväärtus.
- `OUTPUT` – väljundparameetri märksõna.
- `EXEC` – protseduuri käivitamine.
- Dünaamiline SQL – stringina koostatud SQL-käsk.
- `ALTER TABLE` – tabeli struktuuri muutmine.
