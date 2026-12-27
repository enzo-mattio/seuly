![Seuly : le site qui fait entrer vos clients chez vous](images/seuly.png)

# Seuly

*[Read this in English](README.en.md)*

Seuly crée, héberge et fait vivre le site internet des artisans, des commerces et des cabinets. Le client reçoit un
site rapide, à son image, et un espace pour tout gérer depuis son téléphone : demandes de devis, rendez-vous,
réservations, textes et photos.

Le code est privé. Cette page présente le produit : ce qu'il fait, comment il est construit et où il en est.

> Les entreprises, les clients et les prix visibles sur les captures sont inventés. Les écrans, eux, sont ceux du
> produit.

## À quoi ça ressemble

Un même outil, des sites qui ne se ressemblent pas : un menuisier à gauche, un produit unique à droite.

| Atelier Durand, menuisier | Nébuleuse, une lampe |
|---|---|
| ![Accueil du site d'un menuisier](images/site-artisan.webp) | ![Accueil du site d'un produit unique](images/site-produit.webp) |

Sur téléphone, là où arrivent la plupart des demandes :

| Demander un devis | Prendre rendez-vous | Réserver du matériel | L'espace du gérant |
|---|---|---|---|
| ![Première étape d'une demande de devis](images/devis.webp) | ![Choix d'un jour et d'un créneau](images/rendez-vous.webp) | ![Réservation de deux canoës pour deux jours](images/reservation.webp) | ![Accueil de l'espace du gérant](images/espace-gerant.webp) |

## Ce que le site fait pour les visiteurs

- **Demander un devis** en quelques étapes, photos jointes, sans créer de compte.
- **Prendre rendez-vous** sur les heures vraiment libres, recevoir un rappel, déplacer ou annuler soi-même.
- **Louer ou réserver** du matériel ou un séjour, avec les places restantes jour par jour, un acompte ou le paiement
  complet sur la page sécurisée d'un prestataire.
- **Retrouver ses réservations** par un lien reçu par e-mail, sans mot de passe.
- **Vérifier sa commune**, comparer un avant et un après, lire les tarifs, les garanties et les avis datés.

![Comparaison avant et après d'un chantier](images/avant-apres.webp)

## Ce que le gérant fait depuis son espace

- **Répondre aux demandes** : appeler, écrire, noter, confier à un collègue.
- **Modifier son site** : 25 types de sections, un brouillon, un aperçu, puis « Publier ». Chaque version est gardée et
  peut être restaurée.
- **Changer l'apparence** : couleurs, polices et ambiances, avec un avertissement si un texte devient difficile à lire.
- **Suivre son matériel et son agenda** : qui a pris quoi, jour par jour.
- **Voir sa fréquentation**, sans cookie ni bandeau.
- **Travailler à plusieurs**, avec quatre rôles.

![Planning des canoës et des kayaks sur une semaine](images/planning.webp)

## Ce que l'agence pilote

Une seule installation fait vivre tous les sites.

- **Trois modèles de départ** : artisan du bâtiment, cabinet ou service, produit unique.
- **La recette** : le client relit son site à une adresse que Google n'indexe pas, et signale un défaut depuis la page.
- **La mise en ligne** est refusée tant qu'une information obligatoire manque, mentions légales comprises.
- **La collecte des contenus** par un lien privé, que le client remplit à son rythme.
- **L'archive d'un site** s'exporte et s'importe, textes et photos compris.

## Trouvé par Google, compris par les assistants

Chaque page est écrite d'avance en HTML : elle s'affiche vite et se lit sans JavaScript. Le site produit lui-même son
plan (`sitemap.xml`), ses données structurées, un fichier `llms.txt` et une version Markdown des pages pour les
assistants comme ChatGPT. Le client choisit ce que les robots d'IA ont le droit de lire. Chaque prestation a sa
propre page, avec les questions que posent vraiment les clients.

## Comment c'est construit

```mermaid
flowchart LR
    V([Visiteur]) --> C[Caddy<br/>https et routage]
    G([Gérant, agence]) --> C
    C --> S[(Pages HTML<br/>une version par publication)]
    C --> A[Application<br/>d'administration]
    C --> F[Fonctions Deno<br/>demandes, rendez-vous, réservations]
    A --> F
    F --> D[(PostgreSQL<br/>règles et permissions en SQL)]
    F -- « Publier » --> P[Service de publication<br/>prérendu React]
    D --> P
    P --> S
    F --> M[Serveur d'e-mails]
    F -. page de paiement .-> X[Prestataire de paiement]
```

| Partie | Choix | Pourquoi |
|---|---|---|
| Sites publics | React 19, TypeScript, Vite, prérendu en HTML | rapides sur un téléphone moyen, lisibles par les moteurs |
| Style | Tailwind CSS 4, thèmes calculés en OKLCH | des couleurs propres à chaque client et des contrastes vérifiés |
| Données | PostgreSQL et Supabase, auto-hébergés | les règles sensibles vivent dans la base, pas dans le navigateur |
| Serveur | fonctions Deno | une seule porte d'entrée pour écrire, chaque droit revérifié en base |
| Paiement | page hébergée par le prestataire, compte marchand du client | aucune carte ne passe par Seuly, et l'agence n'encaisse rien |
| Réservation | application installable (PWA), lisible hors connexion | sur la route, le réseau manque souvent |
| Traduction | LibreTranslate, auto-hébergé | les textes ne partent chez personne |
| Hébergement | Docker et Caddy, sur un serveur en France | aucun service tiers, sauf le paiement |

Le serveur se pilote avec une commande maison : installer, déployer, republier, sauvegarder, restaurer. Un déploiement
qui échoue à ses contrôles revient seul à la version précédente.

## Données et sécurité

- **Aucun cookie, aucun traceur publicitaire**, aucune police ni aucun script pris chez un tiers à l'ouverture d'une page.
- **Séparation des clients** vérifiée dans la base à chaque appel.
- **Double authentification** pour l'agence, journal des actions.
- **Données personnelles** : durées de conservation, export et effacement prévus dans l'outil.
- **Sauvegardes** chiffrées chaque nuit, avec un essai de restauration chaque mois.

## Qualité

| Contrôle | Au 27 décembre 2026 |
|---|---|
| Vitesse sur mobile (Lighthouse) | 99 ou 100 sur les sept pages mesurées sur le serveur, le 26 décembre 2026 |
| Accessibilité | contrôle automatique des pages et de l'espace du gérant, parcours au clavier |
| Tests unitaires | plus de 4 200 |
| Vérifications de la base | plus de 2 800 |
| Tests des fonctions serveur | plus de 400 |
| Scénarios dans un vrai navigateur | plus de 200 |

Avant une livraison, l'installation complète est rejouée sur une copie du serveur : déploiement, panne, retour en
arrière et restauration.

## Où en est le projet

- **Fait** : sites, espace du gérant, devis, rendez-vous, réservation, hébergement. Les premiers sites sont en recette.
- **En cours** : l'application de réservation installable.
- **À venir** : les premières ouvertures au public, et le paiement avec de l'argent réel. Il n'a été essayé
  jusqu'ici qu'avec un paiement fictif.

## Auteur

[Enzo Mattio](https://github.com/enzo-mattio), développeur full-stack et DevOps. Pour en parler ou voir une
démonstration, mes coordonnées sont sur mon profil.

© 2026 Enzo Mattio. Tous droits réservés sur les textes, les images et la marque Seuly.
