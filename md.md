## Modul 4

V tem modulu si bomo ogledali nekaj primerov, ki ponazarjajo, kako se funkcije uporabljajo v kontekstu kombinatoričnih iger.

### Funkcija $\mathcal P/\mathcal N$

Prej smo videli, da je v vsaki kombinatorični igri $G$ v normalni obliki vsaka pozicija bodisi zmagovalna ($\n$) bodisi izgubljena ($\p$). Z drugimi besedami, če je $S$ množica pozicij igre $G$, potem obstaja funkcija $f_G: S \to \{ \n, \p \}$, tako da za $s \in S$ velja $f(s) = \n$, če ima naslednji igralec zmagovalno strategijo v poziciji $s$, medtem ko velja $f(s) = \p$, če ima prejšnji igralec zmagovalno strategijo v poziciji $s$.

Spomnimo se, da za dve poziciji $s$ in $t$ igre $G$ pišemo $s \to t$, če obstaja poteza iz $s$ v $t$. Spomnimo se tudi, da lahko $f_G$ rekurzivno definiramo kot

$$f_G(s) = \begin{cases} 
\n & \text{če obstaja } t \in S, \text{ da velja } s \to t \text{ in } f_G(t) = \p \\
\p & \text{sicer}   
\end{cases}.$$

Iz definicije sledi, da če je $s$ končna pozicija, potem velja $f_G(s) = \p$.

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

Sprague-Grundyjeva funkcija posplošuje funkcijo $f_G$. Preden jo lahko definiramo, moramo definirati drugo funkcijo, imenovano $\operatorname{mex}: \mathcal P(\mathbb Z_{\geq 0}) \setminus \{\mathbb Z_{\geq 0}\} \to \mathbb Z_{\geq 0}$, ki jo definiramo s predpisom $\operatorname{mex}(A) = \min \{ n \in \mathbb Z_{\geq 0} : n \notin A \}$.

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

**Naloga 6:** Pojasnite, zakaj velja $\mathcal G_G(s) = 0$ natanko tedaj, ko je $f_G(s) = \p$.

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