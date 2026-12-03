# Etsy Dropshipping (méthode + conformité halal) — skill Claude

Un skill pour Claude qui transforme Claude en assistant expert pour **lancer, faire tourner et déléguer des boutiques Etsy en dropshipping**, avec un **mode de conformité halal (Bay' as-Salam)** appliqué par défaut.

Il couvre :
- **Niches et produits** : validation avec EverBee et Google Trends, critères pour lancer ou abandonner, saisonnalité.
- **Sourcing et commandes** : BuckyDrop, Taobao, Pinduoduo, Temu, suivi des colis, Nouvel An chinois, retours.
- **Boutique et listings** : création, réglage de chaque champ, photos, SEO, tags, profil de livraison, rythme de publication.
- **Prix et promotions** : lancement au prix de revient, calcul de marge, réserve de paiement d'Etsy.
- **Équipe** : recruter et former des assistants virtuels, procédures, messages SAV, superviseur.
- **Conformité** : règles d'Etsy, risques, et **règles du Bay' as-Salam** (description complète, délai de livraison connu, paiement intégral, garantie assumée, pas d'istisnâ', aucune tromperie).
- **Templates** : prompts pour titre, description, alt text et photos, messages au client, annonce de recrutement.

> Ce skill synthétise une formation au dropshipping Etsy et deux documents sur le Bay' as-Salam. Il ne remplace ni un avis juridique ou fiscal, ni un avis religieux : pour un cas précis, adressez-vous à un professionnel ou à un savant. **Le dropshipping depuis la Chine va à l'encontre des règles d'Etsy** et peut entraîner la fermeture des boutiques : le skill le rappelle à chaque fois que c'est pertinent.

## Installation

### Sur Claude.ai (web, desktop, mobile)
1. Télécharge **`etsy-dropshipping.zip`** depuis ce repo (clic sur le fichier, puis *Download raw file*).
2. Sur Claude.ai : **Paramètres → Capacités → Skills → Importer un skill**, puis choisis le zip.
3. Active le skill. Il se déclenche tout seul dès que tu parles d'Etsy, de niche, de listing, de BuckyDrop, de dropshipping halal…

*(Les skills doivent être activés pour ton compte ou ton organisation : Paramètres → Capacités.)*

### Sur Claude Code
```bash
git clone https://github.com/FullValue/Etsy-skill.git
mkdir -p ~/.claude/skills
cp -R Etsy-skill/etsy-dropshipping ~/.claude/skills/
```
Redémarre Claude Code : le skill `etsy-dropshipping` apparaît dans la liste.

## Exemples de demandes

- « J'ai repéré des suncatchers à 6 $ sur AliExpress, est-ce une bonne niche ? Fais-moi le listing complet. »
- « Calcule mon prix de lancement : coût 12 $ livré aux États-Unis, je veux 50 % de marge. »
- « Mon listing est-il conforme au Bay' as-Salam ? » (colle ta description)
- « Écris l'annonce pour recruter une assistante philippine qui fera les photos et les listings. »
- « Le Nouvel An chinois arrive, qu'est-ce que je dois changer sur ma boutique ? »

## Contenu

```
etsy-dropshipping/
├── SKILL.md                         # méthode, feuille de route, chiffres repères, règles
└── references/
    ├── 01-niches-produits.md
    ├── 02-sourcing-commandes.md
    ├── 03-boutique-listings-photos.md
    ├── 04-prix-promotions.md
    ├── 05-equipe-delegation.md
    ├── 06-pod-digital.md
    ├── 07-conformite-risques.md
    ├── 08-conformite-halal.md       # Bay' as-Salam appliqué à Etsy
    └── templates.md
```
