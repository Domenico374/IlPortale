# Il Portale

Online: **https://il-portale.vercel.app**

Un portone di legno che si apre su un sentiero. Lungo il sentiero, quattro tappe:

1. **Il Chiostro del cuore**: https://chiostro-del-cuore.vercel.app
2. **Giardino Zen**: https://giardino-zen.vercel.app
3. **Giardino della Gratitudine**: https://giardino-di-gratitudine.vercel.app
4. **Una frase al giorno**: https://calendario-frasi.vercel.app

Tra la seconda e la terza tappa c'è un sentiero laterale verso **La Radura**: https://la-radura.vercel.app

## Come funziona

- Ogni tappa porta al suo luogo con `?da=portale`. Il luogo mostra allora un pulsante «↩ il percorso», che riporta qui con `?da=<luogo>`. Il Portale salta il portone e scende alla tappa successiva.
- Lungo il sentiero si accende una lanterna per ogni tappa visitata oggi. A mezzanotte si ricomincia. Le lanterne restano solo sul dispositivo (`localStorage`, chiave `portale.cammino`). Non c'è nient'altro di salvato e non ci sono cookie.
- I disegni seguono l'ora vera (giorno, sera, notte) e la stagione: la strada ha erba e fiori, oppure neve d'inverno, e le lanterne si accendono la sera.

È un unico file `index.html`, senza installazioni.

## Per le prove

Parametri nell'indirizzo:

- `?ora=21`
- `?data=2026-12-25`
- `?stagione=primavera|estate|autunno|inverno`
- `?senzaportone`
- `?da=zen` (simula il ritorno da un luogo)
