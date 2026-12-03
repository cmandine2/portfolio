---
published: true
updated: 2026-12-03
summary:
  - Ton journal reste sur ton iPhone. Je n'ai aucun serveur à moi, aucun compte à te demander, aucun accès à ton journal.
  - Aucune publicité, aucun suivi publicitaire.
  - Les statistiques d'usage et les rapports de plantage (Firebase, de Google) sont facultatifs, désactivés par défaut, et ne contiennent ni donnée de santé ni contenu de ton journal.
  - Les données de l'app Santé sont seulement lues, jamais modifiées.
  - La sauvegarde dans ton iCloud est facultative et désactivée tant que tu ne la choisis pas.
  - L'analyse et l'IA fonctionnent sur ton appareil.
---

## Qui est responsable

Acalme (iPhone, Apple Watch et widgets) est éditée par Amandine Cousin, qui vit avec le syndrome des jambes sans repos (SJSR) et a créé l'app pour ses propres nuits. Contact : [contact@amandinecousin.com](mailto:contact@amandinecousin.com).

Comme je n'ai accès ni à ton journal ni à tes données de santé (voir plus bas), je ne les « collecte » pas au sens de la réglementation : elles sont traitées sur ton appareil, sous ton contrôle. La seule collecte concerne les statistiques d'usage et les rapports de plantage, si tu les acceptes.

## Les données que l'app utilise

Ce que tu saisis dans l'app (ton journal) :

- heures de coucher, de réveil, éveils, siestes et levers ;
- impatiences (heure, intensité, membres concernés) ;
- facteurs de ta journée (habitudes) et notes libres ;
- traitements et doses que tu déclares ;
- résultats du test de sévérité du SJSR ;
- ton nom et ton prénom, si tu les renseignes, uniquement pour l'en-tête de l'agenda de sommeil en PDF.

Ce que l'app lit dans l'app Santé d'Apple, avec ton autorisation, en lecture seule :

- ton sommeil et tes pas (pour analyser tes nuits et repérer les levers nocturnes) ;
- facultativement, tes dates de règles et tes séances de sport (pour les croiser avec tes impatiences).

L'app n'écrit jamais dans Santé. Tu peux retirer l'autorisation à tout moment dans Réglages › Santé › Accès aux données et appareils.

Ce qui est calculé par l'app : les analyses de ton journal, et la phase de la lune (calculée à partir de la date, sans localisation).

L'app n'accède ni à la localisation de ton iPhone, ni à ton identifiant publicitaire, ni à tes contacts, ni à ton appareil photo.

## Où sont stockées tes données

**Sur ton iPhone.** Le journal est enregistré dans l'app. Un espace partagé sur le même appareil permet aux widgets d'afficher tes informations.

**Entre ton iPhone et ton Apple Watch.** Les marqueurs que tu touches sur la montre (coucher, impatiences) sont transmis à ton iPhone par la connexion intégrée à iOS et watchOS.

**Dans ton iCloud, seulement si tu le choisis.** Au premier lancement, l'app te demande si tu veux sauvegarder ton journal dans ton iCloud ; la réponse par défaut est « Cet iPhone seulement ». Si tu acceptes, le journal est copié dans ta base iCloud privée (CloudKit), pour le retrouver si tu changes ou perds ton téléphone. Cette base est liée à ton compte Apple : je n'y ai pas accès. Les données y sont protégées par Apple pendant le transfert et sur ses serveurs. Tu peux changer d'avis dans Réglages › Configuration › « Sauvegarder dans mon iCloud » ; le changement s'applique au lancement suivant.

**La sauvegarde iCloud de l'iPhone.** Si tu as activé la sauvegarde iCloud de ton iPhone dans les réglages d'iOS, iOS peut inclure les données de l'app dans cette sauvegarde. Elle est gérée par Apple, indépendamment de l'app.

## Intelligence artificielle

Les bilans et réponses rédigés de l'onglet Analyse s'appuient, lorsque ton iPhone le permet, sur le modèle de langage intégré à iOS (Apple Intelligence). Apple Intelligence est disponible sur l'iPhone 15 Pro, l'iPhone 15 Pro Max, et sur l'iPhone 16 et les modèles plus récents. Il s'exécute sur ton appareil : ton journal n'est envoyé à aucun serveur pour produire ces textes. Sur un appareil qui ne le propose pas, l'app utilise des textes générés par des règles, également sur l'appareil.

## Statistiques d'usage et rapports de plantage (facultatifs)

Pour savoir comment l'app est utilisée et où elle plante, Acalme peut utiliser Firebase, un service de Google (Google Analytics et Crashlytics). **Rien n'est envoyé sans ton accord** : la question est posée au premier lancement, la réponse par défaut est non, et l'app fonctionne exactement de la même façon si tu refuses.

Si tu acceptes, voici ce qui est envoyé :

