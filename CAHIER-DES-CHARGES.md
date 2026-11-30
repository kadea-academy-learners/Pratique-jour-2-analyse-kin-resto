# Cahier des charges — Kin Resto Livraison

*Rédigé par l'équipe de Kin Resto, à l'attention de l'équipe technique.*

## Le projet

Kin Resto recense déjà les bonnes tables de Kinshasa. Nous voulons maintenant permettre à nos visiteurs de commander leurs plats en ligne et de se faire livrer à domicile, dans toutes les communes de la ville.

## Les clients

Kin Resto Livraison permet à un **client** de commander des plats dans les **restaurants** partenaires et de se faire livrer chez lui. Un client s'inscrit avec son nom, son adresse e-mail et un ou plusieurs numéros de téléphone (beaucoup de Kinois ont un numéro Vodacom et un numéro Airtel). Deux clients ne peuvent pas utiliser la même adresse e-mail.

Un client peut enregistrer plusieurs adresses de livraison : maison, bureau… Une adresse comprend la commune, le quartier, l'avenue, le numéro et un point de repère (« en face de l'église »), car beaucoup de rues n'ont pas de numéro visible.

## Les restaurants et leur carte

Chaque restaurant a un nom, un téléphone, une commune et des horaires d'ouverture. Il propose une carte de **plats** : chaque plat a un nom, une description, un prix en francs congolais et appartient à une **catégorie** (entrée, plat principal, dessert, boisson). Un plat peut être momentanément indisponible (« plus de capitaine aujourd'hui ») sans être retiré de la carte.

## Les commandes

Une **commande** est passée par un client, dans un seul restaurant, à une date et une heure précises. Elle contient un ou plusieurs plats, chacun avec une quantité (par exemple : 2 poulets mayo et 3 jus de gingembre).

Le restaurant change ses prix de temps en temps : le prix facturé doit rester celui du jour de la commande, même si le prix du plat change ensuite.

La commande a un statut (reçue, en préparation, en livraison, livrée, annulée), une adresse de livraison choisie parmi celles du client, un mode de paiement (espèces ou mobile money) et des frais de livraison qui dépendent de la commune de livraison. Le client veut voir le total à payer avant de valider.

## La livraison

Les **livreurs** ont un nom, un téléphone et l'immatriculation de leur moto. Quand une commande est prête, elle est confiée à un livreur ; un livreur effectue beaucoup de livraisons dans la journée.

## Les avis

Après une commande livrée, le client peut laisser un **avis** sur le restaurant : une note de 1 à 5 et un commentaire, datés. Les avis s'affichent sur la page du restaurant.
