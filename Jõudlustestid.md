### Testimise kirjeldus

Jõudlustestide tegemiseks kasutasime Apache JMeterit. Testimiseks loodi korraga 20 virtuaalset kasutajat, kes iga 5 sekundi tagant saatsid serverile mõne päringu. Seda protsessi tehti 15 korda järjest ehk iga päringut kontrolliti kokku 300 korda. Kontrolliti nii lehekülgede ja resursside laadimist kui ka muid operatsioone (nt sisse logimine, pollimine).

### Tulemused

![Jõudlustesti tulemused](https://i.imgur.com/BFtIuz2.png)
[Suuremalt](https://i.imgur.com/BFtIuz2.png)

### Analüüs

Testimise käigus ühtegi viga ei tekkinud. Kõige enam tunduvad aega võtvad leheküljed mis vajavade suhtlemist andmebaasiga või sessiooni kontrollimist enne lehe laadimist. Vastuse saamise kiiruse graafik oli üsna kirju kuna erinevaid päringuid on üsna palju. Mida aga sealt sai välja lugede oli et testimise käigus (kokku umbes pool tundi) toimus neli suuremat aeglustust. Sellest tulenevalt olid ka paljude päringute maksimaalsed vastuse ajad vaid veidi alla kümne sekundi.

Kõige suurem fail mille laadimist testiti oli kontakti leht, samas 


- kontakt SVG
- mängud ei lae pilte, aga andmebaas (+ dünaamiline koodi gen)
- 