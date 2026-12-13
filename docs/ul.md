# MovieBase'i kasutajaõiguste ülesanne

**Eesmärk:** luua `MovieBase` andmebaasis filmide ja külaliste tabelid ning määrata produtsendi kasutajale piiratud õigused.

## Ülesande kirjeldus

1. Loo andmebaas `MovieBase` ja tabelid `movies` (`id`, `moviesNimi`, `moviesYear`, `movieDir`, `movieCost`) ning `guest` (`id`, `name`).
2. Lisa vähemalt seitse kirjet.
3. Loo kasutaja `Produtsent` parooliga `director`.
4. Luba kasutajal vaadata ja muuta tabeli `movies` veerge `movieDir` ja `movieCost`; lisa üks enda valitud privileeg.
5. Luba kasutajal tabelist `guest` kirjeid vaadata ja lisada.
6. Keela tabelitest andmete kustutamine.

## Veerupõhise UPDATE-õiguse näide

```sql
GRANT UPDATE (movieCost, movieDir)
ON movies
TO Produtsent;
```

Vaata kasutajate ja õiguste üldjuhendit failist [kasutaja.md](kasutaja.md).
