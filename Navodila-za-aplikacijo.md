Uporaba »Lokacijskega grafa«

1. Izberite poljubno ustanovo oz. javnofinančnega uporabnika, s tem da v iskalnik vnesete ključno besedo, matično številko, davčno številko ali šifro PU. 

![](https://raw.githubusercontent.com/Roky994/Vojf/dev/public/img/lokacijski1.png)

2. V orodni vrstici zgoraj desno lahko izberete željeni prikaz oz. prehajate med tremi vizualizacijami: lokacijski graf, kategorizirani graf ter kategorizirani graf 2. 

3. Pod orodno vrstico lahko najdete tudi dodatne filtre (četrtletje, leto in velikost transakcije), ki jih lahko nastavite na poljubne vrednosti za bolj specifično iskanje. Vsi subjekti so uvrščeni v eno izmed osemnjast barvno kodiranih kategorij, ki so navedene na levi strani prikaza. Vsak javnofinančni uporabnik je tako na vizualizaciji prikazan glede na naslov/geografske koordinate ter kategorijo v katero spada.

4. Aplikacija vam bo tako izrisala vizualizacijo, ki bo pokazala povezave in vozlišča povezana z izbranim subjektom in glede na dodatna filtriranja. Na levi strani prikaza so v zavihkih podani osnovni podatki o izbranem subjektu (kategorizacija, matična in davčno številka), seznam vseh transakcij subjekta (prilivi so obarvani zeleno in odlivi rdečo) ter kategorije s katerimi ima subjekt interakcije. 

![](https://raw.githubusercontent.com/Roky994/Vojf/dev/public/img/lokacijski2.png)

***

Uporaba »Kategoriziranega grafa«

![](https://raw.githubusercontent.com/Roky994/Vojf/dev/public/img/kategoriziran.png)

Pri kategoriziranem grafu je implementiran drugačen sistem filtriranja. Subjekti, ki presegajo mejo 500 000 EUR so izvzeti iz agregirane vsote transakcij kategorije kateri pripadajo in so na grafu in izpisku transakcij prikazani individualno, medtem ko postavka kategorije predstavlja vsoto vseh pripadajočih subjektov katerih vsota transakcij ne presega 500 000 EUR.

***

Uporaba »Kategoriziranega grafa 2«

![](https://raw.githubusercontent.com/Roky994/Vojf/dev/public/img/kategoriziran2.png)