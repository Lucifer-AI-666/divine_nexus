# Divine Nexus

Progetto applicativo mobile del sistema TAUROS, basato su Expo e React Native. La schermata principale e il documento di design delineano un'interfaccia di conversazione AI con più identità, affiancata da schermate dedicate alle automazioni. La presenza delle funzionalità nel sorgente non equivale a una verifica in produzione.

## Struttura del repository
- [app/](app/), [components/](components/): interfaccia e navigazione.
- [server/](server/): backend TypeScript con Express e tRPC.
- [drizzle/](drizzle/): schema e migrazioni del database.
- [lib/](lib/), [shared/](shared/), [hooks/](hooks/): librerie, tipi e logica condivisa.
- [tests/](tests/), [__tests__/](__tests__/): test del progetto.
- [design.md](design.md), [todo.md](todo.md): specifiche e attività.
- [SECURITY.md](SECURITY.md): indicazioni di sicurezza.

## Verifiche locali
Il [package.json](package.json) indica pnpm 9.12.0, Expo SDK 54 e React Native 0.81.5. In un ambiente di sviluppo isolato, i comandi dichiarati dal progetto per i controlli sono:

```bash
pnpm install --frozen-lockfile
pnpm check
pnpm lint
pnpm test
```

Consultare anche [server/README.md](server/README.md) per la struttura generale del backend e [.env.example](.env.example) per i segnaposto di configurazione. Prima di verificare funzioni che utilizzano servizi esterni, configurare un ambiente di prova autorizzato con credenziali non di produzione. Non inserire segreti o dati personali nel repository.

## Stato
Le verifiche statiche, i test di integrazione e le prove su dispositivi reali sono distinte. Nessuna certificazione di sicurezza, operatività dei servizi o pubblicazione dell'app è implicata da questa documentazione.
