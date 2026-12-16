---
title: TOR1 in igre
---

**Slovenščina** · [English](cgt4tcs.md)

<style>
.md-content__inner.md-typeset,
.md-content__inner.md-typeset :not(code, code *, pre, pre *, mjx-container, mjx-container *) {
    font-family: "Inter Tight", sans-serif !important;
}
.md-sidebar--secondary {
  display: block !important;
}
</style>

## Modul 1: Nekatere kombinatorične igre na particijah

**Teoretično računalništvo I**

**FAMNIT, Univerza na Primorskem**

**Jesen 2026**

**prof. Eric Gottlieb**[^1]

[^1]: Ti učni moduli so bili razviti s podporo Fulbrightove štipendije za ameriške znanstvenike. Avtor se zahvaljuje ameriškemu zunanjemu ministrstvu, ki sponzorira program Fulbright, gostiteljski ustanovi Univerzi na Primorskem in domači ustanovi Rhodes College.

V tem semestru bomo s teorijo kombinatoričnih iger ponazorili teme, ki jih bomo obravnavali pri predmetu. Namen je, da boste videli, kako matematiki v svojem raziskovalnem delu uporabljajo pojme, ki jih preučujemo. Začeli bomo z nekaj preprostimi kombinatoričnimi igrami. Cilj tega modula je, da se s kombinatoričnimi igrami seznanite na intuitiven način. Omenili bomo tudi nekaj strokovnih izrazov, ki bodo natančneje opredeljeni v poznejših modulih, kjer bomo raziskovali nekatere teoretične vidike kombinatoričnih iger. Začnimo!

---

### Odštevanje: »preprosta« kombinatorična igra

Predpostavimo, da imate kupček s 30 žetoni. Prijatelja Peter in Nina izmenično odstranjujeta 1, 2 ali 3 žetone s kupčka. Nina začne. Zmaga igralec, ki zadnji vzame žeton. Ali ima kateri od igralcev zmagovalno strategijo? Če jo ima, kateri in kako naj igra?

Pri toliko žetonih je težko videti, kaj se dogaja. Poglejmo, ali lahko ugotovimo, kaj se dogaja pri manjšem številu žetonov. Če je žeton en sam, Nina zmaga, če ga vzame. Pravzaprav *mora* zmagati, saj je to njena edina možna poteza. Če sta žetona dva, lahko Nina vzame enega ali oba. Če vzame le enega, potem Peter lahko (in mora) zmaga tako, da vzame zadnjega. Če pa vzame oba, zmaga Nina. Očitno naj Nina vzame oba žetona. Podobno naj pri treh žetonih Nina vzame vse tri, saj lahko Peter zmaga tako, da vzame preostale žetone, če Nina vzame enega ali dva.

To ponazarja pomembno razliko: ko rečemo, da ima Nina pri dveh žetonih na mizi zmagovalno strategijo, to ne pomeni, da zmaga ne glede na svoje poteze. Pomeni, da ima Nina pot do zmage ne glede na Peterjeve poteze. Zato bomo pri analizi vedno predpostavljali popolno (tj. brezhibno) igro obeh igralcev.

Poglejmo, kaj se zgodi pri štirih žetonih. Če Nina vzame enega, lahko Peter zmaga tako, da vzame tri. Če vzame dva, Peter zmaga tako, da vzame dva. Če vzame tri, Peter zmaga tako, da vzame enega. Z drugimi besedami: ne glede na Ninino potezo ima Peter zmagovalni odgovor. Peter ima torej pri štirih žetonih zmagovalno strategijo.

Dobro; naša analiza pokaže, da ima Nina zmagovalno strategijo pri enem, dveh ali treh žetonih, Peter pa lahko vsili zmago pri štirih žetonih.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **zmagovalec** | N | N | N | P |  |  |  |  |  |  |  |  |  |

Pri petih žetonih postanejo stvari nekoliko zapletenejše. Jasno je, da Nina ne sme odstraniti treh žetonov, saj lahko Peter potem zmaga z odvzemom dveh. Prav tako ne sme vzeti dveh žetonov, saj lahko Peter potem zmaga z odvzemom treh. Kaj pa, če vzame en žeton? V tem primeru se Peter znajde v popolnoma enakem položaju kot Nina pri štirih žetonih — nima zmagovalne poteze. Z drugimi besedami: Nina je Petra pustila v izgubljenem položaju, zato ima zmagovalno strategijo!

Zdaj ste na vrsti vi.

**Vaja 1.** V skupini dopolnite spodnjo tabelo tako, da za dano število žetonov navedete igralca, ki ima zmagovalno strategijo.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **zmagovalec** | N | N | N | P | N |  |  |  |  |  |  |  |  |

**Vaja 2.** Če niste naredili napake, bo za vaš odgovor pri Vaji 1 veljalo očitno pravilo. Ali se lahko domislite načina, kako dokazati, da pravilo velja za poljubno pozitivno število žetonov? Kaj vam pravilo pove o tem, kdo ima zmagovalno strategijo pri 30 žetonih?

Pri tej igri je vredno opaziti nekaj stvari:

1. Število 30 ni nič posebnega; lahko bi začeli s poljubnim naravnim številom žetonov.
2. Pravila bi lahko spremenili tako, da bi igralca smela odstraniti na primer 2 ali 5 žetonov. Lahko pa bi odstranjevala 1, 3, 4 ali 6 žetonov. Z drugimi besedami: števila 1, 2 in 3 niso nič posebnega; za dovoljene poteze bi lahko izbrali poljubno množico pozitivnih celih števil. Če želimo takšne igre zapisati jedrnato, lahko za tri omenjene igre uporabimo oznake $S_{\{1, 2, 3\}}$, $S_{\{2,5\}}$ in $S_{\{1, 3, 4, 6\}}$.
3. Predpostavili smo, da oba igralca smeta izvesti enake poteze. Takšne igre imenujemo *nepristranske*. Nasprotno pa igre, v katerih imata igralca na voljo različne poteze, imenujemo *partizanske*. Lahko bi na primer določili, da Peter lahko odstrani 1, 2 ali 3 žetone, Nina pa 2 ali 5 žetonov. Takšno igro bi lahko označili z $S_{\{2,5\}, \{1, 2, 3\}}$. Pri tem predmetu se bomo osredotočali predvsem na nepristranske igre, vendar bomo občasno obravnavali tudi partizanske.
4. Pravila bi lahko spremenili tudi tako, da bi zadnji igralec, ki vzame žeton, izgubil. Prvotni dogovor imenujemo *normalna igra*, drugega pa *igra misère*. Preučujemo oba dogovora, vendar ima normalna igra, kot bomo videli, lepše teoretične lastnosti. Pri predmetu se bomo osredotočali predvsem na normalno igro, vendar bomo občasno zašli tudi na področje igre misère.
5. Pri **Odštevanju** se igralca ne moreta izenačiti in igra ne more trajati v nedogled, kot bi se lahko, če bi smela poleg odstranjevanja žetone tudi dodajati na kupček. Igre, pri katerih je zagotovljeno, da se igra iz poljubnega položaja konča po končnem številu korakov, imenujemo *kratke*. Pri tem predmetu se bomo ukvarjali izključno s kratkimi igrami.
6. Pri **Odštevanju** smo videli, da ima vedno eden od igralcev zmagovalno strategijo. To bo veljalo za vse igre, ki jih bomo obravnavali pri tem predmetu.
7. Pri **Odštevanju** igra traja, dokler ne zmanjka žetonov. Položaj, iz katerega ni možna nobena poteza, imenujemo *končni položaj*. Pri normalni igri Peter samodejno zmaga v vsakem končnem položaju.

