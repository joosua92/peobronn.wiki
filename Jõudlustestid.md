### Testimise kirjeldus

Jõudlustestide tegemiseks kasutasime Apache JMeterit. Testimiseks loodi korraga 20 virtuaalset kasutajat, kes iga 5 sekundi tagant saatsid serverile mõne päringu. Seda protsessi tehti 15 korda järjest ehk iga päringut kontrolliti kokku 300 korda. Kontrolliti nii lehekülgede ja resursside laadimist kui ka muid operatsioone (nt sisse logimine, pollimine).

### Tulemused

![Jõudlustesti tulemused](https://i.imgur.com/BFtIuz2.png)
[Suuremalt](https://i.imgur.com/BFtIuz2.png)

### Analüüs

Testimise käigus ühtegi viga ei tekkinud. 

- Vigu ei tekkinud
- Mõned suuremad
- Spikeid
- kontakt SVG
- andmebaasiga ühendus
- mängud ei lae pilte, aga andmebaas (+ dünaamiline koodi gen)
- 