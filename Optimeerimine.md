## Näitajad enne optimeerimist

Siin välja toodud avalehe näitajad, aga enamustel lehtedel on need samad.

**Google PageSpeed**

![Google Desktop Before](https://i.imgur.com/J6EVHRu.png)
![Google Mobile Before](https://i.imgur.com/LPEjhye.png)

**Pingdom failide kohta** (pollimise pärast on ajaskaala lai)

![Pingdom Files Before](https://i.imgur.com/tLS4Ix9.png)

## Optimeeringud

### Teostatud optimeeringud:
* Vähem olulised JavaScript ja CSS failid laetakse viimastena, mitte kohe alguse
  * HTML laetakse nüüd kordades kiiremini
* Failidele aegumise perioodid
  * Paljud failid laetakse ketta puhvrilt - nende laadimisele ei kulu üldse võrgu resursse
* JavaScript minimiseeritud
  * Failide suurus kahanes ~25%
* CSS minimiseeritud
  * Failide suurus kahanes ~25%
* Piltide suurust vähendatud ja pakitud
  * Galerii piltide suurus kahanes PNG'de puhul keskmiselt 65%, JPEG puhul keskmiselt 35%

### Tegemata optimeeringud:
* Bootstrap ja enda CSS failid laetaks endiselt alguses
  * Selleks, et lehekülge ei näidatakse alguses ebakorrektselt
* _Reduce server response time_
  * Oleneb põhiliselt 000webhostist
* _Leverage browser caching_
  *  Enda failidele tehtud, aga Google välised failid põhjustavad seda


## Näitajad pärast optimeerimist

**Google PageSpeed**

![Google Desktop After](https://i.imgur.com/WjOW9xu.png)
![Google Mobile After](https://i.imgur.com/KF4bTZv.png)

**Pingdom failide kohta**

![Pingdom Files After](https://i.imgur.com/7n4hNmB.png)