**Vaja 3.** Dopolnite spodnjo tabelo za $S_{\{2,5\}}$.

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |--- |
| **zmagovalec** |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

Kot smo videli, je lahko precej zapleteno slediti temu, kateri igralec ima zmagovalno strategijo. Razlog je, da Nina začne kot naslednja igralka, po njeni potezi pa Peter postane naslednji igralec in Nina prejšnja igralka. Analiza je preprostejša, če o položaju govorimo kot o položaju, ki ga lahko dobi *naslednji* ali *prejšnji* igralec, namesto da ga pripisujemo določeni osebi. Položaj, ki ga lahko dobi naslednji (oziroma prejšnji) igralec, imenujemo $\mathcal{N}$- (oziroma $\mathcal{P}$-) položaj.

Ta razdelek zaključimo s pomembnim opažanjem, ki je uporabno pri analizi **Odštevanja** ali katerekoli druge kratke nepristranske kombinatorične igre.

> **Opažanje 1.** $\mathcal{N}$-položaji so natanko tisti, iz katerih obstaja poteza v $\mathcal{P}$-položaj. $\mathcal{P}$-položaji pa so natanko tisti, iz katerih ne obstaja poteza v $\mathcal{P}$-položaj.

---

### Nim

V igri **Nim** začnemo z več kupčki žetonov. Igralca izmenično izbereta enega od kupčkov in z njega odstranita poljubno pozitivno število žetonov. Položaj s $k$ kupčki, pri katerem $j$-ti kupček vsebuje $n_j$ žetonov, označimo z $n_1/\ldots/n_k$.

**Nim** ima ključno vlogo pri analizi kratkih nepristranskih iger. O tej pomembni igri bomo povedali več pozneje; za zdaj jo bomo uporabili za vajo naših na novo pridobljenih veščin iz teorije kombinatoričnih iger.

**Vaja 4.** Kateri igralec ima zmagovalno strategijo v igri **Nim** v naslednjih položajih?

1. Noben kupček, noben žeton
2. En kupček z $n$ žetoni, kjer je $n$ pozitivno celo število.
3. $1/2$
4. $1/2/3$
5. $n/n$, kjer je $n$ pozitivno celo število.
6. $m/n$, kjer sta $m$ in $n$ različni pozitivni celi števili.
7. $1/3/5/7$ je klasični začetni položaj. Če ne poznate strategije igre **Nim**, je težko vedeti, ali gre za $\mathcal{P}$- ali $\mathcal{N}$-položaj, vendar je dobro, da o njem razmislite, da boste dobili občutek, kako zahtevno je to vprašanje.

---

### Particije in Youngovi diagrami

V zadnjih letih smo[^2] preučevali različne kombinatorične igre na particijah celih števil. Pri tem predmetu boste spoznali nekatere od teh iger in načine, kako se pri njihovem preučevanju uporabljajo nekatere teme tega predmeta. Preden lahko igre opišemo, se moramo pogovoriti o particijah in Youngovih diagramih.

[^2]: »Mi« se tu nanaša na prof. Erica Gottlieba, Matjaža Krnca in Petra Muršiča ter na več študentskih sodelavcev z Univerze na Primorskem in Rhodes Collegea.

*Particija celega števila* (ali preprosto *particija*) nenegativnega celega števila $n$ je zapis števila $n$ kot vsote pozitivnih celih števil, pri čemer vrstni red sumandov ni pomemben. Sumande imenujemo *deli* particije. Tu so vse particije prvih šestih nenegativnih celih števil:

| 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
|  | 1 | 2 | 3 | 4 | 5 |
|  |  | 1+1 | 2+1 | 3+1 | 4+1 |
|  |  |  | 1+1+1 | 2+2 | 3+2 |
|  |  |  |  | 2+1+1 | 3+1+1 |
|  |  |  |  | 1+1+1+1 | 2+2+1 |
|  |  |  |  |  | 2+1+1+1 |
|  |  |  |  |  | 1+1+1+1+1 |

Ker particij ne razlikujemo glede na vrstni red delov, jih lahko uredimo, kakor želimo. Uporabili bomo kanonično obliko, v kateri so deli zapisani v nenaraščajočem vrstnem redu, kot je prikazano zgoraj. Z $p(n)$ označimo število particij pozitivnega celega števila $n$. Torej


$$p(1) = 1 \quad p(2) = 2 \quad p(3) = 3 \quad p(4) = 5 \quad p(5) = 7$$


Particija števila 0 je ena sama, namreč prazna vsota, zato je $p(0) = 1$.

**Vaja 5.** Izračunajte $p(6)$, $p(7)$ in $p(8)$.

Zgornji zapis je nekoliko neroden. Da bi bil jedrnatejši, bomo vsak znak $+$ v particiji zamenjali z vejico in rezultat zapisali v oglatih oklepajih. Če je torej $n = \lambda_1 + \cdots + \lambda_r$ particija, bomo zapisali $\lambda = [\lambda_1, \ldots, \lambda_r]$. Število $n$ imenujemo *velikost* particije $\lambda$ in pišemo $\lambda \vdash n$. Particijo $5 + 4 + 4 + 1 + 1 + 1$ velikosti 16 bi na primer zapisali kot $[5,4,4,1,1,1]$. Če želimo biti še jedrnatejši, lahko isto particijo z eksponentnim zapisom zapišemo kot $[5,4^2,1^3]$. Edino particijo števila nič označimo z $[\ ]$.

