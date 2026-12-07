# Osservatorio dei componenti

[← Monitoraggio](README.md)

Registro cumulativo di patch, aggiornamenti, vulnerabilità e accortezze di sicurezza sui componenti di **tutti i siti** di Volta la carta. Lo alimenta ogni lunedì l'attività pianificata *Sicurezza sito rilegaretesi*.

- **Ogni settimana**: le novità si aggiungono in cima al [Registro](#registro), senza notifica.
- **Ogni mese** (primo lunedì): [confronto mensile](#confronti-mensili) tra il registro e i componenti in uso, con notifica.
- **Subito** se emerge qualcosa di grave: vulnerabilità sfruttata attivamente, critica senza autenticazione, o un attacco alla supply chain che tocca un nostro componente.

Fonti primarie: advisory del progetto, GitHub Security Advisories, OSV, NVD, CISA KEV, blog di sicurezza dei fornitori (Wordfence, Patchstack per i plugin WordPress). Una notizia vista solo su fonti secondarie si segna come *da verificare*.

## Componenti seguiti

| Sito | Componente | Versione in uso | Dove si legge |
| --- | --- | --- | --- |
| rilegaretesi.it attuale | WordPress core | Da rilevare | Bacheca WordPress |
| rilegaretesi.it attuale | WooCommerce | Da rilevare | Bacheca WordPress |
| rilegaretesi.it attuale | Elementor (ed Elementor Pro, se presente) | Da rilevare | Bacheca WordPress |
| rilegaretesi.it attuale | Altri plugin e tema, PHP dell'hosting | Da rilevare | Bacheca WordPress, pannello hosting |
| voltalacarta.it | WordPress core, plugin, tema, PHP | Da rilevare | Bacheca WordPress |
| rilegaretesi.it nuovo (`rt2`) | pdf.js (incluso in `src/assets/vendor/pdfjs`) | 4.10.38 | `pdf.mjs` |
| rilegaretesi.it nuovo (`rt2`) | Font `@fontsource` installati con `npm i` nel workflow | Non fissata | `.github/workflows/pages.yml` riga 33 |
| rilegaretesi.it nuovo (`rt2`) | GitHub Actions (checkout, setup-node, setup-python, pages, markdownlint, lychee) | Per tag, non SHA | `.github/workflows/` |
| rilegaretesi.it nuovo (previsto) | Cloudflare Workers, wrangler, R2, D1, Access, Turnstile | Non ancora usati | `docs/architettura-produzione.md` |
| rilegaretesi.it nuovo (previsto) | Stripe Checkout e SDK, Resend | Non ancora usati | `docs/architettura-produzione.md` |
| App del second brain | Token GitHub fine-grained, GitHub Pages | — | Decisione 0008 |
| Tutti | npm (ecosistema), GitHub Actions (ecosistema) | — | Campagne di supply chain |

Quando una versione "da rilevare" viene letta, va scritta qui con la data.

## Registro

Dal più recente. Impatto: 🔴 ci tocca e va agito subito · 🟠 ci tocca, da pianificare · 🟢 non ci tocca oggi, da ricordare · ❔ da verificare se ci tocca.

| Data | Componente | Novità | Versione corretta | Impatto per noi | Fonte |
| --- | --- | --- | --- | --- | --- |
| circa 06/12/2026 | WooCommerce | Divulgazione delle password dei clienti a utenti con ruolo Shop Manager o superiore | 11.3.1 | ❔ rilegaretesi.it attuale: rischio basso se Shop Manager sono solo i titolari; rientra nell'aggiornamento a 11.3.1. *Da verificare*: scheda senza data né CVE | [Patchstack](https://patchstack.com/database/Wordpress/Plugin/woocommerce/vulnerabilities) |
| 18/11/2026 | Elementor | CVE-2026-109878: XSS **senza autenticazione** (serve un'azione di un utente collegato); CVSS 7.1 | 4.4.1 | 🟠 rilegaretesi.it attuale: aggiornare Elementor almeno a 4.4.1 (supera la 4.3.6 del 04/11) | [Patchstack](https://patchstack.com/database/vulnerability/elementor/wordpress-elementor-website-builder-plugin-4-4-0-cross-site-scripting-xss-vulnerability) |
| 11/11/2026 | WooCommerce Stripe Gateway (plugin) | CVE-2026-123145: con Express Checkout (Apple Pay, Google Pay) la 10.9.0 salvava in chiaro, nei dati dell'ordine, la password scelta dal cliente; altre correzioni contro acquisti fraudolenti; CVSS 4.4 | 11.2.0 / 11.1.2 (la 11.1.0 cancella le password salvate) | ❔ rilegaretesi.it attuale, se usa questo plugin: aggiornare; se è passato dalla 10.9.0, considerare esposte le password create in quel periodo e farle cambiare | [WooCommerce Developer](https://developer.woocommerce.com/?p=8771831) · [Rapid7](https://www.rapid7.com/db/vulnerabilities/cve-2026-123145/) |
| 19/11/2026 | PHP | Release di sicurezza su tutti i rami; la gravità massima è *critica*, ma solo con configurazioni non predefinite o poco comuni. Il ramo 8.2 finisce il supporto il 31/12/2026 | 8.5.13 / 8.4.28 / 8.3.37 / 8.2.36 | 🟠 rilegaretesi.it attuale e voltalacarta.it: rilevare la versione di PHP dell'hosting e chiedere l'aggiornamento; se è 8.2, pianificare il passaggio a 8.4 o 8.5 | [php.net](https://www.php.net/archive/2026.php) |
| 13/11/2026 | WooCommerce | CVE-2026-125801: race condition che permette, a un utente registrato (Subscriber), di aggirare controlli come l'uso singolo di un codice sconto; CVSS 6.5, priorità bassa | 11.3.0 | 🟠 rilegaretesi.it attuale, se usa WooCommerce 11.0.0 – 11.2.2: aggiornare con il prossimo giro | [Patchstack](https://patchstack.com/database/wordpress/plugin/woocommerce/vulnerability/wordpress-woocommerce-plugin-11-0-0-11-2-2-race-condition-vulnerability) |
| 04/11/2026 | Elementor | Due XSS corrette nella 4.3.6: CVE-2026-109883 (senza autenticazione, ma serve che un amministratore apra un link o una pagina preparata; CVSS 7.1) e CVE-2026-104718 (XSS memorizzata da Contributor in su; CVSS 6.8) | 4.3.6 (attuale 4.4.0) | 🟠 rilegaretesi.it attuale: aggiornare Elementor almeno a 4.3.6 | [Patchstack](https://patchstack.com/database/vulnerability/elementor/wordpress-elementor-website-builder-plugin-4-3-5-cross-site-scripting-xss-vulnerability-3) · [TutKit](https://www.tutkit.com/en/news/1073-elementor-security-vulnerability-4-3-6) (*da verificare* su WPScan) |
| 21/10/2026 | PHP | CVE-2026-109618 e CVE-2026-109619: due esecuzioni di codice remote **senza autenticazione**, critiche | 8.5.12 / 8.4.27 / 8.3.36 / 8.2.35 (superate dalle release del 19/11) | 🟠 come sopra: basta l'ultima release del proprio ramo | [php.net](https://www.php.net/archive/2026.php) |
| 03/09/2026 | Elementor Pro | CVE-2026-32475, la falla di caricamento file **senza autenticazione** già annotata (08/2026), è **sfruttata attivamente** dal 19/08/2026: decine di migliaia di tentativi al giorno, PoC pubblico. Serve un modulo Elementor Pro pubblicato con campo *File Upload*; i file finiscono in `wp-content/uploads/elementor/forms/` | 4.2.2 | 🔴 se sui siti WordPress c'è Elementor Pro: aggiornare subito e controllare quella cartella. Inserimento nel CISA KEV *da verificare* | [Wordfence](https://www.wordfence.com/blog/2026/09/attackers-actively-exploiting-critical-vulnerability-in-elementor-pro-plugin/) · [BleepingComputer](https://bleepingcomputer.com/news/security/critical-elementor-pro-flaw-exploited-to-take-over-wordpress-sites) |
| 18/11/2026 | WordPress core | Release di sicurezza con 20 correzioni; la più grave è un'escalation di privilegi **senza autenticazione** tramite gli attributi del blocco Template Part, che può portare a esecuzione di codice | 7.1.5 (rami precedenti: 7.0.9, 6.9.12 … 4.7.40) | 🔴 rilegaretesi.it attuale e voltalacarta.it: verificare la versione e aggiornare | [WordPress 7.0.9](https://wordpress.org/documentation/wordpress-version/version-7-0-9/) |
| 03/11/2026 | WordPress core | CVE-2026-119977: race condition nell'aggiornamento che espone per poco l'installer; CVSS 8.1, **sfruttata attivamente** (inserita nel catalogo CISA KEV) | 7.1.4 (e rami 7.0.8, 6.9.11, 6.8.12 …) | 🔴 superata da 7.1.5: basta aggiornare all'ultima. Inserimento nel KEV del 03/11/2026 verificato il 07/12/2026 | [CISA](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/4318a48) · [Tech Insider](https://tech-insider.org/wordpress-cve-2026-119977-cisa-kev-7-1-4-deadline-nov-6-2026/) |
| 08/2026 | Elementor Pro | Caricamento di file arbitrari **senza autenticazione** tramite il campo upload dei moduli | > 4.2.1 | ❔ Solo se sui siti WordPress c'è Elementor Pro con moduli di upload. *Da verificare*: pagina Wordfence non leggibile da qui | [Wordfence](https://www.wordfence.com/blog/2026/08/critical-arbitrary-file-upload-vulnerability-patched-in-elementor-pro-wordpress-plugin/) |
| 2026 | WooCommerce | SQL injection per utenti autenticati con ruolo Shop Manager o superiore | > 10.9.4 | ❔ Rischio basso se nessuno ha quel ruolo oltre ai titolari; aggiornare comunque. *Da verificare* | [Wordfence](https://www.wordfence.com/threat-intel/vulnerabilities/wordpress-plugins/woocommerce/woocommerce-1094-authenticated-shop-manager-sql-injection) |
| 06/08/2026 | pdf.js (`pdfjs-dist`) | CVE-2026-16633 (GHSA-hq66-cqwq-w95j): un PDF malevolo può eseguire JavaScript nel dominio che lo mostra, con `enableScripting` attivo e senza CSP; CVSS 4.0 8.6 | 6.2.108 | 🟢 `rt2` usa 4.10.38, fuori dall'intervallo colpito (5.6.83 – 6.2.107). Se si aggiorna pdf.js, andare almeno a 6.2.108; tenere `enableScripting: false` e una CSP | [OSV](https://osv.dev/vulnerability/CVE-2026-16633) |
| 04/08/2026 | npm (ecosistema) | Worm *ChainDrop*, variante di Shai-Hulud: oltre 400 pacchetti compromessi, script `preinstall` che ruba credenziali di sviluppo e CI e ripubblica pacchetti | — | 🟠 `rt2/.github/workflows/pages.yml` riga 33 fa `npm i` senza versioni fissate né `--ignore-scripts` (già segnalato il 21/11) | [Microsoft Security](https://microsoft.com/en-us/security/blog/2026/08/04/chaindrop-supply-chain-compromise-anatomy-self-propagating-worm) |
| 20/01/2026 | wrangler (Cloudflare) | CVE-2026-0933: command injection in `wrangler pages deploy` tramite `--commit-hash`; CVSS 4.0 7.7 | 3.114.17 / 4.59.1 | 🟢 Non ancora usato. Quando arriva il Worker: wrangler ≥ 4.59.1 | [OSV](https://osv.dev/vulnerability/CVE-2026-0933) |

## Confronti mensili

Ogni primo lunedì del mese: per ogni voce del registro non ancora chiusa, si confronta la versione corretta con quella in uso e si indica cosa resta da fare.

### Dicembre 2026

Confronto del 07/12/2026. Nessuna voce si può chiudere: le versioni dei siti WordPress e di PHP sono ancora *da rilevare*. **Prima azione**: leggere dalla bacheca di rilegaretesi.it e voltalacarta.it le versioni di WordPress, plugin e PHP e scriverle nella tabella [Componenti seguiti](#componenti-seguiti).

| Componente | Versione corretta | Versione in uso | Cosa resta da fare |
| --- | --- | --- | --- |
| WordPress core (7.1.4 nel KEV, 7.1.5 con escalation senza autenticazione) | 7.1.5 | Da rilevare | 🔴 Aggiornare entrambi i siti all'ultima release |
| Elementor Pro (CVE-2026-32475, sfruttata) | 4.2.2 | Da rilevare se installato | 🔴 Verificare se c'è; se sì, aggiornare e controllare `wp-content/uploads/elementor/forms/` |
| Elementor (XSS del 04/11 e del 18/11) | 4.4.1 | Da rilevare | 🟠 Aggiornare |
| WooCommerce (race condition, SQL injection Shop Manager, password a Shop Manager) | 11.3.1 | Da rilevare | 🟠 Aggiornare |
| WooCommerce Stripe Gateway (password in chiaro) | 11.2.0 / 11.1.2 | Da rilevare se installato | ❔ Aggiornare; se è passato dalla 10.9.0, far cambiare le password interessate |
| PHP (RCE del 21/10, release del 19/11) | Ultima del ramo: 8.5.13 / 8.4.28 / 8.3.37 / 8.2.36 | Da rilevare | 🟠 Chiedere l'aggiornamento all'hosting; se è 8.2, passare a 8.4 o 8.5 prima del 31/12/2026 |
| npm, worm ChainDrop (`rt2/.github/workflows/pages.yml` riga 33) | Font a versione fissa e `--ignore-scripts` | `npm i` senza versioni (commit `68fdd25`) | 🟠 Aperto dal 21/11 |
| GitHub Actions di `rt2` | Fissate per SHA | Per tag (`@v4`) | 🟠 Aperto dal 21/11 |
| pdf.js (CVE-2026-16633) | 6.2.108, se si aggiorna | 4.10.38, non colpita | 🟢 Nulla da fare; tenere `enableScripting: false` |
| wrangler (CVE-2026-0933) | 4.59.1 | Non ancora usato | 🟢 Al primo uso del Worker |
