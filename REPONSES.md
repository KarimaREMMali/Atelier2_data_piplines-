# Atelier 2 : réponses aux questions

Karima REMMALI

## 1. Écrire les corrections dans le brut ?

Le brut ne serait plus la trace fidèle de ce que la source a envoyé. Au rechargement d’un lot, l’atelier 1 remplace ses lignes : la correction disparaîtrait sans avertissement. On ne pourrait plus non plus recalculer ni justifier l’ancienne valeur. Avec corrections.csv, la correction survit et reste signée.

## 2. Pourquoi comparer à la dernière valeur publiée ?

Une valeur reçue peut être fausse : après un zéro, la valeur correcte du lendemain paraîtrait anormale. La valeur publiée est une référence déjà contrôlée. Après un lot retenu, la comparaison se fait avec la publication précédente, donc sur plus d’un jour : un avertissement légitime mais sans erreur reste possible.

## 3. Le seuil de 10 % pour l’Excel du HCP ?

Il est trop laxiste : sur 593 lignes, il laisse passer jusqu’à 59 rejets. Je propose 2 % pour hcp_cpi et 10 % pour bam, dans une section [publication.max_reject_rate_by_source]. L’audit doit alors lire la valeur de la source, avec 10 % par défaut : c’est une petite modification de publish.py.

## 4. Quand inverser la priorité Excel et note PDF ?

Quand la note publie une révision plus récente que l’Excel, ou quand l’extraction de l’Excel est connue comme erronée. La décision se prend dans la colonne priority de reference/series.csv, puis on reconstruit avec --rebuild, sans toucher au code.

## 5. Fraîcheur de 92 jours pour l’Excel ?

Le lot, en retard de 246 jours, serait retenu. L’indice national perdrait les mois que seul l’Excel fournit ici, de décembre 2025 à mars 2026. La retenue ne serait pas justifiée pour un fichier diffusé rarement : le seuil doit suivre le rythme de publication de la source.

## 6. Une source figée pendant trente jours ?

Elle relève de la fraîcheur. Je la classerais en avertissement, car certaines valeurs, comme un taux directeur, restent stables normalement. Elle pourrait devenir bloquante pour les seuls cours de change.

## 7. Les deux quarantaines sont-elles nécessaires ?

Oui. Celle de l’atelier 1 refuse un lot qui ne peut pas être lu correctement à l’entrée. Celle de l’atelier 2 isole des lignes lisibles mais fausses ou inconnues, détectées avec des règles métier. La première protège le format, la seconde le contenu.

