# SPIEGAZIONE TEST DI WELCH CLAUDE
# Il test t di Welch

## A che cosa serve

Il test di Welch confronta le **medie di due gruppi indipendenti** e chiede se la differenza osservata fra le due medie campionarie è troppo grande per essere attribuita al caso.

Nel notebook lo usate per esempio così:
- **D7:** l'età media dell'auto di chi è stato ucciso o ferito gravemente (KSI = Sì), confrontata con quella dei feriti lievi (KSI = No);
- **D8:** la cilindrata media nei due stessi gruppi, separatamente per ogni tipo di veicolo.

È una variante del classico test t di Student. La differenza è che **non assume che i due gruppi abbiano la stessa varianza**.

---

## Le ipotesi

Chiamiamo μ₁ e μ₂ le medie vere (della popolazione) dei due gruppi.

- **Ipotesi nulla H₀:** μ₁ = μ₂, cioè le due medie sono uguali.
- **Ipotesi alternativa H₁:** μ₁ ≠ μ₂ (test a due code, quello usato nel notebook).

---

## Il procedimento

### 1. Statistiche dei due campioni

Per ciascun gruppo si calcolano:
- la numerosità $n_1$, $n_2$;
- la media campionaria $\bar{x}_1$, $\bar{x}_2$;
- la varianza campionaria corretta $s_1^2$, $s_2^2$, cioè con denominatore $n-1$ (`ddof=1`).

### 2. Errore standard della differenza

Ogni media campionaria ha una sua incertezza, la varianza della media, pari a $s^2/n$. Poiché i gruppi sono indipendenti, le due varianze si sommano:

$$SE = \sqrt{\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}}$$

Qui sta la differenza dal test di Student. Student userebbe una sola varianza «combinata» dei due gruppi, valida solo se le varianze vere sono uguali. Welch tiene invece separate le due varianze.

### 3. Statistica t

$$t = \frac{\bar{x}_1 - \bar{x}_2}{SE}$$

La statistica t misura **di quanti errori standard** le due medie distano fra loro. Se H₀ è vera, t tende a stare vicino a 0. Valori molto grandi in valore assoluto sono poco compatibili con H₀.

### 4. Gradi di libertà (formula di Welch–Satterthwaite)

Con varianze diverse, la statistica t non segue esattamente una t di Student. Welch la approssima con una t i cui gradi di libertà si stimano dai dati:

$$\nu = \frac{\left(\dfrac{s_1^2}{n_1} + \dfrac{s_2^2}{n_2}\right)^2}{\dfrac{(s_1^2/n_1)^2}{n_1 - 1} + \dfrac{(s_2^2/n_2)^2}{n_2 - 1}}$$

Proprietà utili:
- di solito ν non è un numero intero;
- è sempre compreso fra il più piccolo fra $n_1-1$ e $n_2-1$ e $n_1+n_2-2$;
- quando un gruppo è piccolo o molto variabile, ν si avvicina alla numerosità di quel gruppo, e il test diventa più prudente.

### 5. p-value

Il p-value è la probabilità di ottenere un |t| almeno così grande se H₀ fosse vera:

$$p = 2 \cdot P(T_\nu \geq |t|)$$

Se p < α (di solito 0,05), si rifiuta H₀: le medie differiscono in modo statisticamente significativo.

### 6. Intervallo di confidenza della differenza

Oltre al p-value, il test fornisce la **dimensione dell'effetto** con la sua incertezza:

$$(\bar{x}_1 - \bar{x}_2) \pm t_{\nu,\,0{,}975} \cdot SE$$

dove $t_{\nu,\,0{,}975}$ è il quantile della distribuzione t con ν gradi di libertà, circa 1,96 quando ν è grande. Se l'intervallo non contiene lo 0, il test è significativo al 5%. Le due informazioni sono equivalenti, ma l'intervallo dice anche *quanto* è grande la differenza.

---

## Come è implementato nel progetto

La funzione `test_welch` in [utility.py](notebooks/utility.py) esegue esattamente questi passi:

1. `ttest_ind(a, b, equal_var=False)` di SciPy calcola t e p-value. È `equal_var=False` a selezionare la versione di Welch invece di quella di Student.
2. Calcola a mano $s^2/n$ per ogni gruppo, i gradi di libertà con la formula di Welch–Satterthwaite e l'intervallo di confidenza al 95% con `distribuzione_t.ppf(0.975, gdl)`.
3. Registra il risultato nel conteggio dei test (cella 112).

Nella cella 102 (D7) lo stesso calcolo prima era scritto a mano; ora la cella chiama `test_welch`, e i numeri sono rimasti identici.

---

## Come leggere un risultato: esempio dalla D8

| Veicolo | Differenza Sì − No | IC 95% | p-value |
|---|---|---|---|
| Moto | +207,5 cc | 201,1 – 213,9 | ≈ 0 |
| Auto | +10,5 cc | 5,3 – 15,8 | 0,00009 |
| Furgoni | +1,4 cc | −14,3 – 17,2 | 0,86 |

