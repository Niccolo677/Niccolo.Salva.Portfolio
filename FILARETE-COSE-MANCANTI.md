# A.S.D. Filarete — cosa manca

Aggiornato all'11 dicembre 2026.
Fonte: le due sessioni di lavoro "Landing page Filarete ASD" (10 dicembre) e "PASSAGGIO-SESSIONE.md e foto giocatori" (10-11 dicembre). Qui sotto c'è solo quello che resta da fare, già senza le cose finite.

Siti online:
- Sito vetrina: https://asd-filarete.vercel.app
- CampoBase (app): https://campobase-filarete.campobase-cloudflare.workers.dev

## PRIME COSE DA FARE

1. **Under 12:** mancano tutti i dati e le foto
2. **Next Gen:** mancano tutti i dati e le foto
3. **Filarete:** mancano foto e alcuni dati
4. **Foto del dirigente**
5. **Foto dei mister**
6. **Chi ha pagato le quote**
7. **Chi ha la visita medica**
8. **Campionato Under 12**
9. **Scegliere il nuovo font**
10. **File di CampoBase originale di Jack** (prettato)
11. **File Figma** con le immagini della Prima squadra

---

## 0. Sezioni del sito (dalla tua lista dell'11 dicembre)

| Sezione | Stato | Cosa manca |
|---|---|---|
| Società | c'è | aggiornare con "Info società" di Drive |
| News (partite, calendario, eventi) | **manca** | creare la sezione |
| Squadre e attività sportiva | in parte | cariche associative; campo/stadio e orari di allenamento per categoria |
| Rose (atleti, allenatori, staff) | in parte | foto Prima squadra, ritagli Next Gen, allenatori e staff |
| Storia | c'è | verificare squadre/sport nel tempo, successi, foto d'epoca |
| Albo d'oro | **manca** | creare la sezione (servono i dati dei titoli e qualche numero) |
| Foto | **manca** | creare la galleria (servono le foto) |
| Contatti | **manca** | presidente, vicepresidente, segretario, sede, email, telefono, Instagram, Facebook |

Stato basato sulle sessioni precedenti, non verificato sul sito online. Versione grafica: `Filarete-cosa-manca.pdf`.

---

## 1. Da fare per primo (serve una tua decisione o un'azione tua)

| # | Cosa | Perché è fermo |
|---|---|---|
| 1 | **Cambiare le password di prova** (`Prova-Test-123`) di tutti gli account CampoBase | Vanno cambiate prima dell'uso vero, altrimenti chiunque le conosca può entrare |
| 2 | **Email e telefono della segreteria** | Mancano nella sezione "Entra nel team" del sito |
| 3 | **Controllare i testi di "Entra nel team"** | I quattro passi (certificato medico, quota, tessera, divisa) sono generici, senza costi. Vanno corretti con le regole vere della società |
| 4 | **Confermare se pubblicare i dati fiscali** (codice fiscale e partita IVA) | Non sono nel sito e non vanno messi senza il tuo ok |
| 5 | **Account Presidenza online** | Non è stato creato. Va chiesto a te prima; poi si crea l'account e si provano i permessi (la Presidenza deve poter solo leggere) |
| 6 | **Mandare il file con nomi e foto dei giocatori** | Mancano le foto della Prima squadra (da prendere dal sito originale). Nella seconda sessione il titolo parla di "foto giocatori" ma non ho trovato conferma che siano state messe |

## 2. Cose da controllare (fatte, ma non verificate a occhio)

1. **Campo da calcio e convocazioni sul telefono.** Sul computer funzionano; sul telefono non sono stati provati.
2. **Convocazioni, messaggi ai giocatori e monitor Instagram sulla versione online.** Dopo la pubblicazione è stato controllato solo che l'indirizzo risponda e che icona e manifest si scarichino. Le funzioni sono state provate solo in locale con dati di prova.
3. **Tutte le sezioni del sito con il nuovo font largo (Momo Trust Display).** È stata guardata solo la home. Da rivedere su telefono e computer: Storia, Società, Prima squadra, Next Gen, Under 12, Sponsor, Campi, "Entra nel team" (attenzione ai titoli lunghi).
4. **Società al terzo posto.** L'ordine del menu è corretto online (Home, Storia, Società, Prima squadra, Next Gen, Under 12, Sponsor, Campi), ma le sezioni spostate non sono state riguardate a occhio.

