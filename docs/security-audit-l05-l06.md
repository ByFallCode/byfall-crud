# BYFALL CRUD — SECURITY DEPENDENCY AUDIT REPORT

**SECURITY AUDIT VALIDÉ LOCALEMENT** · L05/L06-SIMPLIFY · 31 décembre 2026

Les audits du lock corrigé et des dépendances installées ne signalent plus aucun avis connu à la date de la vérification. Les résultats ci-dessous proviennent des essais locaux. Pour le résultat distant, consulter le [workflow Tests du commit concerné](https://github.com/ByfallCode/byfall-crud/actions/workflows/tests.yml).

## Point de départ

Branche `main` propre, alignée sur `origin/main` au début du contrôle. Commit `44df46e33b7e8e8df39f645bfda5583c74f1d27a` — refactor: simplify API foundation installation.

| Périmètre Composer | Avis avant | Paquets avant | Avis après |
|---|---:|---:|---:|
| Lock entier | 90 | 15 | 0 |
| Lock sans développement | 89 | 14 | 0 |
| Développement exclusivement | 1 | 1 | 0 |

Le total comprend 15 avis élevés, 58 moyens, 17 faibles et aucun critique. Il compte les entrées par paquet, y compris lorsqu’une même CVE touche plusieurs composants. L’avis propre au développement concerne symfony/yaml et sa gravité est élevée. Les périmètres ne s’additionnent pas.

## Origine et portée

- Le lock figeait notamment Laravel 12.69.2 et plusieurs composants Symfony 7.4.17 à 7.4.19 désormais visés. Les 15 noms signalés sont transitifs. Aucun avis initial ne vise directement un nom du manifeste. Les 29 entrées Laravel couvrent notamment la validation, les requêtes JSON, les proxys et Eloquent.
- Le manifeste demande huit composants Illuminate. Testbench 10.12.0 et Workbench demandent Laravel complet. Le framework remplace les composants à sa propre version via `self.version`. Il satisfait donc aussi les exigences de production et figure dans l’audit sans développement. La liste de production du lock du dépôt ne décrit pas nécessairement celle d’un client. [Sémantique de replace dans Composer](https://getcomposer.org/doc/04-schema.md#replace)
- L’interrogation des [avis Packagist](https://packagist.org/apidoc#list-security-advisories) pour les huit composants séparés n’a pas renvoyé d’avis sur leurs branches 12/13. L’absence d’un avis publié sous un nom Illuminate ne prouve pas l’innocuité du code partagé. Les seuils sont alignés sur les correctifs du framework. L’ancien minimum 13.32.0 exposait également à PKSA-d6ry-5qks-bts3, spécifique aux versions supérieures à 13.19.0 et inférieures à 13.45.0, hors des 90 entrées du lock Laravel 12.
- Testbench et PHPUnit sont des dépendances directes de développement. Collision est transitif. Aucun avis sur leurs versions installées. Testbench introduit notamment YAML. PHPUnit 12.5.21 était admis par les contraintes, avec deux entrées Packagist PKSA-qccq-2pht-gg3w et PKSA-5jz8-6tcw-pbk4. L’ancien minimum 12.5.8 n’est pas visé par ces deux entrées. Le nouveau seuil 12.5.22 évite cette version intermédiaire. La branche 11 reste à partir de 11.5.50.
- Les risques décrits ci-dessous sont conditionnels. La présence d’un paquet n’établit ni exploitation ni compromission. Les règles générées, les requêtes HTTP et la validation de clés étrangères sont des surfaces pertinentes. Les services optionnels de l’hôte, notamment le courrier et les caches, exigent une vérification dans chaque application.

## Résolution et modifications

Les commandes initiales ont été `git status`, `git log -1`, `composer validate --strict`, `composer show --locked`, `composer show --format=json`, `composer outdated --direct`, `composer audit --locked`, sa variante `--format=json` et sa variante `--no-dev`. Les audits initiaux ont renvoyé le code 1. Le manifeste était valide. Testbench 10.15.1 et PHPUnit 11.5.58 étaient disponibles, sans nécessité de les imposer au lock de développement.

Pour chacun des 15 paquets, les commandes `composer why`, `composer show <paquet> --all --format=json` et `composer prohibits <paquet> <version>` ont servi à vérifier les contraintes, les versions publiées et les blocages. Les trois blocages de mise à jour isolée sont détaillés sous Egulias, Guzzle et HttpKernel. Ils ont été résolus par la mise à jour conjointe de leurs dépendances.

```sh
composer update egulias/email-validator guzzlehttp/guzzle guzzlehttp/psr7 laravel/framework league/commonmark nesbot/carbon nette/utils symfony/error-handler symfony/http-foundation symfony/http-kernel symfony/mailer symfony/mime symfony/routing symfony/yaml vlucas/phpdotenv --with-all-dependencies --minimal-changes --dry-run --no-interaction
composer update egulias/email-validator guzzlehttp/guzzle guzzlehttp/psr7 laravel/framework league/commonmark nesbot/carbon nette/utils symfony/error-handler symfony/http-foundation symfony/http-kernel symfony/mailer symfony/mime symfony/routing symfony/yaml vlucas/phpdotenv --with-all-dependencies --minimal-changes --no-interaction --no-progress
```

La simulation a donné le même plan avant et après révision du manifeste. Les 90 avis affichés à la fin de la simulation portaient encore sur l’ancien état. La mise à jour réelle a modifié les 15 paquets visés, doctrine/lexer, guzzlehttp/promises et symfony/polyfill-intl-idn. Elle a ajouté symfony/polyfill-time. Au total, 18 mises à jour, une installation et aucune suppression. Aucun avis ignoré, aucun contrôle de plateforme, de sécurité ou de TLS désactivé. [Commandes Composer](https://getcomposer.org/doc/03-cli.md#update-u-upgrade)

| Fichier | Modification |
|---|---|
| composer.json | Minimum Illuminate 12.69.2 → 12.77.0 et 13.32.0 → 13.46.0 sur les huit composants. Minimum PHPUnit 12.5.8 → 12.5.22 en développement. PHP ^8.2 et plateforme du lock 8.2.0 conservés. |
| composer.lock | Mise à jour ciblée sur la branche Laravel 12. |
| .github/workflows/tests.yml | Quatre jobs, dont Laravel 12 avec PHP 8.4. Installation, contrôles de plateforme, audits avec et sans développement et suite complète sur les résolutions standard et minimales. |
| README.md et docs/architecture-v2.md | Seuils de compatibilité, contrôles clients et migration de l’ancien provider. |
| tests/Unit/Schema/DatabaseSchemaSourceTest.php | Remplacement du mock sans attente par un stub. |
| docs/security-audit-l05-l06.md | Présent rapport et détail par avis. |

Aucun changement dans les sources métier, les snapshots ou le bootstrap d’une application existante. Les versions antérieures aux nouveaux seuils Laravel 12 et 13 ne satisfont plus le manifeste. Les clients doivent mettre à jour et auditer leur propre lock. Les contraintes transitives d’autres bibliothèques peuvent encore admettre des versions touchées, notamment avec des locks historiques ou des métadonnées périmées. Le package ne force pas les versions de toutes les bibliothèques de l’hôte.

## Vérifications locales

Composer 2.9.3. Les commandes `composer validate --strict`, `composer check-platform-reqs`, `composer audit --locked`, `composer audit --locked --no-dev`, `composer audit --format=json`, `composer test` et `git diff --check` ont réussi. L’audit de vendor ne signale aucun paquet abandonné. Le lint `php -n -l` a réussi sur les 84 fichiers PHP de src et tests avec PHP 8.4.15.

| Environnement local | PHP réel | Laravel | Testbench | PHPUnit | Collision | Tests / assertions | Avis complets / sans dev |
|---|---|---|---|---|---|---|---|
| Lock du dépôt | 8.4.15 | 12.78.0 | 10.12.0 | 11.5.56 | 8.9.5 | 121 / 555 | 0 / 0 |
| Copie isolée | 8.2.29 | 12.78.0 | 10.15.1 | 11.5.58 | 8.10.0 | 121 / 555 | 0 / 0 |
| Copie isolée | 8.3.28 | 13.50.0 | 11.5.1 | 12.5.52 | 8.10.0 | 121 / 555 | 0 / 0 |
| Copie isolée | 8.5.0 | 13.50.0 | 11.5.1 | 12.5.52 | 8.10.0 | 121 / 555 | 0 / 0 |

Chaque suite a terminé avec zéro échec, erreur ou test ignoré. PHPUnit 12 signalait une absence d’attente sur le mock de connexion de `DatabaseSchemaSourceTest::test_it_rejects_an_unsupported_driver`. Le test a uniquement besoin que `getDriverName()` renvoie `sqlite`. Un stub fournit cette valeur en conservant la vérification de la classe et du message de l’exception. Aucun filtrage des notices n’a été ajouté.

PHP 8.5.0 signale le chargement impossible d’une DLL Xdebug compilée pour PHP 8.4. Les exigences de plateforme et les suites passent sans cette extension facultative. Aucune configuration WAMP n’a été modifiée.

Les copies isolées sont parties sans lock du dépôt. Elles ont supprimé la simulation de plateforme dans leur propre manifeste, appliqué les contraintes de chaque job puis exécuté la résolution, le contrôle de plateforme, les deux audits et la suite. Ce sont des essais Windows locaux.

### Versions minimales

Après une première résolution sans installation, quatre copies isolées ont exécuté `composer update -W --prefer-lowest --prefer-dist` avec le PHP de chaque ligne. Les contrôles de plateforme, les deux audits et PHPUnit portent sur les versions effectivement installées. Ces essais utilisent des locks séparés de celui du dépôt.

| PHP | Laravel | Testbench | PHPUnit | Avis complets / sans dev | Tests / assertions |
|---|---|---|---|---|---|
| 8.2.29 | 12.77.0 | 10.12.0 | 11.5.50 | 0 / 0 | 121 / 555 |
| 8.3.28 | 13.46.0 | 11.3.0 | 12.5.22 | 0 / 0 | 121 / 555 |
| 8.4.15 | 12.77.0 | 10.12.0 | 11.5.50 | 0 / 0 | 121 / 555 |
| 8.5.0 | 13.46.0 | 11.3.0 | 12.5.22 | 0 / 0 | 121 / 555 |

Les quatre suites minimales et les quatre suites standard passent sans échec, erreur, test ignoré ou notice PHPUnit. Sous PHP 8.4 et 8.5, symfony/translation 6.4.0 émet une dépréciation PHP au chargement de sa fonction `t()` pour son paramètre `$domain` implicitement nullable. Ce diagnostic reste visible et les tests se terminent avec le code 0. Les versions transitives minimales dépendent des avis connus et des versions publiées au moment de la résolution.

Six résolutions clientes supplémentaires ont utilisé le manifeste local comme dépendance Composer de type path, sans le require-dev de Byfall. Pour chaque PHP, un client imposait le framework à son minimum exact et un second demandait illuminate/support à son minimum exact. Les huit composants directs séparés ont tous résolu 12.77.0 ou 13.46.0 selon le cas. Chaque contrôle de plateforme et audit sans développement a réussi. Ces résultats couvrent les graphes résolus avec les protections Composer actives à la date du rapport.

### Régressions et installation

Si l’ancien provider empêche Artisan de démarrer, désactiver son enregistrement dans `bootstrap/providers.php` **avant la mise à jour Composer**. Examiner les personnalisations avant de retirer les anciens fichiers. La [procédure de migration](../README.md#migrating-from-the-legacy-api-foundation) décrit les étapes.

La suite couvre la génération CRUD, Safe Query API, ApiResponse, ApiErrorCode, l’installation répétée, le mode forcé et le maintien des fichiers de bootstrap. Un essai séparé dans une application Laravel 12.78.0 temporaire avec Collision 8.9.5 a confirmé la découverte automatique du provider du package, le gestionnaire Collision actif, les quatre commandes Artisan et la disponibilité des deux classes publiées. Les empreintes des deux fichiers de bootstrap sont restées identiques après deux installations ordinaires et une forcée. Aucun middleware global ni provider applicatif ajouté.

## Registre des 90 avis

Les titres indiquent la version réellement installée avant et après correction. Chaque ligne associe la fiche d’origine à la gravité Composer, à la plage complète en annexe et aux versions de sortie de cette plage pour les branches pertinentes. Les correctifs sont propres à chaque avis. Une version corrigeant un avis peut encore en subir un autre. Les versions de correction indiquées ont été recoupées avec les versions publiées. Les conditions et effets s’appliquent au contexte d’usage décrit dans chaque section.

### egulias/email-validator · 4.0.4 → 4.0.7

Dépendance transitive du graphe de production du lock. 3 avis.

`laravel/framework v12.69.2 requires egulias/email-validator (^3.2.1|^4.0)`, `symfony/mailer v7.4.19 requires egulias/email-validator (^2.1.10|^3|^4)`.

`composer prohibits egulias/email-validator 4.0.6` — nécessite doctrine/lexer ^3.0.3 et symfony/polyfill-intl-idn ^1.43 au lieu de 3.0.2 et 1.42.0.

Les Form Requests peuvent valider des adresses fournies par les clients. La lenteur concerne cette validation. Les injections supposent en plus de réutiliser l’adresse pour envoyer du courrier.

| Avis | Gravité | Plage | Correctifs | Effet potentiel et condition |
|---|---|---|---|---|
| [PKSA-q5t3-8g8c-p7t9](https://github.com/egulias/EmailValidator/security/advisories/GHSA-gqww-hx7q-rvqm) GHSA-gqww-hx7q-rvqm | Élevée | [R01](#r01) | 4.0.6 | Injection de commandes SMTP par retours de ligne dans certaines adresses. |
| [PKSA-vkg8-98zx-4wms](https://github.com/egulias/EmailValidator/security/advisories/GHSA-8fc8-4g95-gg3h) GHSA-8fc8-4g95-gg3h | Élevée | [R02](#r02) | 4.0.6 | Temps CPU quadratique sur des domaines Unicode longs. |
| [PKSA-drj8-zmg7-q2hs](https://github.com/egulias/EmailValidator/security/advisories/GHSA-9h5m-6mj8-8r36) GHSA-9h5m-6mj8-8r36 | Élevée | [R03](#r03) | 4.0.5 | Données de fin d’adresse non validées pouvant atteindre le transport SMTP. |

### guzzlehttp/guzzle · 7.15.5 → 7.19.2

Dépendance transitive du graphe de production du lock. 6 avis.

`laravel/framework v12.69.2 requires guzzlehttp/guzzle (^7.8.2)`.

`composer prohibits guzzlehttp/guzzle 7.19.1` — nécessite guzzlehttp/promises ^2.6.2 et guzzlehttp/psr7 ^2.13.8 au lieu de 2.5.3 et 2.13.1.

Pas de transport Guzzle identifié dans le générateur. Un client HTTP sortant de l’application peut subir les effets décrits selon son gestionnaire et ses réglages de proxy.

| Avis | Gravité | Plage | Correctifs | Effet potentiel et condition |
|---|---|---|---|---|
| [PKSA-m2sm-vwsc-j9wy](https://github.com/guzzle/guzzle/security/advisories/GHSA-jxpx-53gf-mvvw) GHSA-jxpx-53gf-mvvw | Élevée | [R04](#r04) | 7.19.1 / 8.8.1 | Sélection involontaire du proxy via un en-tête reçu par un serveur CLI. |
| [PKSA-3vmw-783p-b41f](https://github.com/guzzle/guzzle/security/advisories/GHSA-q8xj-qg45-4pvq) GHSA-q8xj-qg45-4pvq | Faible | [R05](#r05) | 7.17.4 / 8.6.4 | Mauvaise séparation de lignes des en-têtes de réponse. |
| [PKSA-qbjw-g7cw-56zd](https://github.com/guzzle/guzzle/security/advisories/GHSA-fhrc-5gm6-wm85) CVE-2026-156108 | Faible | [R06](#r06) | 7.17.1 / 8.6.1 | Divulgation des identifiants du proxy à la destination avec le gestionnaire de flux. |
| [PKSA-3rbx-zm6m-g9fw](https://github.com/guzzle/guzzle/security/advisories/GHSA-q8h8-pjjq-cq2h) CVE-2026-145603 | Moyenne | [R07](#r07) | 7.16.5 / 8.5.4 | Contournement du proxy si son URL est mal formée. |
| [PKSA-w3q2-571g-f8mk](https://github.com/guzzle/guzzle/security/advisories/GHSA-gqx6-m769-3x35) CVE-2026-145096 | Faible | [R08](#r08) | 7.16.3 / 8.5.2 | Fuite du fragment d’URI dans la requête sortante. |
| [PKSA-ts7w-qjfc-3p2g](https://github.com/guzzle/guzzle/security/advisories/GHSA-hpvq-6rrx-pc47) CVE-2026-145047 | Moyenne | [R09](#r09) | 7.16.3 | Contournement de contrôles sur l’hôte entre crochets. |

### guzzlehttp/psr7 · 2.13.1 → 2.13.9

Dépendance transitive du graphe de production du lock. 1 avis.

`guzzlehttp/guzzle 7.15.5 requires guzzlehttp/psr7 (^2.13.1)`.

`composer prohibits guzzlehttp/psr7 2.13.4` — aucun blocage identifié dans le graphe initial.

Pas de filtrage d’URI PSR-7 propre à Byfall identifié. Les clients qui autorisent des destinations selon leur hôte dépendent de cette analyse.

| Avis | Gravité | Plage | Correctifs | Effet potentiel et condition |
|---|---|---|---|---|
| [PKSA-hrz5-55gq-w5ft](https://github.com/guzzle/psr7/security/advisories/GHSA-jwvc-hj95-82hh) GHSA-jwvc-hj95-82hh | Moyenne | [R10](#r10) | 2.13.4 | Ambiguïté de l’hôte due à une validation incomplète des crochets. |

### laravel/framework · 12.69.2 → 12.78.0

Dépendance transitive du graphe de production du lock. 29 avis.

`orchestra/testbench v10.12.0 requires laravel/framework (^12.69.2)`, `orchestra/workbench v10.3.0 requires laravel/framework (^12.40.0)`.

`composer prohibits laravel/framework 12.77.0` — aucun blocage identifié dans le graphe initial.

Les commandes démarrent Laravel. Les contrôleurs et requêtes générés reposent sur la validation, les entrées HTTP et Eloquent. Les autres fonctionnalités dépendent de l’application hôte.

| Avis | Gravité | Plage | Correctifs | Effet potentiel et condition |
|---|---|---|---|---|
| [PKSA-t3j2-z489-s8s7](https://github.com/laravel/framework/security/advisories/GHSA-4829-mfp9-g3rr) GHSA-4829-mfp9-g3rr | Moyenne | [R11](#r11) | 12.77.0 / 13.46.0 | Injection d’opérateur dans certaines conditions Eloquent à deux arguments. Méthodes spécifiques, aucune exploitation établie dans Safe Query.|
| [PKSA-3hwq-8887-7jyg](https://github.com/laravel/framework/security/advisories/GHSA-mgcq-m6gm-6rf9) GHSA-mgcq-m6gm-6rf9 | Moyenne | [R12](#r12) | 12.76.0 / 13.46.0 | Liens de réinitialisation détournés par un préfixe de proxy non limité à un chemin. Proxy configuré.|
| [PKSA-5dj2-fd25-jhbd](https://github.com/laravel/framework/security/advisories/GHSA-95r9-r7qm-3h5q) GHSA-95r9-r7qm-3h5q | Moyenne | [R12](#r12) | 12.76.0 / 13.46.0 | Épuisement mémoire lors du formatage des erreurs de validation de tableaux. Validation de tableaux.|
| [PKSA-wc5q-4dzj-9kcd](https://github.com/laravel/framework/security/advisories/GHSA-584h-q53v-xhgf) GHSA-584h-q53v-xhgf | Moyenne | [R12](#r12) | 12.76.0 / 13.46.0 | Injection d’URL dans les liens via le préfixe transmis par le proxy de confiance. Proxy configuré.|
| [PKSA-xdzw-wz88-g4fr](https://github.com/laravel/framework/security/advisories/GHSA-ghf7-h74p-xxrm) GHSA-ghf7-h74p-xxrm | Moyenne | [R12](#r12) | 12.76.0 / 13.46.0 | Injection HTML dans les balises Vite via le préfixe de proxy. Vues Vite.|
| [PKSA-h3t8-9js4-fnmt](https://github.com/laravel/framework/security/advisories/GHSA-fm9p-5jp3-v552) GHSA-fm9p-5jp3-v552 | Moyenne | [R12](#r12) | 12.76.0 / 13.46.0 | Redirection externe malgré le contrôle d’origine en présence d’antislashs. Redirections.|
| [PKSA-831d-m9yh-dqkh](https://github.com/laravel/framework/security/advisories/GHSA-58jq-583v-r2jw) GHSA-58jq-583v-r2jw | Faible | [R13](#r13) | 12.74.0 / 13.44.1 | Injection d’attributs HTML dans des courriels Markdown encodés. Envoi de courrier.|
| [PKSA-8xww-thk8-8pd2](https://github.com/laravel/framework/security/advisories/GHSA-c7rh-m4h3-jw44) GHSA-c7rh-m4h3-jw44 | Moyenne | [R14](#r14) | 12.75.0 / 13.45.0 | Contournement de distinct avec des clés UTF-8 invalides. Règle distinct.|
| [PKSA-72qz-99bg-gc1h](https://github.com/laravel/framework/security/advisories/GHSA-jrc9-gpx2-4p3r) GHSA-jrc9-gpx2-4p3r | Moyenne | [R14](#r14) | 12.75.0 / 13.45.0 | Déni de service durant la validation distinct. Règle distinct.|
| [PKSA-9k58-88tz-n56v](https://github.com/laravel/framework/security/advisories/GHSA-w89r-9vfr-qfrm) GHSA-w89r-9vfr-qfrm | Moyenne | [R14](#r14) | 12.75.0 / 13.45.0 | Contournement de distinct avec des clés vides. Règle distinct.|
| [PKSA-7567-ypy7-f3yn](https://github.com/laravel/framework/security/advisories/GHSA-c25c-x5r7-2v5m) CVE-2026-142610 | Élevée | [R15](#r15) | 12.74.0 / 13.44.1 | Épuisement des ressources lors de la validation de nombres à exposants extrêmes. Validation numérique.|
| [PKSA-ckqv-7yzv-gvdp](https://github.com/laravel/framework/security/advisories/GHSA-vfxr-r8f8-gfmp) CVE-2026-142636 | Moyenne | [R16](#r16) | 12.73.0 | Résolution du mauvais utilisateur avec la garde Sanctum dans certaines relations préchargées. Garde optionnelle, absente de ce lot.|
| [PKSA-sr9t-nhyt-2gqs](https://github.com/laravel/framework/security/advisories/GHSA-ch34-gjmh-c4hp) CVE-2026-142637 | Moyenne | [R17](#r17) | 12.73.0 / 13.43.0 | Valeurs de filtres exists et unique interprétées comme prédicats réservés. Filtres where personnalisés.|
| [PKSA-16fm-tg19-kz9f](https://github.com/laravel/framework/security/advisories/GHSA-h84h-g58v-xg2h) CVE-2026-142644 | Moyenne | [R17](#r17) | 12.73.0 / 13.43.0 | Temps quadratique lors de la validation decimal. Règle decimal.|
| [PKSA-4zx3-v5y3-4kd2](https://github.com/laravel/framework/security/advisories/GHSA-hxc4-wvjf-r59p) CVE-2026-142641 | Moyenne | [R17](#r17) | 12.73.0 / 13.43.0 | Validation de fichier contournée par collision avec un champ vide. Entrées de fichiers.|
| [PKSA-c3qv-pyjx-rn63](https://github.com/laravel/framework/security/advisories/GHSA-hv67-wfqj-w9xv) CVE-2026-142642 | Moyenne | [R17](#r17) | 12.73.0 / 13.43.0 | XSS par attributs Blade issus de valeurs Stringable. Vues Blade.|
| [PKSA-zqv1-wb2k-m778](https://github.com/laravel/framework/security/advisories/GHSA-cgwv-q695-mj8g) CVE-2026-142623 | Moyenne | [R17](#r17) | 12.73.0 / 13.43.0 | Déni de service par références JSON Schema non bornées. Schémas JSON.|
| [PKSA-nrwf-drgv-dtyn](https://github.com/laravel/framework/security/advisories/GHSA-wwq3-m3j5-wv66) CVE-2026-142643 | Moyenne | [R17](#r17) | 12.73.0 / 13.43.0 | Contrôle exists contourné avec certaines valeurs MySQL ou MariaDB. Règle exists générée pour les clés étrangères.|
| [PKSA-3x2y-3rbt-8qtd](https://github.com/laravel/framework/security/advisories/GHSA-9966-43cq-4mpr) CVE-2026-142638 | Moyenne | [R17](#r17) | 12.73.0 / 13.43.0 | Attributs liés non échappés dans des composants Blade dynamiques. Vues Blade.|
| [PKSA-zz6c-99qn-3hnd](https://github.com/laravel/framework/security/advisories/GHSA-5xc4-gpwg-p8wq) CVE-2026-142626 | Faible | [R17](#r17) | 12.73.0 / 13.43.0 | Encodage Markdown contourné lorsque les vues Blade sont en cache. Vues et courriels.|
| [PKSA-2jm5-zg8t-gmsk](https://github.com/laravel/framework/security/advisories/GHSA-559m-v249-7qw2) CVE-2026-142635 | Moyenne | [R17](#r17) | 12.73.0 / 13.43.0 | Usurpation d’IP lors de la détection automatique de proxy Forge ou Vapor. Proxy configuré.|
| [PKSA-qvhs-ry2j-51w5](https://github.com/laravel/framework/security/advisories/GHSA-6pxv-c29g-cc5h) CVE-2026-142634 | Moyenne | [R17](#r17) | 12.73.0 / 13.43.0 | Protection de l’affectation de masse Eloquent contournée par divergence de normalisation. Écriture de modèles avec attributs externes.|
| [PKSA-nbbk-znnv-3y2b](https://github.com/laravel/framework/security/advisories/GHSA-cq3g-fj94-c8p3) CVE-2026-142611 | Moyenne | [R17](#r17) | 12.73.0 / 13.43.0 | Validation contournée avec une clé de tableau vide. Form Requests.|
| [PKSA-ttj4-387d-f4dg](https://github.com/laravel/framework/security/advisories/GHSA-v5ch-g375-82r6) CVE-2026-142645 | Moyenne | [R18](#r18) | 12.72.0 / 13.41.0 | Expiration de lien signé temporaire contournée. Liens signés.|
| [PKSA-z7tc-rpn4-1cc2](https://github.com/laravel/framework/security/advisories/GHSA-6rv8-qj5v-p8ch) CVE-2026-142647 | Moyenne | [R18](#r18) | 12.72.0 / 13.41.0 | Expiration de lien signé contournée avec des paramètres numériques non encodés. Liens signés.|
| [PKSA-6gnv-zb3x-x4nv](https://github.com/laravel/framework/security/advisories/GHSA-f3ph-5p6j-34xr) CVE-2026-142624 | Moyenne | [R19](#r19) | 12.72.0 / 13.43.0 | Validation imbriquée sometimes omise pour une valeur sentinelle. Validation imbriquée.|
| [PKSA-xggw-63vc-6cjz](https://github.com/laravel/framework/security/advisories/GHSA-cvfq-f547-rv2g) CVE-2026-142625 | Moyenne | [R19](#r19) | 12.72.0 / 13.43.0 | Domaine Unicode surdimensionné bloquant la validation d’adresse. Validation email.|
| [PKSA-yxbx-3c9s-cjt9](https://github.com/laravel/framework/security/advisories/GHSA-63hm-g96r-2m2q) CVE-2026-128083 | Faible | [R20](#r20) | 12.71.0 / 13.40.0 | Injection dans la sortie de tâches concurrentes en processus. Tâches concurrentes.|
| [PKSA-273f-gxck-7gpy](https://github.com/laravel/framework/security/advisories/GHSA-8h64-cpq2-9h2g) CVE-2026-142612 | Élevée | [R21](#r21) | 12.74.0 / 13.38.0 | Déni de service pendant le traitement d’un corps JSON. Entrée des API JSON.|

### league/commonmark · 2.10.3 → 2.13.2

Dépendance transitive du graphe de production du lock. 5 avis.

`laravel/framework v12.69.2 requires league/commonmark (^2.8.1)`.

`composer prohibits league/commonmark 2.12.0` — aucun blocage identifié dans le graphe initial.

Aucun rendu Markdown de contenu utilisateur identifié dans les commandes. Les sites ou courriels qui traitent du Markdown non fiable sont concernés selon les extensions activées.

| Avis | Gravité | Plage | Correctifs | Effet potentiel et condition |
|---|---|---|---|---|
| [PKSA-xfng-ksst-nh51](https://github.com/thephpleague/commonmark/security/advisories/GHSA-5gh6-chcf-gvwv) GHSA-5gh6-chcf-gvwv | Moyenne | [R22](#r22) | 2.12.0 | Récupération illimitée de contenu par l’extension Embed. |
| [PKSA-pfdn-kcbw-n4m7](https://github.com/thephpleague/commonmark/security/advisories/GHSA-3jp3-hwvj-8g9p) GHSA-3jp3-hwvj-8g9p | Moyenne | [R23](#r23) | 2.11.1 | Dépassement des limites de remplissage automatique de tableaux et épuisement mémoire. |
| [PKSA-2bmm-q557-5vc9](https://github.com/thephpleague/commonmark/security/advisories/GHSA-jj45-w5cj-2hc8) CVE-2026-149507 | Moyenne | [R24](#r24) | 2.10.9 | Temps excessif dans les expressions régulières Markdown. |
| [PKSA-m1cp-gj4q-vmzp](https://github.com/thephpleague/commonmark/security/advisories/GHSA-h4px-59g8-q37c) CVE-2026-136615 | Faible | [R25](#r25) | 2.10.8 | Sous-estimation du nombre de délimiteurs par ligne. |
| [PKSA-r8hh-2rbv-9n38](https://github.com/thephpleague/commonmark/security/advisories/GHSA-8q9g-2c37-97xp) CVE-2026-147646 | Moyenne | [R26](#r26) | 2.10.8 | Retour arrière excessif dans les listes d’attributs. |

### nesbot/carbon · 3.14.1 → 3.17.0

Dépendance transitive du graphe de production du lock. 4 avis.

`laravel/framework v12.69.2 requires nesbot/carbon (^3.8.4)`.

`composer prohibits nesbot/carbon 3.17.0` — aucun blocage identifié dans le graphe initial.

Les dates des modèles utilisent les services du framework. Aucun format libre de durée fourni par un utilisateur identifié dans le générateur. Attention aux applications qui en acceptent.

| Avis | Gravité | Plage | Correctifs | Effet potentiel et condition |
|---|---|---|---|---|
| [PKSA-b3p7-s4gx-q5h5](https://github.com/CarbonPHP/carbon/security/advisories/GHSA-5cvh-686p-h46c) GHSA-5cvh-686p-h46c | Moyenne | [R27](#r27) | 3.17.0 | Temps quadratique de traduction de dates ou durées localisées. |
| [PKSA-nd2j-dhbc-377c](https://github.com/CarbonPHP/carbon/security/advisories/GHSA-3hfg-7jjg-93f8) GHSA-3hfg-7jjg-93f8 | Faible | [R27](#r27) | 3.17.0 | Analyse quadratique du format et des intervalles Carbon. |
| [PKSA-f7y1-63y2-26n7](https://github.com/CarbonPHP/carbon/security/advisories/GHSA-2v85-79j8-g549) CVE-2026-141398 | Moyenne | [R28](#r28) | 3.15.2 | Formatage localisé quadratique sur de longues chaînes de format. |
| [PKSA-4m8w-st5d-6d84](https://github.com/CarbonPHP/carbon/security/advisories/GHSA-5m4p-gmwq-gpww) CVE-2026-140253 | Moyenne | [R29](#r29) | 3.15.2 | Analyse quadratique des durées à nombreux composants. |

### nette/utils · 4.1.5 → 4.1.7

Dépendance transitive du graphe de production du lock. 1 avis.

`nette/schema v1.3.6 requires nette/utils (^4.0)`.

`composer prohibits nette/utils 4.1.7` — aucun blocage identifié dans le graphe initial.

Utilitaire indirect de configuration. Aucun appel métier direct identifié. Un client qui convertit du texte non borné en slug ou en ASCII risque une saturation CPU.

| Avis | Gravité | Plage | Correctifs | Effet potentiel et condition |
|---|---|---|---|---|
| [PKSA-n1cr-865k-z8y6](https://github.com/nette/utils/security/advisories/GHSA-hccp-p4jh-xqp3) GHSA-hccp-p4jh-xqp3 | Faible | [R30](#r30) | 4.1.7 / 4.0.12 / 3.2.11 | Translittération ou création de slug en temps quadratique. |

### symfony/error-handler · 7.4.17 → 7.4.28

Dépendance transitive du graphe de production du lock. 1 avis.

`laravel/framework v12.69.2 requires symfony/error-handler (^7.2.0)`, `symfony/http-kernel v7.4.19 requires symfony/error-handler (^6.4|^7.0|^8.0)`.

`composer prohibits symfony/error-handler 7.4.27` — aucun blocage identifié dans le graphe initial.

Les erreurs de commandes et les journaux applicatifs peuvent transiter par le gestionnaire. L’amplification exige un message concerné et une configuration qui le journalise.

| Avis | Gravité | Plage | Correctifs | Effet potentiel et condition |
|---|---|---|---|---|
| [PKSA-821p-g4wv-7qvd](https://symfony.com/cve-2026-149630) CVE-2026-149630 | Moyenne | [R31](#r31) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Amplification des journaux lors de la restitution d’exceptions. |

### symfony/http-foundation · 7.4.19 → 7.4.28

Dépendance transitive du graphe de production du lock. 13 avis.

`fruitcake/php-cors v1.4.0 requires symfony/http-foundation (^5.4|^6.4|^7.3|^8)`, `laravel/framework v12.69.2 requires symfony/http-foundation (^7.2.0)`, `symfony/http-kernel v7.4.19 requires symfony/http-foundation (^7.4|^8.0)`.

`composer prohibits symfony/http-foundation 7.4.27` — aucun blocage identifié dans le graphe initial.

ApiResponse utilise les codes de Response. Ce seul usage ne déclenche pas les avis. Les routes générées reçoivent des requêtes via Laravel. Les autres chemins dépendent des services HTTP effectivement configurés.

| Avis | Gravité | Plage | Correctifs | Effet potentiel et condition |
|---|---|---|---|---|
| [PKSA-8c2p-bf47-97n3](https://symfony.com/cve-2026-149628) CVE-2026-149628 | Élevée | [R32](#r32) | 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Modification d’URI signées due à des interprétations divergentes des paramètres. |
| [PKSA-zpmq-mjc2-6kzv](https://symfony.com/cve-2026-151726) CVE-2026-151726 | Élevée | [R33](#r33) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Options TLS perdues dans les URL de sessions PostgreSQL du gestionnaire PDO. |
| [PKSA-8swz-ssf5-k5gj](https://symfony.com/cve-2026-151222) CVE-2026-151222 | Moyenne | [R34](#r34) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Empoisonnement du cache HTTP par ambiguïté de chaîne de requête. |
| [PKSA-1yx7-9v6p-cqt6](https://symfony.com/cve-2026-150267) CVE-2026-150267 | Faible | [R35](#r35) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Sessions chiffrées réécrites en clair lors de la mise à jour de leur horodatage. |
| [PKSA-9324-b785-svmw](https://symfony.com/cve-2026-149601) CVE-2026-149601 | Moyenne | [R31](#r31) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Recréation concurrente d’une session après déconnexion sans verrouillage. |
| [PKSA-n8ny-bp75-h811](https://symfony.com/cve-2026-149622) CVE-2026-149622 | Moyenne | [R31](#r31) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Usurpation d’IP via des en-têtes de proxy répartis sur plusieurs lignes. |
| [PKSA-pvfq-js7f-y1vd](https://symfony.com/cve-2026-149603) CVE-2026-149603 | Élevée | [R31](#r31) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Fichier local interprété comme téléversement lors du traitement multipart. |
| [PKSA-mz8x-xq3c-5zzg](https://symfony.com/cve-2026-149602) CVE-2026-149602 | Moyenne | [R36](#r36) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Usurpation d’IP via des valeurs transférées excessives ou invalides. |
| [PKSA-nxjs-s6hn-vb6m](https://github.com/symfony/symfony/security/advisories/GHSA-xg2q-4rrq-657q) CVE-2026-121619 | Moyenne | [R37](#r37) | 7.4.23 / 8.1.11 | Reconnaissance abusive de certaines adresses comme proxys privés. |
| [PKSA-7b9s-mkdg-qfhs](https://symfony.com/cve-2026-133748) CVE-2026-133748 | Moyenne | [R38](#r38) | 5.4.57 / 6.4.50 / 7.4.23 / 8.1.11 | Restrictions réseau contournées avec des adresses IPv4 mappées. |
| [PKSA-qgp8-6q73-5w6n](https://symfony.com/cve-2026-135802) CVE-2026-135802 | Moyenne | [R39](#r39) | 5.4.56 / 6.4.50 / 7.4.23 / 8.1.11 | Génération d’URL vers un hôte imposé par le client. |
| [PKSA-mfk7-7n9q-vfyt](https://symfony.com/cve-2026-135801) CVE-2026-135801 | Faible | [R40](#r40) | 5.4.56 / 6.4.50 / 7.4.23 / 8.1.11 | Règles sur les chemins en amont de PHP contournées. |
| [PKSA-24ph-xkrh-y79j](https://symfony.com/cve-2026-118514) CVE-2026-118514 | Moyenne | [R41](#r41) | 5.4.56 / 6.4.50 / 7.4.23 / 8.1.11 | Restrictions par méthode HTTP contournées avec HEAD. |

### symfony/http-kernel · 7.4.19 → 7.4.28

Dépendance transitive du graphe de production du lock. 8 avis.

`laravel/framework v12.69.2 requires symfony/http-kernel (^7.2.0)`.

`composer prohibits symfony/http-kernel 7.4.27` — nécessite symfony/http-foundation ^7.4.27, ~8.1.15 ou ^8.2.2 au lieu de 7.4.19.

Aucune configuration de cache HTTP ou de fragments injectée par Byfall. Les effets indiqués dépendent du noyau, du cache et des écouteurs utilisés par le client.

| Avis | Gravité | Plage | Correctifs | Effet potentiel et condition |
|---|---|---|---|---|
| [PKSA-thh1-j7h2-5qrt](https://symfony.com/cve-2026-149636) CVE-2026-149636 | Moyenne | [R42](#r42) | 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Épuisement mémoire lors de la collecte d’erreurs de désérialisation. |
| [PKSA-26wt-g5xn-x985](https://symfony.com/cve-2026-149646) CVE-2026-149646 | Moyenne | [R43](#r43) | 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Substitution du contenu d’une autre URL dans le stockage HttpCache. |
| [PKSA-496j-r5k5-v5rj](https://symfony.com/cve-2026-149617) CVE-2026-149617 | Élevée | [R31](#r31) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Interprétation de fragments ESI dans CDATA avec injection ou épuisement de ressources. |
| [PKSA-jdkn-5s14-sggj](https://symfony.com/cve-2026-149623) CVE-2026-149623 | Moyenne | [R31](#r31) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Requête conditionnelle entraînant la diffusion de réponses périmées. |
| [PKSA-82fk-r9k2-m2dx](https://symfony.com/cve-2026-149618) CVE-2026-149618 | Moyenne | [R31](#r31) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Cache partagé de réponses privées lorsque le TTL par défaut est actif. |
| [PKSA-1mg7-jt5s-rp42](https://symfony.com/cve-2026-149630) CVE-2026-149630 | Moyenne | [R44](#r44) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Amplification des journaux par répétition de l’exception. |
| [PKSA-k1tg-4k6j-w4xf](https://symfony.com/cve-2026-133743) CVE-2026-133743 | Élevée | [R45](#r45) | 5.4.57 / 6.4.51 / 7.4.24 / 8.1.12 | Altération des URL absolues et des ressources dans les fragments intégrés. |
| [PKSA-3gxv-7xhq-mgmz](https://github.com/symfony/symfony/security/advisories/GHSA-wg5q-m2ww-f3c9) CVE-2026-123339 | Faible | [R46](#r46) | 5.4.56 / 6.4.50 / 7.4.23 / 8.1.11 | Hôte, protocole ou port d’URL altéré lors du rendu de fragments. |

### symfony/mailer · 7.4.19 → 7.4.28

Dépendance transitive du graphe de production du lock. 4 avis.

`laravel/framework v12.69.2 requires symfony/mailer (^7.2.0)`.

`composer prohibits symfony/mailer 7.4.27` — aucun blocage identifié dans le graphe initial.

Aucun transport de courrier installé par la commande. Risque pour le courrier applicatif utilisant le transport et les options correspondantes.

| Avis | Gravité | Plage | Correctifs | Effet potentiel et condition |
|---|---|---|---|---|
| [PKSA-mzwg-8xqj-5r9c](https://symfony.com/cve-2026-151733) CVE-2026-151733 | Faible | [R47](#r47) | 7.4.27 / 8.1.15 / 8.2.2 | Divulgation des destinataires cachés dans les messages S/MIME chiffrés. |
| [PKSA-79z7-fk71-yjw2](https://symfony.com/cve-2026-149610) CVE-2026-149610 | Moyenne | [R48](#r48) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Contenu de message interprété comme commandes SMTP. |
| [PKSA-vqxj-j8fm-1q3k](https://symfony.com/cve-2026-133751) CVE-2026-133751 | Moyenne | [R49](#r49) | 7.4.24 / 8.1.12 | Exigence TLS du transport de messagerie contournée. |
| [PKSA-9r8k-3vgs-8f3v](https://symfony.com/cve-2026-133755) CVE-2026-133755 | Moyenne | [R49](#r49) | 7.4.24 / 8.1.12 | Réponses SMTP injectées acceptées après STARTTLS. |

### symfony/mime · 7.4.19 → 7.4.28

Dépendance transitive du graphe de production du lock. 6 avis.

`laravel/framework v12.69.2 requires symfony/mime (^7.2.0)`, `symfony/mailer v7.4.19 requires symfony/mime (^7.2|^8.0)`.

`composer prohibits symfony/mime 7.4.27` — aucun blocage identifié dans le graphe initial.

Aucune composition MIME propre au générateur. Les applications qui expédient des messages avec ces paramètres peuvent subir les effets décrits.

| Avis | Gravité | Plage | Correctifs | Effet potentiel et condition |
|---|---|---|---|---|
| [PKSA-1kc1-w81y-wqbk](https://symfony.com/cve-2026-149608) CVE-2026-149608 | Faible | [R34](#r34) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | En-têtes de partie MIME exclus de la signature DKIM. |
| [PKSA-1ppf-wnsj-s4hr](https://symfony.com/cve-2026-149606) CVE-2026-149606 | Élevée | [R50](#r50) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Temps quadratique sur de longs espaces dans les en-têtes. |
| [PKSA-jdbf-c13g-8q6r](https://symfony.com/cve-2026-149607) CVE-2026-149607 | Moyenne | [R31](#r31) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Livraison à un autre domaine lors de l’interprétation de l’adresse. |
| [PKSA-97vq-1md9-z7p4](https://symfony.com/cve-2026-149604) CVE-2026-149604 | Élevée | [R31](#r31) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Épuisement mémoire par encodage UTF-8 invalide dans les en-têtes. |
| [PKSA-yccg-mxty-vx8r](https://symfony.com/cve-2026-149605) CVE-2026-149605 | Élevée | [R31](#r31) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Temps de rendu excessif de certains noms de destinataires. |
| [PKSA-wtxr-p26d-nn42](https://symfony.com/cve-2026-45070) CVE-2026-45070 | Moyenne | [R51](#r51) | 5.4.55 / 6.4.49 / 7.4.22 / 8.1.10 | Injection d’en-têtes par les noms de paramètres MIME. |

### symfony/routing · 7.4.18 → 7.4.28

Dépendance transitive du graphe de production du lock. 6 avis.

`laravel/framework v12.69.2 requires symfony/routing (^7.2.0)`.

`composer prohibits symfony/routing 7.4.27` — aucun blocage identifié dans le graphe initial.

Les routes CRUD passent par Laravel. Aucune règle de sécurité Symfony spécifique ajoutée par Byfall. L’exposition dépend des motifs de routes, des hôtes et des contrôles du client.

| Avis | Gravité | Plage | Correctifs | Effet potentiel et condition |
|---|---|---|---|---|
| [PKSA-t5qc-gtvd-vkhd](https://symfony.com/cve-2026-149620) CVE-2026-149620 | Moyenne | [R31](#r31) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Routage localisé trop permissif pouvant contourner les règles d’accès. |
| [PKSA-8qgr-1ghh-b84r](https://symfony.com/cve-2026-149619) CVE-2026-149619 | Moyenne | [R31](#r31) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Contrôle d’accès contourné sur les routes entièrement optionnelles. |
| [PKSA-4zzt-jcfh-tjrm](https://symfony.com/cve-2026-149621) CVE-2026-149621 | Faible | [R31](#r31) | 5.4.59 / 6.4.53 / 7.4.27 / 8.1.15 / 8.2.2 | Hôte de redirection manipulable via la chaîne de requête conservée. |
| [PKSA-pbtx-4qgh-mmkh](https://symfony.com/cve-2026-133746) CVE-2026-133746 | Moyenne | [R45](#r45) | 5.4.57 / 6.4.51 / 7.4.24 / 8.1.12 | Génération de liens vers un hôte externe malgré un correctif précédent. |
| [PKSA-2vy6-qchn-f13r](https://symfony.com/cve-2026-133754) CVE-2026-133754 | Moyenne | [R45](#r45) | 5.4.57 / 6.4.51 / 7.4.24 / 8.1.12 | Paramètres d’hôte détournant les liens générés. |
| [PKSA-y8c5-1b7f-r1gj](https://symfony.com/cve-2026-118516) CVE-2026-118516 | Moyenne | [R52](#r52) | 5.4.56 / 6.4.50 / 7.4.23 / 8.1.11 | Confusion entre hôte et chemin dans les routes compilées. |

### symfony/yaml · 7.4.18 → 7.4.28

Dépendance transitive de développement uniquement. 1 avis.

`orchestra/canvas v10.2.1 requires symfony/yaml (^7.2.0)`, `orchestra/testbench v10.12.0 requires symfony/yaml (^7.2)`, `orchestra/workbench v10.3.0 requires symfony/yaml (^7.2)`.

`composer prohibits symfony/yaml 7.4.23` — aucun blocage identifié dans le graphe initial.

Le graphe de test peut lire du YAML. Un fichier non fiable peut immobiliser le poste ou la CI. Cette dépendance de développement ne se propage pas au client via require-dev. Vérifier tout autre usage YAML local.

| Avis | Gravité | Plage | Correctifs | Effet potentiel et condition |
|---|---|---|---|---|
| [PKSA-nktx-f1n1-b4yd](https://github.com/symfony/symfony/security/advisories/GHSA-hwfg-qwvh-2wfx) CVE-2026-123792 | Élevée | [R41](#r41) | 5.4.56 / 6.4.50 / 7.4.23 / 8.1.11 | Blocage du processus lors de l’analyse de documents YAML complexes. |

### vlucas/phpdotenv · 5.7.0 → 5.8.1

Dépendance transitive du graphe de production du lock. 2 avis.

`laravel/framework v12.69.2 requires vlucas/phpdotenv (^5.6.1)`, `orchestra/testbench v10.12.0 requires vlucas/phpdotenv (^5.6.1)`.

`composer prohibits vlucas/phpdotenv 5.8.1` — aucun blocage identifié dans le graphe initial.

Le démarrage Artisan et HTTP peut charger des variables d’environnement. Un fichier de configuration non fiable peut immobiliser les commandes ou les processus de l’application.

| Avis | Gravité | Plage | Correctifs | Effet potentiel et condition |
|---|---|---|---|---|
| [PKSA-z26z-pvg7-6wn1](https://github.com/phpdotenv/phpdotenv/security/advisories/GHSA-v37r-475v-c294) GHSA-v37r-475v-c294 | Faible | [R53](#r53) | 5.8.1 | Consommation CPU excessive lors de la lecture de valeurs multilignes. |
| [PKSA-w814-cy5q-nwjc](https://github.com/phpdotenv/phpdotenv/security/advisories/GHSA-3jfq-76j9-qmgg) GHSA-3jfq-76j9-qmgg | Faible | [R54](#r54) | 5.8.1 | Consommation CPU excessive lors de la résolution de variables imbriquées. |

## Versions affectées selon le JSON initial de Composer

Chaque ligne reprend une contrainte complète. La barre verticale sépare les alternatives.

#### R01

`>=1.2.17,<=4.0.5`

#### R02

`<=4.0.5`

#### R03

`>=1.0.0,<=4.0.4`

#### R04

`>=8.0.0,<8.8.1|>=7.0.0,<7.19.1`

#### R05

`>=8.0.0,<8.6.4|<7.17.4`

#### R06

`>=8.0.0,<8.6.1|>=7.3.0,<7.17.1`

#### R07

`>=8.0.0,<8.5.4|<7.16.5`

#### R08

`>=8.0.0,<8.5.2|<7.16.3`

#### R09

`<7.16.3`

#### R10

`<2.13.4`

#### R11

`>=13.0.0,<13.46.0|<12.77.0`

#### R12

`<12.76.0|>=13.0.0,<13.46.0`

#### R13

`>=13.0.0,<13.44.1|>=12.14.1,<12.74.0`

#### R14

`<12.75.0|>=13.0.0,<13.45.0`

#### R15

`<12.74.0|>=13.0.0,<13.44.1`

#### R16

`<12.73.0`

#### R17

`<12.73.0|>=13.0.0,<13.43.0`

#### R18

`<12.72.0|>=13.0.0,<13.41.0`

#### R19

`<12.72.0|>=13.0.0,<13.43.0`

#### R20

`<12.71.0|>=13.0.0,<13.40.0`

#### R21

`<12.74.0|>=13.0.0,<13.38.0`

#### R22

`>=2.3.0,<2.12.0`

#### R23

`>=2.6.0,<2.11.1`

#### R24

`<=2.10.8`

#### R25

`>=2.6.0,<2.10.8`

#### R26

`>=2.0.0,<2.10.8`

#### R27

`<3.17.0`

#### R28

`>=2.0.0,<=3.15.1`

#### R29

`>=1.25.0,<=3.15.1`

#### R30

`>=4.1.0,<4.1.7|>=4.0.0,<4.0.12|>=3.2.0,<3.2.11|>=2.3.0,<3.2.0`

#### R31

`>=2.0.0,<3.0.0|>=3.0.0,<4.0.0|>=4.0.0,<5.0.0|>=5.0.0,<5.1.0|>=5.1.0,<5.2.0|>=5.2.0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.59|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,<6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.53|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.27|>=8.0.0,<8.1.0|>=8.1.0,<8.1.15|>=8.2.0,<8.2.2`

#### R32

`>=6.4.0,<6.4.53|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.27|>=8.0.0,<8.1.0|>=8.1.0,<8.1.15|>=8.2.0,<8.2.2`

#### R33

`>=3.4.5,<4.0.0|>=4.0.0,<5.0.0|>=5.0.0,<5.1.0|>=5.1.0,<5.2.0|>=5.2.0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.59|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,<6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.53|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.27|>=8.0.0,<8.1.0|>=8.1.0,<8.1.15|>=8.2.0,<8.2.2`

#### R34

`>=5.2.0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.59|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,<6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.53|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.27|>=8.0.0,<8.1.0|>=8.1.0,<8.1.15|>=8.2.0,<8.2.2`

#### R35

`>=5.1.0,<5.2.0|>=5.2.0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.59|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,<6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.53|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.27|>=8.0.0,<8.1.0|>=8.1.0,<8.1.15|>=8.2.0,<8.2.2`

#### R36

`>=4.1.0,<5.0.0|>=5.0.0,<5.1.0|>=5.1.0,<5.2.0|>=5.2.0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.59|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,<6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.53|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.27|>=8.0.0,<8.1.0|>=8.1.0,<8.1.15|>=8.2.0,<8.2.2`

#### R37

`>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.23|>=8.0.0,<8.1.0|>=8.1.0,<8.1.11`

#### R38

`>=2.0.0,<3.0.0|>=3.0.0,<4.0.0|>=4.0.0,<5.0.0|>=5.0.0,<5.1.0|>=5.1.0,<5.2.0|>=5.2.0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.57|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,<6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.50|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.23|>=8.0.0,<8.1.0|>=8.1.0,<8.1.11`

#### R39

`>=2.0.0,<2.1.0|>=2.1.0,<2.2.0|>=2.2.0,<2.3.0|>=2.3.0,<2.4.0|>=2.4.0,<2.5.0|>=2.5.0,<2.6.0|>=2.6.0,<2.7.0|>=2.7.0,<2.8.0|>=2.8.0,<3.0.0|>=3.0.0,<3.1.0|>=3.1.0,<3.2.0|>=3.2.0,<3.3.0|>=3.3.0,<3.4.0|>=3.4.0,<4.0.0|>=4.0.0,<4.1.0|>=4.1.0,<4.2.0|>=4.2.0,<4.3.0|>=4.3.0,<4.4.0|>=4.4.0,<5.0.0|>=5.0.0,<5.1.0|>=5.1.0,<5.2.0|>=5.2.0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.56|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,<6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.50|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.23|>=8.0.0,<8.1.0|>=8.1.0,<8.1.11`

#### R40

`>=5.4.50,<5.4.56|>=6.4.29,<6.4.50|>=7.3.7,<7.4.0|>=7.4.0,<7.4.23|>=8.0.0,<8.1.0|>=8.1.0,<8.1.11`

#### R41

`>=2.0.0,<3.0.0|>=3.0.0,<4.0.0|>=4.0.0,<5.0.0|>=5.0.0,<5.1.0|>=5.1.0,<5.2.0|>=5.2.0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.56|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,<6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.50|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.23|>=8.0.0,<8.1.0|>=8.1.0,<8.1.11`

#### R42

`>=6.3.0,<6.4.0|>=6.4.0,<6.4.53|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.27|>=8.0.0,<8.1.0|>=8.1.0,<8.1.15|>=8.2.0,<8.2.2`

#### R43

`>=6.2.0,<6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.53|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.27|>=8.0.0,<8.1.0|>=8.1.0,<8.1.15|>=8.2.0,<8.2.2`

#### R44

`>=2.3.0,<3.0.0|>=3.0.0,<4.0.0|>=4.0.0,<5.0.0|>=5.0.0,<5.1.0|>=5.1.0,<5.2.0|>=5.2.0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.59|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,<6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.53|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.27|>=8.0.0,<8.1.0|>=8.1.0,<8.1.15|>=8.2.0,<8.2.2`

#### R45

`>=2.0.0,<3.0.0|>=3.0.0,<4.0.0|>=4.0.0,<5.0.0|>=5.0.0,<5.1.0|>=5.1.0,<5.2.0|>=5.2.0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.57|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,<6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.51|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.24|>=8.0.0,<8.1.0|>=8.1.0,<8.1.12`

#### R46

`>=2.8.44,<3.0.0|>=3.4.14,<4.0.0|>=4.0.14,<5.0.0|>=5.0.0,<5.1.0|>=5.1.0,<5.2.0|>=5.2.0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.56|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,<6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.50|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.23|>=8.0.0,<8.1.0|>=8.1.0,<8.1.11`

#### R47

`>=7.3.0,<7.4.0|>=7.4.0,<7.4.27|>=8.0.0,<8.1.0|>=8.1.0,<8.1.15|>=8.2.0,<8.2.2`

#### R48

`>=4.3.0,<5.0.0|>=5.0.0,<5.1.0|>=5.1.0,<5.2.0|>=5.2.0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.59|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,<6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.53|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.27|>=8.0.0,<8.1.0|>=8.1.0,<8.1.15|>=8.2.0,<8.2.2`

#### R49

`>=7.3.0,<7.4.0|>=7.4.0,<7.4.24|>=8.0.0,<8.1.0|>=8.1.0,<8.1.12`

#### R50

`>=5.4.45,<5.4.59|>=6.4.13,<6.4.53|>=7.1.6,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.27|>=8.0.0,<8.1.0|>=8.1.0,<8.1.15|>=8.2.0,<8.2.2`

#### R51

`>=2.0.0,<3.0.0|>=3.0.0,<4.0.0|>=4.0.0,<5.0.0|>=5.0.0,<5.1.0|>=5.1.0,<5.2.0|>=5.2.0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.55|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,<6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.49|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.22|>=8.0.0,<8.1.0|>=8.1.0,<8.1.10`

#### R52

`>=4.1.0,<4.2.0|>=4.2.0,<4.3.0|>=4.3.0,<4.4.0|>=4.4.0,<5.0.0|>=5.0.0,<5.1.0|>=5.1.0,<5.2.0|>=5.2.0,<5.3.0|>=5.3.0,<5.4.0|>=5.4.0,<5.4.56|>=6.0.0,<6.1.0|>=6.1.0,<6.2.0|>=6.2.0,<6.3.0|>=6.3.0,<6.4.0|>=6.4.0,<6.4.50|>=7.0.0,<7.1.0|>=7.1.0,<7.2.0|>=7.2.0,<7.3.0|>=7.3.0,<7.4.0|>=7.4.0,<7.4.23|>=8.0.0,<8.1.0|>=8.1.0,<8.1.11`

#### R53

`>=3.0.0,<5.8.1`

#### R54

`>=4.0.0,<5.8.1`