- les écrans ouverts (Aujourd'hui, calendrier, Analyse, Réglages) ;
- quelques actions, sans leur contenu : accueil terminé, choix du suivi avec ou sans montre, agenda de sommeil exporté, question posée dans l'onglet Analyse, test de sévérité terminé ;
- ton équipement, en trois valeurs : Apple Watch jumelée, autre montre ou bracelet, ou sans montre. Il est déduit de la présence d'une Apple Watch jumelée et du mode de suivi choisi, jamais lu dans Santé ;
- des informations techniques recueillies par Firebase : modèle de l'appareil, version d'iOS et de l'app, langue, dates et durées d'utilisation, position approximative déduite de l'adresse IP ;
- en cas de plantage, un rapport technique : l'endroit du code concerné et l'état de l'appareil à ce moment ;
- des identifiants aléatoires propres à cette installation, qui ne sont ni ton identifiant publicitaire ni l'identifiant de ton appareil.

**Jamais envoyés :** tes données de santé, tes impatiences, ton sommeil, tes traitements, tes scores et réponses au test, tes notes, ton nom, le texte de tes questions.

Ces données servent uniquement à corriger et améliorer l'app, sur la base de ton consentement. Google les traite pour mon compte, éventuellement hors de l'Union européenne, notamment aux États-Unis, avec les garanties prévues par le RGPD ([confidentialité et sécurité dans Firebase](https://firebase.google.com/support/privacy)).

Les rapports de plantage sont conservés 90 jours avant le début de leur suppression. Les données d'usage détaillées sont conservées 14 mois au plus ; des statistiques globales, qui ne désignent personne, peuvent être gardées plus longtemps.

Tu peux changer d'avis à tout moment dans Réglages › « Améliorer Acalme » › « Partager mon usage de l'app ». Le retrait arrête la collecte, efface les rapports pas encore envoyés et réinitialise l'identifiant de mesure. « Supprimer toutes mes données » retire aussi ton accord.

## Partage avec des tiers

Je ne vends et ne loue aucune donnée. Le seul outil tiers de mesure dans l'app est Firebase, et seulement avec ton accord (voir ci-dessus). L'app ne contient ni publicité ni suivi d'une app ou d'un site à l'autre.

- Les exports (par exemple l'agenda de sommeil en PDF) sont créés à ta demande ; ils vont là où tu choisis de les envoyer, par exemple ton médecin.
- Certains écrans proposent des liens vers des sources médicales publiques (ameli, PubMed, etc.). Ils s'ouvrent dans ton navigateur, et ces sites ont leurs propres règles.
- Apple traite ce qui relève de ses services (App Store, TestFlight, iCloud, Santé) selon sa propre politique de confidentialité.

## Durée de conservation et suppression

Tes données sont conservées tant que tu les gardes dans l'app. Tu peux supprimer des saisies une par une, ou tout effacer d'un coup, à tout moment : Réglages › « Mes données » › « Supprimer toutes mes données ». C'est définitif. Si la sauvegarde iCloud est activée, l'app demande aussi l'effacement de la copie dans iCloud. Le détail de ce qui est effacé, et de ce qui ne l'est pas (par exemple les données de l'app Santé), est dans la [page de support](/fr/projects/acalme/support/).

Désinstaller l'app supprime les données locales de l'appareil. La durée de conservation des statistiques et des rapports de plantage est indiquée plus haut. Si tu désinstalles l'app sans avoir utilisé ce bouton, la copie dans ton iCloud reste jusqu'à ce que tu la supprimes : Réglages iOS › ton nom › iCloud › Gérer le stockage › Acalme.

## Tes droits

Conformément au RGPD, tu disposes d'un droit d'accès, de rectification, d'effacement, de portabilité, de limitation et d'opposition. Comme ton journal est sur ton appareil (et dans ton iCloud si tu l'as choisi), tu exerces ces droits directement en le consultant, le modifiant ou le supprimant. Pour les statistiques et les rapports de plantage, tu peux retirer ton accord à tout moment dans les Réglages ; ils ne portent ni ton nom ni ton adresse e-mail, et je ne peux en général pas retrouver les tiens parmi les autres. Tu peux tout effacer à tout moment dans l'app, sans me le demander (voir « Durée de conservation et suppression »). Pour toute question, écris-moi à [contact@amandinecousin.com](mailto:contact@amandinecousin.com). Tu peux aussi saisir la CNIL ([cnil.fr](https://www.cnil.fr)).

## Ce n'est pas un dispositif médical

Acalme t'aide à observer et à documenter tes nuits. Elle ne pose aucun diagnostic, ne recommande aucun traitement et ne remplace pas l'avis d'un professionnel de santé. Parle à ton médecin avant toute décision médicale.

## Modifications

Si cette politique change, la date ci-dessus sera mise à jour, et l'app t'en informera si le changement touche à l'usage de tes données.
