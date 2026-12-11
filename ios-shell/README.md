# Zym iOS shell

Wrapper Capacitor attorno alla build da telefono: la stessa shell, dentro un
`.ipa` vero invece che in una scheda Safari.

## Perché esiste questa cartella

Xcode non gira su Windows. Punto. Quindi il `.ipa` si compila su un runner macOS
(GitHub Actions, gratis perché il repo è pubblico) e si firma su Windows con
**Sideloadly** e un Apple ID gratuito. È l'unica catena che non richiede un Mac.

## Cosa contiene

- `capacitor.config.json` — appId `com.zym.client`, nome `Zym`, `webDir: www`,
  sfondo `#0a0a0c` (lo startup non lampeggia bianco), `server.hostname:
  app.zym.local` con `iosScheme: https`
- `ios/` — progetto Xcode generato: icons e splash già Zym, bundle id
  `com.zym.client`, `MARKETING_VERSION` 2.2.4, deployment target iOS 15
- `workflow-ios.yml` — il workflow che compila, impacchetta e allega l'`.ipa`
  alla release
- `www/` — non committato: è la shell presa dal branch `gh-pages`, così l'app e
  il sito non possono divergere

## I due passaggi

1. **Il workflow deve stare su GitHub.** Il token di automazione ha scope `repo`
   e basta: GitHub rifiuta di creare file in `.github/workflows/` con quello.
   Quindi una volta sola, dal browser:

   repo → *Add file* → *Create new file* → nome `.github/workflows/ios.yml` →
   incolla `ios-shell/workflow-ios.yml` → *Commit*

2. **Actions → iOS shell → Run workflow.** A fine corsa l'`.ipa` è in due posti:

   ```
   release : releases/latest/download/Zym-2.2.4-ios.ipa
   artifact: zym-ios
   ```

## Installarlo sull'iPhone

Sideloadly su Windows (`sideloadly.io`):

1. collega l'iPhone, apri Sideloadly, trascina `Zym-2.2.4-ios.ipa`
2. Apple ID nel campo, **Start** — Sideloadly firma e installa da solo
3. sul telefono: Impostazioni → Generali → VPN e gestione dispositivo →
   tocca il tuo Apple ID → **Autorizza**

Con un Apple ID gratuito la firma vale **7 giorni**: alla scadenza l'icona smette
di aprirsi e va rifatto il sideload (l'app e i suoi dati restano). Un account
Apple Developer a pagamento toglie il limite e i 3 app per volta.

## Versioni

Il workflow legge `ios-shell/package.json` per `MARKETING_VERSION` e
`CURRENT_PROJECT_VERSION`. Quando esce una 2.2.5, aggiorna il campo `version`
qui e rilancia: l'`.ipa` esce con lo stesso numero che riportano desktop e web
(lo vedi in Impostazioni → Informazioni).

## Sync locale, senza Mac

```bash
npm install
npx cap sync ios
```

`cap sync` richiede `www/`: mettici il contenuto del branch `gh-pages` e lo
copia in `ios/App/App/public`.