- **Moto:** la differenza è grande e molto precisa. I feriti gravi o deceduti viaggiavano su moto più potenti.
- **Auto:** il test è significativo, ma 10 cc su auto da 1.000–2.000 cc sono irrilevanti in pratica. Con 322.129 osservazioni l'errore standard è minuscolo, quindi anche differenze trascurabili risultano «significative».
- **Furgoni:** l'intervallo contiene lo 0, quindi nessuna differenza dimostrabile.

---

## Assunzioni e limiti

1. **Indipendenza:** le osservazioni devono essere indipendenti, dentro ogni gruppo e fra i gruppi. Nel vostro caso è un punto delicato: più feriti dello stesso incidente o dello stesso veicolo non sono del tutto indipendenti.
2. **Normalità:** a rigore le medie devono avere distribuzione normale. Con campioni grandi lo garantisce il teorema del limite centrale, anche se i dati sono asimmetrici, come le cilindrate. Con gruppi piccoli e dati molto asimmetrici il test è meno affidabile.
3. **Non serve l'uguaglianza delle varianze:** è il vantaggio di Welch rispetto a Student. Quando le varianze sono davvero uguali, Welch perde pochissimo. Quando sono diverse, Student può dare p-value sbagliati, soprattutto se anche le numerosità sono diverse. Per questo Welch si usa spesso come scelta predefinita.
4. **Confronta solo le medie:** non dice nulla sulla forma della distribuzione. Due gruppi possono avere la stessa media ma andamenti diversi, come nelle auto della D8, dove la quota KSI scende e poi risale con la cilindrata.
5. **Significatività e rilevanza sono cose diverse:** con campioni enormi quasi ogni differenza diventa significativa. Va sempre guardata la dimensione della differenza nel suo intervallo, non solo il p-value.


# SPIEGAZIONE TEST DI WELCH GEMINI

### 1. Cos’è il test *t* di Welch

Il **test *t* di Welch** è un test di verifica d’ipotesi parametrico che serve a confrontare le **medie di una variabile numerica continua** (nel nostro caso, l’**età dell’automobile in anni**) misurate su **due gruppi indipendenti**:

* **Gruppo 1 (`KSI = Sì`):** occupanti di auto deceduti o feriti gravemente (*Fatal* / *Serious*);
* **Gruppo 2 (`KSI = No`):** occupanti di auto con lesioni lievi (*Slight*).

A differenza del test $\chi^2$ — che lavora su categorie discretizzate (le 5 fasce d’età) — il test di Welch utilizza i valori numerici continui dell’età del veicolo e mette alla prova due ipotesi:

* **Ipotesi nulla ($H_0: \mu_{\text{Sì}} = \mu_{\text{No}}$):** nella popolazione, l’età media delle auto su cui viaggiano i feriti gravi o deceduti è uguale a quella delle auto dei feriti lievi (differenza tra le medie pari a $0$).
* **Ipotesi alternativa ($H_1: \mu_{\text{Sì}} \neq \mu_{\text{No}}$):** le due età medie sono diverse (test bilaterale).

#### Perché si usa Welch e non il test *t* di Student classico?
Il test *t* classico richiede l’ipotesi di **omoschedasticità**, cioè assume che i due gruppi abbiano la stessa varianza ($\sigma_{\text{Sì}}^2 = \sigma_{\text{No}}^2$). Nel nostro dataset i due gruppi hanno numerosità molto diverse (`KSI = No` è circa quattro volte più numeroso di `KSI = Sì`) e possono avere dispersioni differenti. Il test di Welch (`equal_var=False`) **non assume varianze uguali**, mantenendo affidabile il *p-value* anche in presenza di gruppi sbilanciati ed eteroschedastici.

---

### 2. Come funziona (passo per passo nel codice)

Il codice esegue cinque passaggi matematici in sequenza:

1. **Stima delle medie e delle varianze campionarie dei due gruppi:**
   Per ciascun gruppo $g \in \{\text{Sì}, \text{No}\}$ calcola la media $\bar{x}_g$ e la varianza campionaria corretta (`ddof=1`, dividendo per $n_g - 1$ per ottenere uno stimatore non distorto della varianza della popolazione):
   $$s_g^2 = \frac{1}{n_g - 1} \sum_{i=1}^{n_g} (x_{gi} - \bar{x}_g)^2$$

2. **Errore standard di ciascuna media e della differenza:**
   Quantifica l’incertezza dovuta al campionamento. L’errore standard della singola media è $\text{SE}_g = \frac{s_g}{\sqrt{n_g}}$, mentre l’errore standard della differenza tra le due medie combina separatamente le varianze dei due campioni:
   $$\text{SE}_{\text{diff}} = \sqrt{\frac{s_{\text{Sì}}^2}{n_{\text{Sì}}} + \frac{s_{\text{No}}^2}{n_{\text{No}}}}$$

3. **Statistica test *t* di Welch:**
   Misura di quanti errori standard la differenza osservata tra le medie si discosta da $0$ (il valore atteso sotto $H_0$):
   $$t = \frac{\bar{x}_{\text{Sì}} - \bar{x}_{\text{No}}}{\text{SE}_{\text{diff}}}$$
   Più $|t|$ è grande, più è improbabile che lo scarto tra le due età medie sia dovuto al caso.

