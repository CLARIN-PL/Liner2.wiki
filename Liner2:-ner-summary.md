# Liner2: ner-summary
Branch: https://github.com/CLARIN-PL/Liner2/tree/feature/ner-summary

Command:
```
./liner2-cli ner-summary \
    -i ccl \
    -f stuff/texts/wikipedia-mickiewicz-top8-polem.xml \
    -A "^nam"
```
Sample document: https://github.com/CLARIN-PL/Liner2/blob/feature/ner-summary/stuff/texts/wikipedia-mickiewicz-top8-polem.xml

Output:
```
16	nam_adj	polski
4	nam_adj	francuski
4	nam_adj	polscy
3	nam_adj	europejski
3	nam_adj	boski
2	nam_adj	francuscy
2	nam_adj	rosyjscy
2	nam_adj	europejscy
2	nam_adj	rosyjski
4	nam_fac	Muzeum Adama Mickiewicza
49	nam_liv	Mickiewicz
18	nam_liv	Adam Mickiewicza
6	nam_liv	Adam Mickiewicz
4	nam_liv	Słowacki
4	nam_liv	Tadeusz
3	nam_liv	La Fontaine’a
3	nam_liv	Byron
3	nam_liv	Pan Tadeusza
3	nam_liv	Dziadowie
3	nam_liv	Goethe
3	nam_pro	La Tribune des Peuples
17	nam_loc	Paryż
10	nam_loc	Polska
9	nam_loc	Rosja
8	nam_loc	Nowogródek
6	nam_loc	Wilno
4	nam_loc	III
4	nam_loc	Europa
4	nam_loc	Stambuł
3	nam_loc	Włochy
3	nam_loc	Niemcy
2	nam_org	Romantyczność
2	nam_org	Towarzystwo Filomatyczne
2	nam_org	Muzeum
2	nam_eve	Wiosna Ludów
```