Tudi s poenostavljenim zapisom si je particije težko predstavljati. Zato uvedemo *Youngove diagrame*: to so levo poravnane razporeditve kvadratkov, pri katerih je število kvadratkov v $j$-ti vrstici od zgoraj enako $j$-temu delu particije. Youngov diagram zgoraj omenjene particije je na primer prikazan na Sliki 1. Izraza »particija« in »Youngov diagram« bomo uporabljali izmenično, množico vseh particij pa bomo označili z $\mathbb{Y}$.

*Slika 1: Youngova diagrama particije $[5,4^2,1^3]$ in njej konjugirane particije $[6,3^3,1]$.*

Iz Youngovega diagrama $\lambda$ s $k$ vrsticami lahko sestavimo nov Youngov diagram $\lambda'$ s $k$ stolpci, pri katerem je število kvadratkov v $j$-tem stolpcu diagrama $\lambda'$ enako številu kvadratkov v $j$-ti vrstici diagrama $\lambda$ za vsak $j \in \{1, 2, \ldots, k\}$. Za $\lambda'$ pravimo, da je *konjugirana* particija $\lambda$. Particija je *samokonjugirana*, če velja $\lambda' = \lambda$. Bralec lahko preveri, da je $(\lambda')' = \lambda$. Slika 1 prikazuje konjugirano particijo $[5,4^2,1^3]$.

Čeprav veliko kombinatoričnih objektov štejemo z ličnimi formulami, to ne velja za particije. Obstajajo pa zelo lepe povezave med različnimi razredi particij. Število particij števila $n$ na lihe dele je na primer enako številu particij števila $n$ na različne dele. Lastnosti množice particij so preučevali številni znameniti matematiki, med njimi Hardy in Ramanujan, Euler, Rademacher, Sylvester, MacMahon, Dyson in Ono.

---

### LCTR

Oglejmo si kombinatorično igro **LCTR** na $\mathbb{Y}$, v kateri igralca izmenično odstranjujeta bodisi skrajno levi stolpec bodisi zgornjo vrstico dane particije $\lambda$, dokler ne dosežeta prazne particije (ki je končni položaj). Študentka Univerze na Primorskem Jelena Ilić je igro **LCTR** preučevala v okviru svojega diplomskega projekta.

**Vaja 6.** Kateri igralec ima v **LCTR** zmagovalno strategijo pri naslednjih particijah?

1. $[\ ]$
2. $[1]$
3. $[c]$, kjer je $c$ pozitivno celo število. Particijo te oblike imenujemo *vrstica*.
4. $[1^r]$, kjer je $r$ pozitivno celo število. Particijo te oblike imenujemo *stolpec*.
5. $[c, 1^{r-1}]$, kjer sta $c$ in $r$ pozitivni celi števili. Particijo te oblike imenujemo *kavelj*.
6. $[c^r]$, kjer sta $c$ in $r$ pozitivni celi števili. Particijo te oblike imenujemo *pravokotnik*.
7. $[k, k-1, \ldots, 2, 1]$, kjer je $k$ pozitivno celo število. Particijo te oblike imenujemo *stopnišče*.
8. $[5,4^2,1^3]$

**Vaja 7.** Pokažite, da je v **LCTR** particija $\lambda$ v $\mathcal{P}$ natanko tedaj, ko je v $\mathcal{P}$ tudi $\lambda'$.

Za igro z lastnostjo, omenjeno v Vaji 7, pravimo, da je *konjugatno invariantna*.

---

### CRIM

V igri **LCTR** smemo odstraniti le skrajno levi stolpec ali zgornjo vrstico Youngovega diagrama. Kaj pa, če lahko igralca odstranita poljubno vrstico ali stolpec, pri čemer velja, da se preostali deli Youngovega diagrama združijo, če odstranjena vrstica ali stolpec ni niti prvi niti zadnji? To igro imenujemo **CRIM** oziroma *column-row impartial merge*; glejte Sliko 2.

*Slika 2: Dovoljene poteze v igri CRIM iz $[5,4^2,1^3]$.*

**Vaja 8.** Kateri igralec ima v **CRIM** zmagovalno strategijo pri naslednjih particijah?

1. $[\ ]$
2. $[1]$
3. $[c]$
4. $[1^r]$
5. $[c, 1^{r-1}]$
6. $[c^r]$
7. $[k, k-1, \ldots, 2, 1]$
8. $[5,4^2,1^3]$

**Vaja 9.** Ali je **CRIM** konjugatno invariantna? Zakaj oziroma zakaj ne?

---

### Vogali

Kvadratek Youngovega diagrama imenujemo *vogal*, če pod njim ali desno od njega ni nobenega kvadratka. V igri **Vogali** igralca izmenično odstranjujeta neprazno podmnožico vogalov particije; glejte Sliko 3.

*Slika 3: Vogali particije $[5,4^2,1^3]$ so osenčeni. Poteze ustrezajo odstranitvi neprazne podmnožice vogalov.*

**Vaja 10.** Kateri igralec ima v **Vogalih** zmagovalno strategijo pri naslednjih particijah?

1. $[\ ]$
2. $[1]$
3. $[c]$
4. $[1^r]$
5. $[c, 1^{r-1}]$
6. $[c^r]$
7. $[k, k-1, \ldots, 2, 1]$
8. $[5,4^2,1^3]$

**Vaja 11.** Ali je igra **Vogali** konjugatno invariantna? Zakaj oziroma zakaj ne?

## Modul 2

V prejšnjem modulu ste spoznali nekatere preproste kombinatorične igre. V tem modulu bomo videli, kako se lahko nekatere tehnike dokazovanja, ki jih bomo preučevali, uporabijo za dokazovanje izrekov o teh igrah. Kot bomo videli, je indukcija v tem kontekstu še posebej močna, tako kot povsod v kombinatoriki.

Ko igrate igro, je koristno vedeti, katere so $\mathcal{P}$-pozicije, saj so to tiste, ki jih želite prepustiti nasprotniku. Če jih poznate, lahko raziščete, ali katera od vaših potez vodi do takšne pozicije. Ne pozabite, da so $\mathcal{N}$-pozicije natanko tiste, pri katerih obstaja poteza v $\mathcal{P}$-pozicijo, medtem ko so $\mathcal{P}$-pozicije tiste brez takšne poteze; to boste uporabili v spodnjih nalogah.

Pri nekaterih igrah ni pretežko okarakterizirati izgubljenih pozicij. Na primer, pri igri $S_{\{1, 2, 3\}}$ smo videli močne dokaze (vendar še ne formalnega dokaza -- ostanite z nami), da so izgubljene pozicije natanko tiste kopice, pri katerih je število žetonov deljivo s štiri. Za Nim in LCTR je takšna karakterizacija mogoča, a nekoliko bolj zapletena. Kljub temu je mogoče brez prevelikega truda priti do nekaterih bolj omejenih rezultatov.

### Izgubljene pozicije v $S_{\{1, 2, 3\}}$

Spomnimo se, da pri igri $S_{\{1, 2, 3\}}$ igralca izmenično jemljeta 1, 2 ali 3 žetone iz ene kopice. Sedaj imate orodja za dokaz naše domneve, da so izgubljene pozicije v normalni igri $S_{\{1, 2, 3\}}$ natanko tiste, pri katerih je število žetonov v kopici večkratnik števila štiri.

**Naloga 1:** Z indukcijo dokažite, da je pozicija v normalni igri $S_{\{1, 2, 3\}}$ izgubljena natanko tedaj, ko je število žetonov v kopici večkratnik števila štiri.

### Nekaj rezultatov za Nim

Spomnimo se, da je pri Nimu pozitivno število kopic žetonov. Igralca izmenično izbirata kopico in iz nje vzameta pozitivno število žetonov. Začeli bomo z nekaj preprostimi rezultati za normalno igro Nim. Te lahko ugotovimo z neposrednim dokazom.

**Naloga 2:** Naj bo $n \in \mathbb Z_{>0}$. Dokažite, da je v normalni igri Nim, $n$ v $\mathcal{N}$.

**Naloga 3:** Naj bo $n \in \mathbb Z_{>0}$. Navedite in dokažite potreben in zadosten pogoj, da je $1/n$ v $\mathcal{P}$ v normalni igri Nim.

**Naloga 4:** Dokažite, da je v normalni igri Nim, $2/2$ v $\mathcal{P}$.

**Naloga 5:** Naj bo $n \in \mathbb Z_{>0}$. Navedite in dokažite potreben in zadosten pogoj, da je $2/n$ v $\mathcal{P}$ v normalni igri Nim.

Nato obravnavamo nekaj problemov, ki zahtevajo uporabo indukcije.

**Naloga 6:** Navedite domnevo, ki karakterizira dvokopične pozicije v normalni igri Nim, ki so v $\mathcal{P}$.

**Naloga 7:** Uporabite indukcijo, da dokažete svojo domnevo iz Naloge 6.

**Naloga 8:** Navedite domnevo za normalno igro Nim, ki podaja zadosten pogoj, da je pozicija s sodim številom kopic v $\mathcal{P}$.

**Naloga 9:** Uporabite indukcijo, da dokažete svojo domnevo iz Naloge 8.

**Naloga 10:** Ali je pogoj v vaši domnevi iz Naloge 8 tudi potreben za pripadnost $\mathcal{P}$? Pojasnite.

### Nekaj rezultatov za LCTR

Spomnimo se, da je LCTR igra na particijah, pri kateri igralca izmenično odstranjujeta bodisi skrajni levi stolpec bodisi zgornjo vrstico ustreznega Youngovega diagrama. Obravnavali bomo nekaj rezultatov, ki jih je mogoče neposredno dokazati, vendar najprej potrebujemo nekaj terminologije.

*Vrstica* je particija oblike $[c]$, kjer je $c \in \mathbb Z_{>0}$. *Stolpec* je particija oblike $[1^r]$, kjer je $r \in \mathbb Z_{>0}$. *Kljuka* (hook) je particija oblike $[c, 1^{r-1}]$, kjer sta $c \in \mathbb Z_{>0}$ in $r \in \mathbb Z_{>0}$. Opazite, da če je $r=1$, potem je $[c, 1^{r-1}]$ vrstica in če je $c = 1$, potem je $[c, 1^{r-1}]$ stolpec. Pravimo, da je kljuka $[c, 1^{r-1}]$ *nedegenerirana*, če je $c>1$ in $r>1$.

**Naloga 11:** Oblikujte in dokažite rezultate o $\mathcal{P}/\mathcal{N}$-statusu v normalni igri LCTR za vrstice, stolpce in nedegenerirane kljuke.

Nato bomo raziskali nekaj primerov v LCTR, kjer je indukcija v pomoč. *Pravokotnik* je particija oblike $[c^r]$, kjer sta $c \in \mathbb Z_{>0}$ in $r \in \mathbb Z_{>0}$. *Stopnišče* (staircase) je particija oblike $[n, n-1, \ldots, 2, 1]$, kjer je $n \in \mathbb Z_{>0}$.

**Naloga 12:** Oblikujte in dokažite karakterizacije $\mathcal{P}/\mathcal{N}$-statusa pravokotnikov in stopnišč v normalni igri LCTR.

**Naloga 13:** Oblikujte in dokažite karakterizacijo $\mathcal{P}/\mathcal{N}$-statusa particij z dvema deloma v normalni igri LCTR.

Naslednji dve nalogi (in morda tudi prejšnje) bosta lažji z nekaj primeri pred vami. Z veseljem bom delil z vami nekaj kode za Mathematico ali pa vam zagnal primere, da ustvarite nekaj podatkov. Na UP bi morali imeti dostop do Mathematice.

**Naloga 14:** Oblikujte in dokažite rezultat o $\mathcal{P}/\mathcal{N}$-statusu samokonjugiranih particij v normalni igri LCTR.

**Naloga 15:** Posplošite svoj rezultat, ali pa del rezultata, iz Naloge 14 na particije, ki niso samokonjugirane.

### Nekaj rezultatov za CRIM

Spomnimo se, da pri igri CRIM igralca izmenično odstranjujeta eno vrstico ali stolpec iz Youngovega diagrama particije. Če vrstica ali stolpec ni ne prvi ne zadnji, se preostala dela Youngovega diagrama združita. Začnemo z rezultatom za normalno igro CRIM, ki ga lahko neposredno dokažemo.

**Naloga 16:** Navedite in dokažite karakterizacijo za $\mathcal{P}/\mathcal{N}$-status vrstic in stolpcev v normalni igri CRIM.

Preostali rezultati zahtevajo indukcijo.

**Naloga 17:** Navedite in dokažite karakterizacijo za $\mathcal{P}/\mathcal{N}$-status pravokotnikov v normalni igri CRIM.

**Naloga 18:** Navedite in dokažite karakterizacijo za $\mathcal{P}/\mathcal{N}$-status nedegeneriranih kljuk v normalni igri CRIM.

**Naloga 19:** Oblikujte domnevo za $\mathcal{P}/\mathcal{N}$-status stopnišč v normalni igri CRIM.

### Nekaj rezultatov za Vogale

Spomnimo se, da pri igri Vogali igralca izmenično odstranjujeta neprazne množice vogalov iz Youngovega diagrama particije.

**Naloga 20:** Uporabite podatke za oblikovanje domneve, ki karakterizira $\mathcal{P}/\mathcal{N}$-status dvovrstičnih particij v normalni igri Vogali.

**Naloga 21:** Uporabite indukcijo, da dokažete svojo domnevo iz Naloge 20.

**Naloga 22:** Uporabite podatke za oblikovanje domneve, ki karakterizira $\mathcal{P}/\mathcal{N}$-status kljuk v normalni igri Vogali.

**Naloga 23:** Uporabite indukcijo, da dokažete svojo domnevo iz Naloge 22.

### Zaključek
Videli smo, da se lahko različne tehnike dokazovanja uporabijo za boljše razumevanje, kako igrati kombinatorične igre in zmagati. To je le vrh ledene gore, saj obstaja še veliko drugih kombinatoričnih iger in dodatnih tehnik dokazovanja, ki se uporabljajo pri njihovem preučevanju.

## Modul 3: Množice, relacije in kombinatorične igre

V tem modulu si bomo ogledali nekaj primerov, ki ponazarjajo, kako se relacije uporabljajo v kontekstu kombinatoričnih iger.

### Particije, kartezični produkti in ekvivalenca

Celoštevilske particije so pomembne na številnih področjih matematike, vključno s kombinatoriko, teorijo upodobitev, teorijo števil in matematično fiziko. Predhodno smo particijo nenegativnega celega števila $n$ definirali kot način zapisa števila $n$ kot vsote pozitivnih celih števil brez upoštevanja vrstnega reda. Vendar pa je nekoliko neučinkovito pisati npr. $3 + 1 + 5 + 1 + 3 + 3$; lepo bi bilo, če bi imeli bolj jedrnat način za predstavitev $\lambda$.

Kartezični produkti ponujajo en način za to; našo particijo lahko kodiramo s pomočjo $6$-terice $(3,1,5,1,3,3)$. Vsako particijo lahko predstavimo kot $k$-terico pozitivnih celih števil za nek $k$.

**Naloga 1:** Predstavite naslednje particije kot $k$-terice za neko nenegativno celo število $k$.

$$1 + 2 + 3, \quad 3 + 1 + 2, \quad 1 + 1 + 1 + 1 + 1 + 1, \quad 6, \quad \text{Edina particija števila } 0$$

Želeli bi opisati množico $\mathbb Y$ celoštevilskih particij kot množico.

**Naloga 2:** Opišite množico particij s $k$ deli z uporabo množično-teoretičnih operacij, ki smo jih obravnavali pri predavanjih. Namig: za množico $S$ naj bo $S^k = \underbrace{S \times \cdots \times S}_{k\text{-krat}}$.

**Naloga 3:** Opišite množico vseh particij z uporabo množično-teoretičnih operacij, ki smo jih obravnavali pri predavanjih.

Doslej se še nismo dotaknili tistega dela definicije particij, ki pravi »brez upoštevanja vrstnega reda«; to bomo storili zdaj. V Nalogi 1 ste morali tako $1 + 2 + 3$ kot $3 + 1 + 2$ predstaviti kot $k$-terici. Seveda ti predstavljata isto particijo, saj imata enake dele, le v različnem vrstnem redu.

**Naloga 4:** Definirajte ekvivalenčno relacijo na množici $k$-teric pozitivnih celih števil, v kateri sta $(1,2,3)$ in $(3,1,2)$ med seboj ekvivalentni, nista pa ekvivalentni npr. $(1,4,1)$.

**Naloga 5:** Zapišite ekvivalenčna razreda elementov $(1,2,3)$ in $(1,4,1)$ pri ekvivalenčni relaciji, definirani v Nalogi 4.

Za predstavitev celotnega ekvivalenčnega razreda lahko uporabimo kateri koli njegov element. Pogosto iščemo dosleden način izbire elementa, ki predstavlja ekvivalenčni razred. Takemu elementu pravimo *kanonični predstavnik*. Zahtevamo, da izbrana konvencija zagotavlja, da ima vsak ekvivalenčni razred enoličnega kanoničnega predstavnika.

Na primer, pri predstavitvi racionalnega števila pogosto uporabimo razmerje celih števil, v katerem števec in imenovalec nimata skupnega prafaktorja, imenovalec pa je pozitiven. Po tej konvenciji je $-1/2$ kanonični predstavnik svojega ekvivalenčnega razreda, ki vključuje tudi $2/-4, -3/6, -93/186$ in tako naprej.

Kot smo obravnavali v Modulu 1, dele particije običajno zapišemo v nenaraščajočem vrstnem redu.

**Naloga 6:** Kateri so kanonični predstavniki ekvivalenčnih razredov, obravnavanih v Nalogi 5?

**Naloga 7:** Pojasnite, zakaj ima vsak ekvivalenčni razred, določen z ekvivalenčno relacijo iz Naloge 4, enoličnega kanoničnega predstavnika.

### Množica pozicij

Vsaka kombinatorična igra vključuje množico pozicij $X$. Na primer, množica pozicij igre $S_{\{1, 2, 3\}}$ je $\mathbb Z_{\geq 0}$.

**Naloga 8:** Opišite množico pozicij igre $S_{\{2, 5\}}$.

**Naloga 9:** Opišite množico pozicij igre Nim z uporabo množično-teoretičnih operacij, ki smo jih obravnavali pri predavanjih.

**Naloga 10:** Opišite množico pozicij igre LCTR.

**Naloga 11:** Opišite množico pozicij igre CRIM.

**Naloga 12:** Opišite množico pozicij igre Corners.

### Relacija potez

Vsaka kombinatorična igra ima tudi množico potez, ki jih igralca smeta narediti. Relacije zagotavljajo matematični okvir za opis teh potez. Za igro z množico pozicij $S$ definiramo *relacijo potez* $\to$ kot množico

$$\{(x, y) \in S^2 : \text{obstaja poteza iz } x \text{ v } y\}$$

in pišemo $x \to y$, da označimo $(x, y) \in \to$. Na primer, v igri $S_{\{1,2,3\}}$ je relacija potez

$$\{(x, y) \in \mathbb Z_{\geq 0}^2 : 1 \leq x-y \leq 3\}.$$

**Naloga 13:** Kakšna je relacija potez za igro $S_{\{2, 5\}}$?

**Naloga 14:** Navedite primer dveh elementov, ki pripadata relaciji potez za igro Nim, in dveh elementov, ki ji ne pripadata.

**Naloga 15:** Navedite primer dveh elementov, ki pripadata relaciji potez za igro LCTR, in dveh elementov, ki ji ne pripadata.

**Naloga 16:** Navedite primer dveh elementov, ki pripadata relaciji potez za igro CRIM, in dveh elementov, ki ji ne pripadata.

**Naloga 17:** Navedite primer dveh elementov, ki pripadata relaciji potez za igro Corners, in dveh elementov, ki ji ne pripadata.

**Naloga 18:** Kaj v igri z relacijo potez $\to$ predstavlja kompozitum $\to^2 = \to \circ \to$? Posplošite.

**Naloga 19:** Kaj v igri z relacijo potez $\to$ predstavlja inverz $\to^{-1}$?

### Zaključek

Videli smo, da lahko množice in relacije uporabimo za opis particij ter pozicij in potez v kateri koli kombinatorični igri. V prihodnjih modulih bodite pozorni na dodatne uporabe teh pojmov pri kombinatoričnih igrah, ki jih preučujemo.


## Modul 4

V tem modulu si bomo ogledali nekaj primerov, ki ponazarjajo, kako se funkcije uporabljajo v kontekstu kombinatoričnih iger.

### Funkcija $\mathcal P/\mathcal N$

Prej smo videli, da je v vsaki kombinatorični igri $G$ v normalni obliki vsaka pozicija bodisi zmagovalna ($\mathcal N$) bodisi izgubljena ($\mathcal P$). Z drugimi besedami, če je $S$ množica pozicij igre $G$, potem obstaja funkcija $f_G: S \to \{ \mathcal N, \mathcal P \}$, tako da za $s \in S$ velja $f(s) = \mathcal N$, če ima naslednji igralec zmagovalno strategijo v poziciji $s$, medtem ko velja $f(s) = \mathcal P$, če ima prejšnji igralec zmagovalno strategijo v poziciji $s$.

Spomnimo se, da za dve poziciji $s$ in $t$ igre $G$ pišemo $s \to t$, če obstaja poteza iz $s$ v $t$. Spomnimo se tudi, da lahko $f_G$ rekurzivno definiramo kot

$$f_G(s) = \begin{cases} 
\mathcal N & \text{če obstaja } t \in S, \text{ da velja } s \to t \text{ in } f_G(t) = \mathcal P \\
\mathcal P & \text{sicer}   
\end{cases}.$$

Iz definicije sledi, da če je $s$ končna pozicija, potem velja $f_G(s) = \mathcal P$.

**Naloga 1:** Za katere izmed naslednjih iger je funkcija $f_G$ injektivna? Surjektivna? Bijektivna?

  1. $S_{\{1, 2, 3\}}$
  2. $S_{\{2, 5\}}$
  3. Nim z enim kupom
  4. Nim z dvema kupoma
  5. Nim
  6. LCTR
  7. CRIM
  8. Corners

### Sprague-Grundyjeva funkcija

Sprague-Grundyjeva funkcija posplošuje funkcijo $f_G$. Preden jo lahko definiramo, moramo definirati drugo funkcijo, imenovano $\operatorname{mex}: \mathcal P(\mathbb Z_{\geq 0}) \setminus \{\mathbb Z_{\geq 0}\} \to \mathbb Z_{\geq 0}$, ki jo definiramo s predpisom $\operatorname{mex}(A) = \min \{ n \in \mathbb Z_{\geq 0} : n \mathcal \notin A \}$.

**Naloga 2:** Izračunajte naslednje vrednosti.

  1. $\operatorname{mex}\{0, 1, 5 \}$
  2. $\operatorname{mex}\{ 3, 6, 7 \}$
  3. $\operatorname{mex}\{ \ \}$
  4. $\operatorname{mex}\{ 0, 2, 4 \}$

**Naloga 3:** Ali je funkcija $\operatorname{mex}$ injektivna? Surjektivna? Bijektivna?

Sedaj lahko definiramo Grundyjevo funkcijo. Naj bo $G$ kombinatorična igra v normalni obliki in naj bo $S$ njena množica pozicij. Grundyjevo funkcijo $\mathcal G_G: S \to \mathbb Z_{\geq 0}$ definiramo kot $\mathcal G_G(s) = \operatorname{mex}\{\mathcal G_G(t) : s \to t\}$. Indeks $G$ izpustimo, kadar je obravnavana igra jasna iz konteksta.

**Naloga 4:** Izračunajte naslednje vrednosti.

  1. $\mathcal G_{S_{\{1, 2, 3\}}}(n)$ za poljuben $n \in \mathbb Z_{\geq 0}$
  2. $\mathcal G_{S_{\{2, 5\}}}(n)$ za poljuben $n \in \mathbb Z_{\geq 0}$
  3. $\mathcal G_{\text{Nim}}(n)$ za poljuben $n \in \mathbb Z_{\geq 0}$
  4. $\mathcal G_{\text{Nim}}(m/n)$ za poljubna $m, n \in \mathbb Z_{\geq 0}$
  5. $\mathcal G_{\text{Nim}}(1/2/3)$
  6. $\mathcal G_{\text{Nim}}(1/3/5)$
  7. $\mathcal G_{\text{LCTR}}([n])$ za poljuben $n \in \mathbb Z_{\geq 0}$
  8. $\mathcal G_{\text{LCTR}}([5,3,2,1,1])$
  9. $\mathcal G_{\text{CRIM}}([n])$ za poljuben $n \in \mathbb Z_{\geq 0}$
  10. $\mathcal G_{\text{CRIM}}([5,3,1])$

**Naloga 5:** Za katere izmed naslednjih iger je funkcija $\mathcal G_G$ injektivna? Surjektivna? Bijektivna?

  1. $S_{\{1, 2, 3\}}$
  2. $S_{\{2, 5\}}$
  3. Nim z enim kupom
  4. Nim z dvema kupoma
  5. Nim
  6. LCTR
  7. CRIM
  8. Corners

Naslednja naloga pokaže, da lahko $\mathcal G$ razumemo kot natančnejšo različico (izboljšavo) funkcije $f$.

**Naloga 6:** Pojasnite, zakaj velja $\mathcal G_G(s) = 0$ natanko tedaj, ko je $f_G(s) = \mathcal P$.

### Sprague-Grundyjev izrek

Funkcija $\mathcal G$ je zanimiva v smislu, da izboljša funkcijo $f$. Razlog, zakaj je pomembna, pa je v tem, da *veliko* olajša računanje vrednosti $\mathcal G$ na disjunktivnih vsotah iger. Spomnimo se, da če sta $G_1$ in $G_2$ kombinatorični igri v normalni obliki z množicama pozicij $S_1$ oziroma $S_2$, potem lahko definiramo *disjunktivno vsoto* $G_1 + G_2$ iger $G_1$ in $G_2$ kot igro z množico pozicij $S_1 \times S_2$ in potezami $(s_1, s_2) \to (t_1, t_2)$, kjer velja bodisi $s_1 \to t_1$ in $s_2 = t_2$, bodisi $s_1 = t_1$ in $s_2 \to t_2$. Formalno,

$$(s_1, s_2) \to (t_1, t_2) \Leftrightarrow (s_1 \to t_1 \wedge s_2 = t_2) \vee (s_1 = t_1 \wedge s_2 \to t_2).$$

Z drugimi besedami, igralca izmenično izbereta eno izmed iger in v njej naredita potezo. Na primer, Nim na $k$ kupih je preprosto disjunktivna vsota $k$ iger Nima z enim kupom.

Da bi razumeli, kako se $\mathcal G$ obnaša na disjunktivnih vsotah, moramo definirati *bitni ekskluzivni ali* (xor) $m \oplus n$ dveh nenegativnih celih števil $m$ in $n$. Operacijo $\oplus: \mathbb Z_{\geq 0} \times \mathbb Z_{\geq 0} \to \mathbb Z_{\geq 0}$ definiramo tako, da je $m \oplus n$ celo število, ki ima $k$-to dvojiško števko enako 0, če se $k$-ti dvojiški števki števil $m$ in $n$ ujemata, sicer pa ima $k$-to dvojiško števko enako 1.

**Naloga 7:** Izračunajte naslednje vrednosti.

  1. $1 \oplus 2$
  2. $1 \oplus 3$
  3. $5 \oplus 5$
  4. $n \oplus n$ za poljuben $n \in \mathbb Z_{\geq 0}$
  5. $1 \oplus 2 \oplus 3$
  6. $1 \oplus 3 \oplus 5$

**Izrek (Sprague (1935) in Grundy (1939)):** Naj bosta $G_1$ in $G_2$ nepristranski kombinatorični igri v normalni obliki. Tedaj velja

$$\mathcal G_{G_1 + G_2}(s, t) = \mathcal G_{G_1}(s) \oplus \mathcal G_{G_2}(t)$$

za vsako pozicijo $(s, t)$ igre $G_1 + G_2$.

**Naloga 8:** Izračunajte Grundyjeve vrednosti naslednjih pozicij v igri Nim. Katere pozicije so zmagovalne? Katere so izgubljene?

  1. $1/2/3$
  2. $1/3/5$
  3. $1/3/5/7$
  4. $8/25/37/50$

### Zaključek

Videli smo, da so nekatere funkcije, kot so $f, \operatorname{mex}, \oplus$ in $\mathcal G$, uporabne pri analizi nepristranskih kombinatoričnih iger v normalni obliki. To je le eden izmed mnogih načinov, kako imajo funkcije pomembno vlogo v matematiki ter naravoslovnih in družboslovnih znanostih.

## Modul 5: Youngova mreža

Zadnja dva meseca smo raziskovali kombinatorične igre na celoštevilskih particijah. V tem modulu bomo videli, da množica celoštevilskih particij tvori mrežo glede na naravno relacijo delne urejenosti.

### Youngova mreža

Kaj pomeni reči, da je ena particija manjša od druge? Obstaja veliko možnih odgovorov, vendar je naraven odgovor ta, da se mora Youngov diagram manjše particije »prilegati« v Youngov diagram večje. Na primer, $[7,4,4,2,1,1] \leq [8, 8, 4, 3,1,1,1]$, kot je prikazano spodaj z njunima Youngovima diagramoma. Vendar pa $[7,4,4,3,1,1]$ in $[8, 8, 4, 2,1,1,1]$ nista primerljivi.
<svg viewBox="0 0 540 215" width="100%" style="max-width: 560px; font-family: system-ui, -apple-system, sans-serif; font-size: 12px;">
  <g transform="translate(10, 26)">
    <text x="0" y="-10" font-weight="600" fill="#767676">[7,4,4,2,1,1] ≤ [8,8,4,3,1,1,1]</text>
    <g stroke="#475569" stroke-width="1.2">
      <rect x="0" y="0" width="18" height="18" fill="#93c5fd"/><rect x="18" y="0" width="18" height="18" fill="#93c5fd"/><rect x="36" y="0" width="18" height="18" fill="#93c5fd"/><rect x="54" y="0" width="18" height="18" fill="#93c5fd"/><rect x="72" y="0" width="18" height="18" fill="#93c5fd"/><rect x="90" y="0" width="18" height="18" fill="#93c5fd"/><rect x="108" y="0" width="18" height="18" fill="#93c5fd"/><rect x="126" y="0" width="18" height="18" fill="#ffffff"/>
      <rect x="0" y="18" width="18" height="18" fill="#93c5fd"/><rect x="18" y="18" width="18" height="18" fill="#93c5fd"/><rect x="36" y="18" width="18" height="18" fill="#93c5fd"/><rect x="54" y="18" width="18" height="18" fill="#93c5fd"/><rect x="72" y="18" width="18" height="18" fill="#ffffff"/><rect x="90" y="18" width="18" height="18" fill="#ffffff"/><rect x="108" y="18" width="18" height="18" fill="#ffffff"/><rect x="126" y="18" width="18" height="18" fill="#ffffff"/>
      <rect x="0" y="36" width="18" height="18" fill="#93c5fd"/><rect x="18" y="36" width="18" height="18" fill="#93c5fd"/><rect x="36" y="36" width="18" height="18" fill="#93c5fd"/><rect x="54" y="36" width="18" height="18" fill="#93c5fd"/>
      <rect x="0" y="54" width="18" height="18" fill="#93c5fd"/><rect x="18" y="54" width="18" height="18" fill="#93c5fd"/><rect x="36" y="54" width="18" height="18" fill="#ffffff"/>
      <rect x="0" y="72" width="18" height="18" fill="#93c5fd"/>
      <rect x="0" y="90" width="18" height="18" fill="#93c5fd"/>
      <rect x="0" y="108" width="18" height="18" fill="#ffffff"/>
    </g>
    <rect x="0" y="140" width="12" height="12" fill="#93c5fd" stroke="#475569" stroke-width="1"/>
    <text x="18" y="150" fill="#767676">[7,4,4,2,1,1] (se prilega znotraj)</text>
    <rect x="0" y="158" width="12" height="12" fill="#ffffff" stroke="#475569" stroke-width="1"/>
    <text x="18" y="168" fill="#767676">dodatne celice v [8,8,4,3,1,1,1]</text>
  </g>
  <g transform="translate(275, 26)">
    <text x="0" y="-10" font-weight="600" fill="#767676">[7,4,4,3,1,1] in [8,8,4,2,1,1,1] (neprimerljivi)</text>
    <g stroke="#475569" stroke-width="1.2">
      <rect x="0" y="0" width="18" height="18" fill="#e2e8f0"/><rect x="18" y="0" width="18" height="18" fill="#e2e8f0"/><rect x="36" y="0" width="18" height="18" fill="#e2e8f0"/><rect x="54" y="0" width="18" height="18" fill="#e2e8f0"/><rect x="72" y="0" width="18" height="18" fill="#e2e8f0"/><rect x="90" y="0" width="18" height="18" fill="#e2e8f0"/><rect x="108" y="0" width="18" height="18" fill="#e2e8f0"/><rect x="126" y="0" width="18" height="18" fill="#93c5fd"/>
      <rect x="0" y="18" width="18" height="18" fill="#e2e8f0"/><rect x="18" y="18" width="18" height="18" fill="#e2e8f0"/><rect x="36" y="18" width="18" height="18" fill="#e2e8f0"/><rect x="54" y="18" width="18" height="18" fill="#e2e8f0"/><rect x="72" y="18" width="18" height="18" fill="#93c5fd"/><rect x="90" y="18" width="18" height="18" fill="#93c5fd"/><rect x="108" y="18" width="18" height="18" fill="#93c5fd"/><rect x="126" y="18" width="18" height="18" fill="#93c5fd"/>
      <rect x="0" y="36" width="18" height="18" fill="#e2e8f0"/><rect x="18" y="36" width="18" height="18" fill="#e2e8f0"/><rect x="36" y="36" width="18" height="18" fill="#e2e8f0"/><rect x="54" y="36" width="18" height="18" fill="#e2e8f0"/>
      <rect x="0" y="54" width="18" height="18" fill="#e2e8f0"/><rect x="18" y="54" width="18" height="18" fill="#e2e8f0"/><rect x="36" y="54" width="18" height="18" fill="#fca5a5"/>
      <rect x="0" y="72" width="18" height="18" fill="#e2e8f0"/>
      <rect x="0" y="90" width="18" height="18" fill="#e2e8f0"/>
      <rect x="0" y="108" width="18" height="18" fill="#93c5fd"/>
    </g>
    <rect x="0" y="140" width="12" height="12" fill="#fca5a5" stroke="#475569" stroke-width="1"/>
    <text x="18" y="150" fill="#767676">samo v [7,4,4,3,1,1]</text>
    <rect x="0" y="158" width="12" height="12" fill="#93c5fd" stroke="#475569" stroke-width="1"/>
    <text x="18" y="168" fill="#767676">samo v [8,8,4,2,1,1,1]</text>
  </g>
</svg>

Bolj strogo: če sta $\mu = [\mu_1, \dots, \mu_k]$ in $\lambda = [\lambda_1, \dots, \lambda_\ell]$, potem definiramo $\mu \leq \lambda$ natanko tedaj, ko velja $k \leq \ell$ in $\mu_j \leq \lambda_j$ za $1 \leq j \leq k$.

**Naloga 1:** Denimo, da velja $\mu \vdash m$ in $\lambda \vdash n$ in $\mu\leq\lambda$. Kaj lahko povemo o $m$ in $n$? Pojasnite.

**Naloga 2:** Kakšna je kontrapozicija odgovora na Nalogo 1? Ali velja obrat?

**Naloga 3:** Denimo, da sta $\mu$ in $\lambda$ obe particiji nenegativnega celega števila $n$. Ali je mogoče, da velja $\mu \leq \lambda$? Če je, pod kakšnimi pogoji? Pojasnite.

**Naloga 4:** Pokažite, da zgoraj definirana relacija $\le$ zadošča lastnostim delne urejenosti.

Z $\mathbb Y$ označimo tako množico celoštevilskih particij kot tudi delno urejenost na tej množici, definirano z $\le$.

*Pokritje* v delno urejeni množici $P$ je par elementov $x$ in $y$ iz $P$, za katera velja $x < y$ in iz $x \leq z \leq y$ sledi $z = x$ ali $z = y$. Z drugimi besedami, v $P$ ni nobenega elementa strogo »med« $x$ in $y$. V tem primeru pišemo $x \lessdot y$ in rečemo, da $y$ *pokriva* $x$.

**Naloga 5:** Denimo, da v $\mathbb Y$ velja $\mu \lessdot \lambda$. Kako sta $\mu$ in $\lambda$ povezani med seboj?

**Naloga 6:** Poiščite vse particije, ki pokrivajo $[6,6,3,3,3,1]$, in vse particije, ki jih $[6,6,3,3,3,1]$ pokriva.

**Naloga 7:** Za dano particijo $\lambda \in \mathbb Y$ opišite število elementov množice $\mathbb Y$, ki jih $\lambda$ pokriva, in število elementov množice $\mathbb Y$, ki pokrivajo $\lambda$.

**Naloga 8:** Narišite Hassejev diagram podurejene množice v $\mathbb Y$, ki jo sestavljajo vse particije celih števil od 0 do 5.

**Naloga 9:** Narišite Hassejev diagram podurejene množice v $\mathbb Y$, ki jo sestavljajo vse particije, manjše od $[4,3,2,1]$.

Delno urejena množica $P$ je *graduirana*, če obstaja funkcija $\rho: P \to \mathbb N$, tako da za $x, y \in P$ iz $x \leq y$ sledi $\rho(x) \leq \rho(y)$. Poleg tega iz $x \lessdot y$ sledi $\rho(y) = \rho(x) + 1$.

**Naloga 10:** Pokažite, da je $\mathbb Y$ graduirana.

**Naloga 11:** Pokažite, da $\mathbb Y$ tvori mrežo. Kaj sta infimum (meet) in supremum (join) dveh particij?

### Zaključek

Videli smo, da množica particij na naraven način tvori mrežo. O $\mathbb Y$ bi lahko povedali še veliko več. Globoko je povezana s pomembnimi področji algebraične kombinatorike, natančneje s teorijo upodobitev simetrične grupe. Če vas te teme zanimajo, jih poiščite v literaturi ali pa se oglasite na pogovor.