4. **Gradi di libertà di Welch–Satterthwaite ($\nu$):**
   Poiché le varianze non vengono aggregate, i gradi di libertà della distribuzione *t* di riferimento non sono semplicemente $n_{\text{Sì}} + n_{\text{No}} - 2$, ma vengono adattati tramite l’approssimazione di Welch–Satterthwaite:
   $$\nu \approx \frac{\left(\frac{s_{\text{Sì}}^2}{n_{\text{Sì}}} + \frac{s_{\text{No}}^2}{n_{\text{No}}}\right)^2}{\frac{(s_{\text{Sì}}^2 / n_{\text{Sì}})^2}{n_{\text{Sì}} - 1} + \frac{(s_{\text{No}}^2 / n_{\text{No}})^2}{n_{\text{No}} - 1}}$$
   Per questo motivo nell’output i gradi di libertà risultano un **numero decimale** anziché intero.

5. ***p-value* bilaterale e Intervallo di Confidenza al 95%:**
   * Il ***p-value*** è l’area nelle due code della distribuzione $t_\nu$ oltre $-|t|$ e $+|t|$:
     $$\text{p-value} = 2 \cdot \big(1 - \text{CDF}_{t_\nu}(|t|)\big)$$
     Se $\text{p-value} < 0{,}05$, si rifiuta $H_0$.
   * L’**IC 95% della differenza** individua l’intervallo dei valori plausibili per la vera differenza $\mu_{\text{Sì}} - \mu_{\text{No}}$ nella popolazione usando il quantile critico $t_{0{,}975,\,\nu}$:
     $$(\bar{x}_{\text{Sì}} - \bar{x}_{\text{No}}) \pm t_{0{,}975,\,\nu} \cdot \text{SE}_{\text{diff}}$$

---

### 3. Come leggere i dati ottenuti dall’ultimo codice

L’output del codice è organizzato in **tre blocchi**, collegati ai dataset preparati nella cella precedente (`occupanti_auto` e `df_d7_eta_nota`):

#### A. Intestazione di copertura del campione (`2021–2025`)
* **Occupanti di auto con KSI valido (totale): `354.843`** — rappresenta il 100% delle persone ferite o decedute a bordo di un’auto nel quinquennio, poiché la colonna `ksi` non ha valori mancanti.
* **Osservazioni valide (età auto nota e KSI valido): `172.283` (`48,55%`)** — è il campione effettivamente utilizzato dal test *t* di Welch (`df_d7_eta_nota`), composto dagli occupanti per cui si conosce l’età esatta del veicolo in anni (`>= 0`).
* **Categoria Missing (età auto `-1` o `NaN`): `182.560` (`51,45%`)** — sono gli occupanti per cui l’età dell’auto non è disponibile negli archivi (incluso tutto il 2025 e i veicoli non abbinati al registro DVLA); non possono entrare nel calcolo di una media aritmetica in anni, ma vengono esplicitati per trasparenza metodologica.

#### B. Tabella 1 — *Statistiche descrittive per esito KSI*
Confronta fianco a fianco i due gruppi (`KSI = Sì` vs `KSI = No`) sui `172.283` occupanti validi:

* **Occupanti analizzati ($n$):** mostra lo sbilanciamento tra i feriti lievi (`KSI = No`, la grande maggioranza) e i feriti gravi o deceduti (`KSI = Sì`).
* **Età media dell’auto (anni):** mostra che il gruppo `KSI = Sì` ha un’età media superiore rispetto al gruppo `KSI = No` (coerentemente con la crescita della quota KSI vista nelle fasce d’età).
* **Deviazione standard ($s$):** indica quanto sono disperse le età delle auto attorno alla propria media (intorno ai 6–7 anni in entrambi i gruppi, a conferma che circolano auto di tutte le età in entrambi gli esiti).
* **Errore standard della media ($\text{SE}$) e IC 95% della media:** grazie all’enorme numerosità campionaria ($n$ nell’ordine delle decine/centinaia di migliaia), l’errore standard è piccolissimo (pochi centesimi di anno) e gli intervalli di confidenza delle due medie sono molto stretti e **non si sovrappongono**.

#### C. Tabella 2 — *Risultati del test t di Welch*
Riassume l’esito dell’inferenza sulla differenza `KSI = Sì − KSI = No`:

* **Differenza tra le medie (anni) e IC 95% della differenza:** il segno positivo (`+`) indica di quanti anni in media sono più vecchie le auto coinvolte in esiti gravi o mortali rispetto a quelle con soli feriti lievi. Poiché l’intero intervallo di confidenza al 95% è strettamente maggiore di `0` (non contiene lo zero), la differenza è statisticamente robusta.
* **Statistica *t* di Welch e *p-value* (`< 0,0001`):** il valore elevato di $t$ e il *p-value* ampiamente inferiore alla soglia $\alpha = 0{,}05$ portano al **rifiuto dell’ipotesi nulla $H_0$**.