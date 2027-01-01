# BarèmeCrypto — Simulateur Impôt Crypto France 2027 (Cerfa 2086 & 3916-bis)

Outil open-data gratuit et statique dédié à la **fiscalité des actifs numériques en France** (article 150 VH bis du CGI). Il permet d'estimer rapidement une plus-value imposable au taux **PFU de 31,4 %** (en vigueur depuis le 1er janvier 2026), de comparer avec le barème progressif (case 3CN) et de vérifier l'obligation de déclaration de comptes à l'étranger (**formulaire 3916-bis**).

> **Accès direct au simulateur :** [https://bareme-crypto.github.io/](https://bareme-crypto.github.io/)  
> **Jeu de données Open Data (JSON) :** [`bareme-crypto-fr.json`](https://bareme-crypto.github.io/bareme-crypto-fr.json)

---

## Fonctionnalités principales

- **Simulateur de plus-value (Cerfa 2086) :** calcul automatique de la plus-value nette, de la part de portefeuille cédée (Cession / VGP), de la fraction de capital initial déduite (ligne 220) et de la répartition Impôt sur le Revenu (IR) / Prélèvements Sociaux (PS).
- **Seuil d'exonération des 305 € :** détection automatique des cessions annuelles exonérées lorsque le total des cessions imposables ne dépasse pas 305 €.
- **Comparatif fiscal 2027 :** estimation selon la **Flat Tax en vigueur (PFU 31,4 % : 12,8 % IR + 18,6 % PS)**, l'option pour le barème progressif de l'IR (case 3CN) et un comparatif avec l'ancien taux de 30 % (cessions antérieures à 2026).
- **Vérificateur rapide Cerfa 3916-bis :** identification des plateformes nécessitant une déclaration de compte détenu à l'étranger (CGI art. 1649 bis C — amende de 750 € à 1 500 € par compte non déclaré, même vide ou clos).
- **Barème & FAQ 2027 :** synthèse structurée des règles fiscales françaises et des obligations déclaratives liées aux échanges crypto-fiat et à la directive européenne **DAC8**.

---

## Formule officielle de calcul (CGI art. 150 VH bis)

En France, chaque cession imposable (conversion crypto vers euro/fiat ou paiement d'un bien/service, y compris par carte crypto) est calculée selon la méthode du prix moyen pondéré global :

> **Plus-value = Prix de cession − [ Prix total d'acquisition × (Prix de cession / Valeur globale du portefeuille) ]**

Les échanges **crypto vers crypto** (y compris vers les stablecoins) constituent des opérations intercalaires non imposables tant qu'il n'y a pas de retour en monnaie fiduciaire.

---

## Vérification rapide : Formulaire 3916-bis par plateforme

| Plateforme | Entité / Localisation habituelle | Déclaration 3916-bis |
| :--- | :--- | :--- |
| **Binance** | Binance France SAS (entité domiciliée en France) | Non en principe *(prudence si compte ouvert avant migration ou sous-comptes hors France)* |
| **Revolut** | Entité crypto européenne (hors France selon la structure du compte) | À vérifier / Recommandée selon l'entité crypto rattachée |
| **Kraken** | Entité basée à l'étranger | **Oui** |
| **Trade Republic** | Selon rattachement (succursale française ou compte allemand) | À vérifier selon la date d'ouverture et l'IBAN / entité |
| **Bitpanda** | Entité basée en Autriche | **Oui** |
| **SwissBorg** | Entité basée à l'étranger | **Oui** |
| **Ledger (Wallet)** | Portefeuille matériel non-custodial (auto-hébergé) | **Non** *(pas de compte détenu auprès d'un tiers étranger)* |

*Testez le détail complet de chaque plateforme directement sur [bareme-crypto.github.io/#verif-3916](https://bareme-crypto.github.io/#verif-3916).*

---

## Automatiser une déclaration multi-cessions (CSV / API)

Le simulateur BarèmeCrypto est conçu pour estimer une cession ponctuelle et comprendre le mécanisme du **Cerfa 2086**. Au-delà de quelques opérations (achats récurrents DCA, carte crypto, staking, DeFi ou comptes multiples sur Binance, Kraken, Revolut…), recalculer la valeur globale de tout son portefeuille à la minute exacte de chaque vente devient rapidement source d'erreurs face aux contrôles **DAC8**.

Pour importer automatiquement vos historiques via CSV/API et générer un rapport fiscal conforme :

- **[Accéder à CoinTracking (-10 % sur les formules payantes)](https://cointracking.info/fr/?ref=J824908)** *(lien partenaire)*

---

## Structure du dépôt & Open Data

- `index.html` — Application web statique complète (HTML/CSS/JS, sans dépendance serveur, hébergée sur GitHub Pages).
- `bareme-crypto-fr.json` — Barème et paramètres fiscaux 2027 structurés en JSON (`v2027.2`), librement réutilisables.
- `sitemap.xml` & `robots.txt` — Configuration d'indexation pour les moteurs de recherche.

---

## Avertissement

Projet maintenu par **Julien Marchand (BarèmeCrypto)**. Les calculs, seuils et informations présents dans ce dépôt et sur le site associé sont fournis à titre purement indicatif et pédagogique. Ils ne constituent ni un conseil juridique, ni un conseil fiscal personnalisé. En cas de situation complexe, consultez les textes officiels (CGI / BOFiP) ou un professionnel qualifié.
