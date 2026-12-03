# 04 — Prix, promotions, marges et réserve de paiement

Sources : modules 7 et 8, lives 1 et 4. **Le live 4 (le plus récent) modifie la stratégie de prix de lancement.**

## 1. Deux stratégies de prix (la plus récente l'emporte)

### A. Stratégie actuelle (live 4) : lancement au point mort, puis hausse
Le formateur la tient de vendeurs à plus de 100 k$/an, qui l'ont testée en A/B :
1. **Publier au prix de revient (break-even)**, nettement sous la concurrence. On vend 2 à 3 fois plus vite, et **ce sont les ventes qui font entrer dans l'algorithme** (Etsy met en avant les vendeurs qui prouvent qu'ils vendent).
2. **À chaque vente, monter le prix de 3 à 5 $.**
3. Objectif : **au minimum 50 % de bénéfice**, puis continuer à monter jusqu'à ce que les ventes ralentissent. Le prix juste se trouve là.
4. S'applique **aux boutiques neuves** et aux **listings qui floppent** des boutiques existantes : par exemple 5 anciens listings par jour passés au point mort, plus 5 nouveaux publiés au point mort. **Pas tout d'un coup.**
5. La règle « +3 à 5 $ à chaque vente » se délègue à la personne SAV.

> **Mode halal (`08-conformite-halal.md`)** : la stratégie A (point mort, puis hausse) est compatible. La stratégie B (prix gonflé pour afficher une remise permanente) est une **ruse sur le prix** : **à écarter**. Les promotions doivent porter sur un prix réellement pratiqué et être réellement temporaires. Les offres de relance (merci, panier, favori) sont de vraies remises et restent possibles.

### B. Stratégie initiale (module 7) : prix gonflé + sale permanente
- Prix affiché **gonflé** pour absorber une **sale permanente de 25 à 40 %** (exemple : affiché 100 $ à −30 %, donc 70 $).
- Viser **×4** sur le coût. Se placer un peu sous le concurrent (50 $ → 40-45 $) sans brader.

**Combinaison possible** : lancer au point mort *après* remise, puis remonter le prix de base tout en gardant la sale permanente.

### C. Combiner point mort + sale + offres sans passer à perte
Les offres automatiques (merci, panier abandonné, favori : 10 à 15 %) **se cumulent** avec la sale. Calculer le point mort sur **le pire cas** :
```
Prix affiché de lancement = coût total livré US ÷ [(1 − sale) × (1 − offre max) × (1 − 0,13)]
Exemple : coût 10 $, sale 30 %, offre 15 % → 10 ÷ (0,70 × 0,85 × 0,87) ≈ 19,30 $ → afficher 19,99 $
```
Variante : n'activer les offres automatiques **qu'après** les 3 à 5 premières hausses de prix.

## 2. Promotions à activer (Marketing → Sales and discounts)

| Offre | Réglage |
|---|---|
| **Sale permanente** sur tous les listings | −25 à −40 %. Créée **par mois** (« July Sale », du 1er au 1er) ou **chaque jour** (compte à rebours affiché ; pas de grande différence constatée). **Mode halal : à écarter** : promotion « limitée » qui ne s'arrête jamais et compte à rebours relancé chaque jour = fausse urgence (`08` §9). Seulement de vraies promotions ponctuelles |
| **Thank you offer** (après achat) | ≈ 10 % |
| **Abandoned cart** | ≈ 10 à 15 % |
| **Favorited item** | ≈ 10 à 15 % |
| **Encourage bigger orders** | −10 % dès 2 ou 3 articles, ou dès un montant (articles à 50 $ → seuil 100 $) |
| **Bundle** (« listings together for less ») | 3 articles qui vont ensemble |
| Codes promo manuels | Peu utilisés |

Ces offres **se cumulent** avec la sale : le prix doit absorber l'ensemble.

## 3. Calculer la marge (à faire pour chaque produit)

```
Prix encaissé      = prix affiché × (1 − sale) × (1 − relance éventuelle)
Frais Etsy         ≈ 6,5 % transaction + ≈ 3 % + 0,25 $ paiement + 0,20 $ listing (+ 15 % Offsite Ads si la vente en vient)
                     → le formateur arrondit à ≈ 13 % au total
Coût total         = produit + livraison (BuckyDrop ou fournisseur) + services (photo, étiquettes) + éventuelle assurance non facturée
Bénéfice           = prix encaissé − frais Etsy − coût total
Objectif           = bénéfice ≥ 50 % du prix encaissé (≈ prix encaissé ≥ ×2,3 le coût total, frais Etsy compris)
```
*Repère unique à utiliser : **≥ 50 % de bénéfice sur le prix encaissé** (live 4). Les autres formules de la formation (×2,5-3 après remise, ×4 dans le module 7) disent à peu près la même chose de façon plus approximative.*
Toujours calculer **pour une livraison aux États-Unis** (la plus chère). Un calculateur de profit Etsy existe dans le Skool de la formation. *Les frais Etsy évoluent : les vérifier sur etsy.com/legal/fees.*

**Exemple** : coût 20 $ livré. Affiché 95 $, sale −30 %, encaissé 66,50 $, frais ≈ 8,60 $, bénéfice ≈ 37,90 $ (≈ 57 %).

## 4. ⚠️ Réserve de paiement : commencer en « low ticket »

- Les **boutiques neuves** voient leurs fonds **retenus** (versement à la livraison ou après ≈ 40 jours).
- Retour d'expérience du formateur : niche à 300-400 $ (coût 150-200 $). Le compte a été **banni alors que les commandes BuckyDrop étaient payées et expédiées**. **Argent bloqué, et Etsy a remboursé les clients** : plusieurs centaines d'euros perdus.
- **Règle** : sur une boutique neuve, **articles ≤ 50 à 80 € (100 € maximum)** tant que la réserve n'est pas levée (≈ 1 à 3 mois, ≈ 90 jours ; **à vérifier sur le tableau de bord Etsy Payments**).
- Pour du **high ticket** : attendre la levée de la réserve, soit sur une boutique gardée en attente, soit en faisant évoluer progressivement une boutique low ticket.

## 5. Changer de niche ou de positionnement sur une boutique existante

C'est possible, **mais progressivement** (tout changer d'un coup est un signal de bannissement) :
1. arrêter de publier dans l'ancienne niche, ne publier que la nouvelle ;
2. jour 1 : nouveau logo ; jour 2-3 : nouvelle bannière ;
3. supprimer **lentement** les anciens listings.
