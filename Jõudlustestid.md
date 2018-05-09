### Testimise kirjeldus

Jõudlustestide tegemiseks kasutasime Apache JMeterit. Testimiseks loodi korraga 20 virtuaalset kasutajat, kes iga 5 sekundi tagant saatsid serverile mõne päringu. Seda protsessi tehti 15 korda järjest ehk iga päringut kontrolliti kokku 300 korda. Kontrolliti nii lehekülgede ja resursside laadimist kui ka muid operatsioone (nt sisse logimine, pollimine).

### Tulemused

![Jõudlustesti tulemused](https://i.imgur.com/BFtIuz2.png)
[Suuremalt](https://i.imgur.com/BFtIuz2.png)

### Analüüs

Testimise käigus ühtegi viga ei tekkinud. Kõige enam tunduvad aega võtvad leheküljed mis vajavade suhtlemist andmebaasiga või sessiooni kontrollimist enne lehe laadimist. Vastuse saamise kiiruse graafik oli üsna kirju, kuna erinevaid päringuid on üsna palju. Mida aga sealt sai välja lugede oli, et testimise käigus (kokku umbes pool tundi) toimus neli suuremat aeglustust serveri töös. Sellest tulenevalt olid ka paljude päringute maksimaalsed vastuse ajad vaid veidi alla kümne sekundi.

Kõige suurem fail mille laadimist testiti oli kontakti leht, samas sai see laetud üsna kiiresti. Seda ilmselt sellepärast, et suure osa lehest moodustab SVG fail (mis on XML põhine keel), mis kirjutatakse otse HTML-i sisse. Seega on lehekülje lähtekood suur, aga samas kiirelt koostatav.

Praktikas on kõige aeglasemalt laadiv leht kindlasti mängude leht, kuna seal on hulga suuri pilte, mille laadimine võtab aega. Jõudlustestide käigus aga ei laetud pilte, mistõttu laaditi leht üsna kiirelt.