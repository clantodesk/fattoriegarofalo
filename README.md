# Garofalo Desk

Brand di ClantoDesk per Fattorie Garofalo S.p.A. (livello 1, Windows e macOS).

Questo repo contiene `brand.json`, `icons/` e `sito/`. La build la fa il workflow
«Partner build» di `clantodesk/clantodesk-client` con `partner: fattoriegarofalo`,
che firma con i certificati Clanto e pubblica qui la release
(`fattoriegarofalo-<versione>-x86_64.exe`, `.msi`, `.dmg`).

Le icone sono ricavate dalla bufala del logo di fattoriegarofalo.it.
Regole dei campi e delle icone: `res/partner-template/README.md` in
`clantodesk/clantodesk-client`.

## Pagina di download e guida

La cartella `sito/` è già configurata per Garofalo Desk:

1. da questa pagina: *Code → Download ZIP*;
2. caricare `index.php` e `config.php` della cartella `sito/` in una cartella del proprio
   sito, per esempio `/desk/`;
3. aprire l'indirizzo di quella cartella.

Servono HTTPS, PHP 7.4 o successivo con le estensioni `curl` e `zip` e una cartella
scrivibile dal server web. I due file non vanno modificati: testi, contatti, logo, download e
versione si aggiornano da soli. Per cambiare un contatto basta chiederlo a Clanto.
