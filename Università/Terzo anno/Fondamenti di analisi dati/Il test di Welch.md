SPIEGAZIONE TEST DI WELCH GEMINI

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