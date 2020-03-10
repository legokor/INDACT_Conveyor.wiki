# Háromfázisú motor
Háromfázisú villanymotorok forgásirányát a három fázisvezető közül bármely kettő bekötési sorrendjének felcserélésével tudjuk megváltoztatni.
### Adatai(230/400 V)
* 0.75 kW 
* 1350 RPM
* cosφ = 0.8
* [IP55](https://hu.wikipedia.org/wiki/IP-v%C3%A9detts%C3%A9g)
* Datasheet az [issuban](https://github.com/legokor/INDACT_Conveyor/issues/5)

## Bekötés
A bekötés kapcsolási rajzát a [itt](https://github.com/legokor/INDACT_Conveyor/files/4309551/kapcsolasi.rajzok_-Model.pdf) találod pdf formában 

![A kapcsoló relék bekötése](https://user-images.githubusercontent.com/32803252/76268041-01d64b80-626d-11ea-9523-36d38e24df35.png)

A feliratok a kábel színét jelzik
### Táp
A 3 db. fázisvezetőt a villanymotor U1-V1-W1 pontjaira, a védőföldelést a földelő csavarhoz kell bekötni kábelsaruk segítségével. A [kapocsléceket](https://www.google.com/search?q=kapocsl%C3%A9c&oq=kapocsl%C3%A9c&aqs=chrome..69i57.1927j0j1&sourceid=chrome&ie=UTF-8) a villanymotor tekercselésének és a hálózati feszültségnek, ill. – ha van – a frekvenciaváltó által leadott feszültségnek megfelelően kell elhelyezni. Villanymotor direkt indításakor 3x400V-os hálózat esetén 230/400V-os tekercselésű villanymotorokat csillag, 400/690V-os tekercselésű villanymotorokat deltakapcsolásba kell kötni.

![Delta kapcsolás](https://theissdrive.com/wp-content/uploads/delta_D-300x137.jpg)
Delta kapcsolás

![CSillag kapcsolás](https://theissdrive.com/wp-content/uploads/csillag-Y-300x149.jpg)
Csillag kapcsolás

Motor kábelek: Zöld-Föld, többi fázis

### Vezérlés
**Forgásirány váltás előtt meg kell várni, hogy a motor megálljon!!**

Forgás egyik irányba:

| Kábel  | Jel |
|:---|:---|
| Piros  | 1 |
| Fekete | 0 |

Forgás másik irányba:

| Kábel  | Jel |
|:---|:---|
| Piros  | 1 |
| Fekete | 1 |