## 3. Grafica e contenuti da rifare

1. **Retro della tessera (la palla)** e **ritagli Next Gen**, da fare con ChatGPT tramite il ponte Codex. Era bloccato fino alle **02:06 dell'11 dicembre 2026**: quell'ora è passata, quindi ora si può provare. Va detto "rigenera il retro".
   - Ritagli da rifare: portieri Dercole (#1) e Mazzocchi (#12) con la divisa lime, e gli altri circa 14.
2. **Aggiornare "Info società" su Drive** e **loghi Deside e sponsor**.
3. **Video d'ingresso (opzionale, solo se lo chiedi):**
   - Versione orizzontale fatta meglio: oggi il diamante è piccolo perché usa la clip verticale al centro.
   - Audio nell'intro del sito: oggi parte muta (attributo `muted`). Si può attivare dopo il clic su "Entra", che è un gesto tuo e quindi il browser lo permette.

## 4. Funzioni di CampoBase non ancora fatte

1. **Notifiche sul telefono.** I messaggi di convocazione arrivano solo dentro l'app, non come notifica.
2. **Monitor Instagram automatico.** Oggi i numeri (mi piace, commenti) si inseriscono a mano. Per averli in automatico serve l'API ufficiale di Meta con un **account professionale** Instagram. Alternativa se non vuoi l'API: restare con l'inserimento manuale.
3. **Account personali dei giocatori.** Oggi con l'account condiviso della squadra chiunque può agire al posto dei compagni.
4. **Perdita di scritture simultanee.** Se due persone salvano nello stesso momento, una modifica può andare persa (file `campobase-cloudflare/src/store.js`, database D1).
5. **Logout online.** Non invalida il cookie, che resta valido 8 ore.
6. **Avvisi** non compaiono nelle home.
7. **`seed.sql`** (dati iniziali del database) non è aggiornato.

## 5. Pulizia (non urgente)

- Cancellare i vecchi file del font Mazius in `sito/fonts/`, non più usati.
- Togliere dal sito il codice non usato: la funzione `atti()` in `sito/js/teams.js` e i dati `motto_atti` in `sito/data/site.json`.

---

## Già fatto (per non rifarlo)

- Intro video corretto e online, con proporzioni giuste (SAR 1:1).
- Società spostata al terzo posto, in menu, puntini laterali e pagina.
- Campo da calcio a 11 nelle Convocazioni, con cambio modulo (4-3-3, 4-4-2, 3-5-2, 4-2-3-1, 3-4-3), 5 panchinari, messaggio automatico, pulsante "Copia testo", invio solo con 16 convocati.
- Messaggi di convocazione per i giocatori nell'app.
- Monitor Instagram nell'area grafica (inserimento manuale).
- Sezione "Entra nel team" nel sito.
- Icona con il logo Filarete per app e sito.
- Test automatici di CampoBase: 21 su 21 passano.
- Diamante che scorre: scartato su tua richiesta, sessione notturna delle 02:00 disattivata.

## Note per chi riprende il lavoro

- Cartella di lavoro sul tuo Mac: `/Users/nick_salva/Desktop/A.S.D. Filarete/` (non è in questo repository, che contiene solo il portfolio).
- Pubblicare il sito: `cd sito && npx vercel --prod --yes`. Pubblicare CampoBase: `cd campobase-cloudflare && npx wrangler deploy`.
- Palette: bordeaux `#5A212D` (scuro `#35121a`), azzurro `#A6D4EC`, bianco. Niente verde, tranne il badge "V" di vittoria.
- Se si rifà il video: controllare con `ffprobe` che il SAR sia 1:1 e che `videoWidth` nel browser sia maggiore di 0.
- Crediti Higgsfield spesi il 10 dicembre: 114 (saldo circa 2413). Prima di spenderne altri, stimare e dire il costo.
