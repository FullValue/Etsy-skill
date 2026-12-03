# 07 — Conformité, risques et multi-boutiques

Lire ce fichier dès qu'une question touche à : plusieurs boutiques, proxys et navigateurs anti-détection, bannissement, vérification d'identité, justificatifs, déclaration « fait main », produits de marque, ou recrutement.

## 1. Ce que dit (et fait) la formation, et où sont les risques

| Pratique enseignée | Risque | Position du skill |
|---|---|---|
| Revendre en dropshipping depuis la Chine sur Etsy | Les règles d'Etsy (*Creativity Standards*) exigent que l'objet soit fait, conçu ou sélectionné (vintage, fournitures) par le vendeur. **La revente pure n'y est pas autorisée.** Le formateur le reconnaît (« en théorie, pas le droit au dropshipping ») | Expliquer la méthode, mais **toujours signaler le risque de fermeture** et proposer les variantes conformes (voir §2) |
| Cocher « **I did** » / « assembled from purchased parts » pour un produit acheté tel quel | Fausse déclaration au regard des règles d'Etsy : motif de suspension | **Ne pas conseiller de déclarer faussement.** « Another company or person » + *production partner* n'est honnête **que si l'utilisateur a réellement conçu le produit**. **Pour une revente pure, aucune option n'est conforme** : le dire clairement, c'est le cœur du risque du modèle. L'utilisateur décide en connaissance de cause |
| « Ship from » = pays de l'utilisateur alors que le colis part de Chine | Inexactitude vis-à-vis de l'acheteur et d'Etsy ; source de litiges (« je pensais que ça venait de France ») | Le signaler. Indiquer des délais réalistes |
| Écrire « handmade », « forgé à la main », « cuir », « cachemire »… | Publicité mensongère, litiges, bannissement | Ne décrire que **la réalité du produit** (le formateur insiste lui-même sur ce point) |
| Plusieurs boutiques « isolées » (un e-mail, une IP par proxy, un profil AdsPower ou Dolphin Anty, une carte et un IBAN par boutique) | Etsy peut relier les comptes et **fermer toutes les boutiques liées** ; frais d'ouverture et fonds perdus (expérience du formateur : 3 boutiques sur 6 rebannies) | Décrire le principe et les risques. **Ne pas aider à contourner une suspension** existante. Recommander de vérifier la politique Etsy en vigueur sur les boutiques multiples |
| Proxy : historiquement ISP (IPRoyal, Infatica), puis **résidentiel ou mobile** après le bannissement (live 3) ; IPRoyal sub-user par boutique, sticky IP ; AdsPower ou Dolphin Anty (WebRTC « Replace », pays du profil = pays du proxy, synchronisation cloud) ; chauffage et parcours « naturel » jusqu'à Etsy ; ne jamais ouvrir la boutique hors profil | Outils légaux, mais utilisés ici pour éviter la détection | Documenté dans le dossier de formation (module 9, lives 1, 3, 4 et 5). Le skill peut l'expliquer, **sans garantie** et avec l'avertissement ci-dessus |
| Inventer une excuse pour un retard (« j'étais à court de boutons ») | Tromperie du client | Explication honnête et nouvelle date |
| Conseils d'investissement personnel (ETF, Bitcoin) donnés en live | Hors sujet ; pas un conseil professionnel | **Non repris** |
| **Modifier une facture** (Acrobat, Canva) pour faire un justificatif d'adresse | **Faux et usage de faux** (art. 441-1 du Code pénal) | **Refuser.** Proposer des adresses et des entités réelles et distinctes (société, domiciliation légale) |
| Acheter des comptes e-mail ou Facebook (G2A, AccsMarket…) | Comptes souvent volés ; bannissements | **Ne pas recommander** |
| Ouvrir une boutique avec **le passeport ou l'identité d'un proche** | Prête-nom ou usurpation d'identité ; interdit par Etsy | **Refuser.** Chaque boutique doit être au nom de son vrai titulaire (personne ou société) |
| Ouvrir chaque nouvelle boutique au nom d'une **société** (LTD britannique, LLC américaine) | Légal, si la société est réelle, déclarée, et la fiscalité respectée (résident français : dividendes à la flat tax de 30 %…) | Possible ; **renvoyer vers un expert-comptable** pour le montage |
| Contourner Upwork (WhatsApp via un Google Doc supprimé), contourner un bannissement SHEIN | Violation de conditions d'utilisation, fermeture définitive | **Ne pas recommander** |
| « Privilégier les femmes » au recrutement | **Discrimination à l'embauche** (art. 225-1 du Code pénal, L1132-1 du Code du travail) | **Ne pas reprendre.** Sélectionner sur les tests |
| Reprendre un produit digital concurrent en changeant le nom | Contrefaçon (droit d'auteur) | Créer des produits originaux |
| Produits sous licence (personnages, marques) | Bannissement direct, contrefaçon | **Jamais** |

### Retour d'expérience : le « ban de la mort » du formateur (lives 3 et 4)
- Les **4 boutiques** du formateur, dont la meilleure, ont été suspendues en même temps. 5 ventes ont été remboursées d'office (dont 2 de plus de 300 € déjà expédiées). Sur 6 boutiques recréées ensuite, 3 sont retombées.
- Causes qu'il suppose : **fuite DNS** ou connexions **hors proxy**, même identité et même société derrière tout, **score de confiance** abaissé par les **retards BuckyDrop** et quelques **litiges**.
- Sa réponse : proxys **résidentiels** (≈ 25 Go, ≈ 50 $ par mois et par boutique) ou mobiles au lieu de l'ISP, création de compte en 48 h, SAV irréprochable. Il reconnaît que le dropshipping reste « à risque selon leurs CGV ».
- Après un bannissement : bloquer les cartes enregistrées, annuler les commandes fournisseurs en cours (Etsy rembourse les clients), l'argent en réserve arrive ≈ 6 mois plus tard ; l'appel a peu de chances d'aboutir.
- **Leçon pour l'utilisateur** : chiffrer ce risque (frais d'ouverture, proxys, fonds bloqués, stock payé) avant de multiplier les boutiques, et ne jamais engager plus que ce que l'on peut perdre sur des boutiques jeunes.

## 2. Variantes plus conformes à proposer

- **Print-on-demand** de designs originaux (Etsy-friendly) : `06-pod-digital.md`.
- **Produits digitaux originaux.**
- **Produits conçus par vous** (design, personnalisation, assemblage réel) fabriqués par un *production partner* déclaré.
- **Boutique Shopify ou autre canal** pour la revente pure en dropshipping.
- **Une boutique Etsy bien tenue** plutôt que dix fragiles : la formation montre que le volume vient aussi de la régularité et de l'ancienneté.

## 3. Bonnes pratiques anti-bannissement (légitimes, citées par la formation)

- Expédier **à temps** et **reporter le suivi**. Les commandes non expédiées sont une cause de bannissement.
- **Photos retravaillées**, jamais copiées telles quelles depuis un concurrent.
- **Aucune licence ou contrefaçon.**
- **Rythme de publication progressif** (1 à 2 par jour le premier mois).
- **Changements progressifs** (niche, logo, bannière, suppressions).
- Toujours rembourser en cas de perte, et répondre vite et poliment.
- **Rester en low ticket** tant que la réserve de paiement s'applique.

## 4. Fiscalité (évoquée par la formation)

- La micro-entreprise suffit pour démarrer. Au-delà du plafond de CA, passer en société.
- Une compta **par article** sert à savoir ce qui rapporte vraiment (le CA n'est pas le bénéfice).
- Pour toute question fiscale ou juridique précise, renvoyer vers un expert-comptable : le skill ne remplace pas un conseil professionnel.
