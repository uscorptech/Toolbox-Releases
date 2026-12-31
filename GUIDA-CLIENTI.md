# Toolbox per Windows x64 e ARM64

## Rilascio congiunto

Per ogni aggiornamento pubblicare insieme le varianti x64 e ARM64 di Toolbox e dei programmi interessati su uscorp.it. Il [catalogo delle app](https://www.uscorp.it/apps/toolbox/downloads/) offre installer e ZIP distinti. La versione 1.1.0 usa [latest.json](https://www.uscorp.it/aggiornamenti/toolbox/latest.json) su x64 e [latest-arm64.json](https://www.uscorp.it/aggiornamenti/toolbox/latest-arm64.json) su ARM64. I singoli usano rispettivamente `<slug>.json` e `<slug>-arm64.json`. La firma vincola prodotto e architettura. Gli ZIP si aggiornano manualmente.

Per un rilascio completo incrementare `setupVersion` e `singlesVersion` in `free-tools/package.json` e allineare le rispettive voci `zipVersions`. Usare questi comandi dalla radice del progetto.

```powershell
npm.cmd --prefix free-tools run release:build
npm.cmd --prefix free-tools test
npm.cmd --prefix free-tools run release:verify
python -B strumenti/toolbox_dual_release.py prepare
python -B strumenti/toolbox_dual_release.py publish
python -B work/toolbox-arm64-20261231/check.py --online
python -B work/toolbox-arm64-20261231/check.py --online --browser
```

Il compilatore x64 di .NET Framework genera i pacchetti standard. Roslyn 4.14.0, verificato da `setup/compiler.ps1`, compila per ARM64 con .NET Framework 4.8.1. I due loader WebView2 provengono dal medesimo SDK. Il rilascio controlla i due gruppi completi e rifiuta la sostituzione di binari pubblicati con lo stesso numero di versione. Il backup e il piano sono in `.private/toolbox/dual-<versione-toolbox>-<versione-singoli>/`. Il collaudo su x64 controlla i file ARM64 e usa il codice dell’updater in un processo di prova. Il test di esecuzione nativa richiede un PC Windows 11 ARM64.

Per una singola app aggiornare il valore `zipVersions` con l’ID interno del programma e usare lo slug pubblico per la compilazione. Ad esempio Calculator 1.1.1 usa `zipVersions.calcolatrice` e `npm.cmd --prefix free-tools run release:build -- --only=calculator`. Questa procedura genera entrambi gli installer, entrambi gli ZIP ed entrambi i manifesti firmati. Il comando `release:verify` controlla la raccolta completa. Seguire poi gli stessi passaggi `prepare` e `publish`. Per una nuova versione completa portare gli eventuali valori specifici alla nuova versione comune o togliere le eccezioni superate.


Per installare scegli il pacchetto della tua architettura. Il setup consente di scegliere lingua e cartella. Gli ZIP non richiedono installazione e si aggiornano manualmente. Salva il lavoro prima di aggiornare.
