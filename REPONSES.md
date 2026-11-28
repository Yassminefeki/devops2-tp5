# TP5 — Réponses

**Nom Prénom : Yassmine Feki**

> Répondez sous chaque question. Si vous avez utilisé `scripts/rattrapage.sh`, indiquez ici pour quelle(s) partie(s) :

**Rattrapage :** Je n'ai utilisé aucun script `scripts/rattrapage.sh`.

## Partie 1 — Intégration continue

**Q1.** Mettez en correspondance le job Jenkins `site-cours-ci` de la séance 6 et `ci.yml` : qu'est-ce qui remplace *Provide Node & npm*, l'étape shell, la publication JUnit ? Qui fournit la machine qui exécute le job ?

Dans `ci.yml`, `actions/setup-node@v7` remplace *Provide Node & npm* : il installe Node.js 22 et configure npm. Les commandes `run` remplacent l'étape shell Jenkins et exécutent notamment `npm run lint` et `npm run test:unit`. Dans ce TP, il n'y a pas de publication JUnit : les résultats sont lus directement dans les logs et le résumé GitHub Actions. Enfin, le job s'exécute sur un runner Ubuntu fourni automatiquement par GitHub grâce à `runs-on: ubuntu-latest`.

**Q2.** À quoi sert `cache: npm` ? Pourquoi `npm ci` et pas `npm install` en intégration continue ?

`cache: npm` conserve les paquets déjà téléchargés afin d'accélérer les prochaines exécutions du workflow. `npm ci` est préférable en CI parce qu'il installe exactement les versions enregistrées dans `package-lock.json` et repart d'une installation propre. Cela rend les builds reproductibles et évite qu'une modification automatique ou le choix d'une autre version ne rende le résultat différent.

**Q3.** Le run rouge est apparu *après* le push. Que faudrait-il configurer sur GitHub pour qu'un code rouge ne puisse jamais arriver sur `main` ?

Il faut protéger la branche `main` avec une règle de protection exigeant que le workflow `CI` réussisse avant toute fusion. Les modifications doivent donc passer par une Pull Request, puis les tests doivent être verts dans le runner GitHub avant que le bouton de fusion soit autorisé.

## Partie 2 — Kubernetes

**Q4.** Deployment ou Service : lequel crée les pods, lequel leur donne une adresse ? Pourquoi le front joint-il `http://strapi:1337` et pas l'IP d'un pod ?

Le `Deployment` du front maintient les pods : il en crée, les redémarre et remplace ceux qui tombent. Le `Service` fournit une adresse réseau stable et répartit les requêtes vers les pods sélectionnés. Le front utilise `http://strapi:1337` parce que Kubernetes résout `strapi` par DNS interne vers le Service portant ce nom. L'IP d'un pod est temporaire et peut changer après un redémarrage ou une mise à l'échelle.

**Q5.** Qu'avez-vous observé au démarrage de Strapi, sans `depends_on` ? Pourquoi cela finit-il par fonctionner ? À quoi sert la `readinessProbe` ?

Au démarrage, Strapi peut essayer de joindre PostgreSQL avant que celui-ci soit prêt. Il peut donc démarrer, échouer ou redémarrer plusieurs fois, sans que Kubernetes déploie les services selon un ordre imposé. Cela finit par fonctionner parce que Kubernetes relance le pod jusqu'à ce que PostgreSQL réponde. La `readinessProbe` vérifie régulièrement que PostgreSQL ou Strapi est réellement prêt ; tant qu'elle échoue, le pod n'est pas considéré disponible et ne reçoit pas de trafic via le Service.

**Q6.** Après `kubectl delete pod` sur un pod du front, puis sur `postgres-0`, que s'est-il passé ? Pourquoi les cours ont-ils survécu ?

Après la suppression d'un pod du front, le `Deployment` a immédiatement créé un nouveau pod pour conserver trois réplicas. Après la suppression de `postgres-0`, le `StatefulSet` a recréé le même pod avec son identité stable. Les cours ont survécu grâce au `PersistentVolumeClaim` lié au `StatefulSet`, qui a conservé les données PostgreSQL sur le volume persistant.

**Q7.** Le Secret est-il chiffré (`kubectl -n cours get secret cours-secrets -o yaml`) ? Quel est le risque d'un Secret commité dans un dépôt public ? Citez une solution.

Le `Secret` affiche les valeurs principalement en base64, ce qui est un encodage, pas du chiffrement. Toute personne ayant accès au fichier peut facilement les décoder. Dans un dépôt public, elles seraient donc exposées à tous. Une solution consiste à ne jamais versionner les vraies valeurs et à utiliser un outil comme External Secrets, Sealed Secrets ou un coffre externe, avec les autorisations Kubernetes adéquates.

## Partie 3 — GitOps

**Q8.** Push ou pull : qui applique les manifests sur le cluster ? Pourquoi la CI n'a-t-elle besoin d'aucun accès au cluster, ni votre poste d'aucune connexion entrante ?

C'est le modèle pull : Argo CD tourne dans le cluster et récupère les manifests depuis Git, puis il les applique avec ses propres droits Kubernetes. GitHub Actions construit et publie les images mais n'a donc pas besoin d'accéder à minikube. De même, votre poste n'a besoin d'aucune connexion entrante : il suffit qu'Argo CD puisse sortir vers GitHub et que le cluster puisse récupérer les images.

**Q9.** Après `kubectl scale … --replicas=3`, que s'est-il passé ? Dans quel cas `selfHeal` est-il précieux, dans quel cas est-il gênant ?

Après un changement manuel du nombre de réplicas, Argo CD a comparé l'état réel à Git et a restauré les trois réplicas déclarées dans le manifeste. `selfHeal` est précieux lorsqu'on veut détecter une dérive ou une modification accidentelle. Il peut être gênant pour une intervention temporaire dans le cluster, car il annule immédiatement les réglages manuels qui ne sont pas encore enregistrés dans Git.

**Q10.** Pourquoi a-t-on réglé l'intervalle de lecture de Git à 30 s ? Comment Argo CD serait-il prévenu d'un commit en entreprise ?

L'intervalle de 30 secondes permet à Argo CD de vérifier régulièrement une nouvelle version sans autre configuration, avec un court délai de synchronisation. En entreprise, il serait préférable d'utiliser un webhook Git vers Argo CD : chaque push déclenche immédiatement une vérification et une synchronisation, sans attendre le prochain polling.

## Partie 4 — Release de bout en bout

**Q11.** Après le push du nouveau titre sans tag, pourquoi le site n'a-t-il pas changé ? Distinguez intégration continue, livraison continue et déploiement continu.

Un push sans tag déclenche la CI, pas le workflow `Release`, donc aucun manifeste ni nouvelle image n'est mis à jour. L'intégration continue vérifie automatiquement le code et les tests. La livraison continue prépare une version publiable et peut mettre à jour l'état livré dans Git ; ici, elle le fait uniquement à partir d'un tag. Le déploiement continu va plus loin : Argo CD détecte automatiquement l'état nouveau dans Git et synchronise le cluster sans commande humaine.

**Q12.** Décrivez la chaîne qui va du tag `v0.3.0` aux nouveaux pods en citant chaque job et qui fait quoi. Pourquoi le commit du bot ne relance-t-il aucun workflow ?

Le push du tag `v0.3.0` déclenche `Release`. Le job `ci` récupère le code, installe les dépendances et lance les tests. S'ils passent, `image` construit l'image du front puis la publie dans GHCR sous `ghcr.io/yassminefeki/cours-front:0.3.0`. Le job `livrer` modifie ensuite `k8s/kustomization.yaml` et pousse sur `main` un commit signé comme `github-actions[bot]`, « Livre ...:0.3.0 ». Argo CD constate ce changement Git, applique les manifests et réalise un rolling update des pods du front. Le commit du bot ne relance aucun workflow : il est poussé avec le `GITHUB_TOKEN`, dont les événements GitHub ne déclenchent normalement pas une autre exécution automatiquement. C'est aussi pour éviter une boucle où le commit de livraison relancerait en permanence la chaîne.

**Q13.** `v0.3.1` : quel job a échoué, lesquels ont été ignorés ? Pourquoi le cluster n'a-t-il pas bougé ?

Le job `ci` du workflow `Release` a échoué à cause du test de tri cassé. Les jobs `image` et `livrer` ont été ignorés (`skipped`) grâce aux dépendances `needs`. Aucun commit de livraison n'a été créé et `k8s/kustomization.yaml` est resté sur `0.3.0` : Argo CD n'avait donc aucune nouvelle version à appliquer.

**Q14.** Rollback par `git revert` ou par le bouton *Rollback* d'Argo CD : pourquoi Git ? Que montre `git log --oneline k8s/kustomization.yaml` ?

Git est utilisé pour le rollback parce qu'il conserve la version antérieure comme nouvel état vérifiable et traçable. `git revert` annule aussi clairement le commit du bot « Livre ghcr.io/yassminefeki/cours-front:0.3.0 » au lieu de modifier l'état du cluster à la main. Le bouton Rollback d'Argo CD peut revenir temporairement en arrière, mais le `selfHeal` remettrait ensuite l'état déclaré dans Git. La commande `git log --oneline k8s/kustomization.yaml` montre l'historique des commits ayant modifié la version des images dans ce fichier ; elle permet d'identifier précisément le commit à annuler.

**Q15.** Pourquoi `ImagePullBackOff` quand le package est privé ? Comment déployer depuis un registre privé ?

Kubernetes essaie de télécharger l'image sans posséder d'autorisation sur le package privé. Après plusieurs échecs, l'état `ImagePullBackOff` apparaît. Pour déployer depuis un registre privé, il faut créer un Secret Kubernetes de type `docker-registry` contenant les identifiants GHCR, puis référencer ce Secret avec `imagePullSecrets` dans le pod ou le ServiceAccount utilisé.

## Partie 5 — Synthèse

**Q16.** Comparez la séance 6 et ce TP (Jenkins / GitHub Actions, Ansible / Argo CD, Compose / Kubernetes, Nexus / GHCR) : un avantage de chaque côté. Kustomize ou Helm : lequel pour votre application, lequel pour installer Argo CD, et pourquoi ?

Dans la séance 6, Jenkins centralise bien les jobs et Ansible pousse explicitement l'état sur une VM ; on garde ainsi un modèle simple à comprendre. Dans ce TP, GitHub Actions fournit les runners sans serveur à administrer, Argo CD applique de façon déclarative l'état Git, Kubernetes maintient les pods et Services, et GHCR s'intègre à GitHub. Compose reste cependant plus léger pour une petite application locale.

Pour cette application, j'utiliserais Kustomize : les manifests sont déjà simples, proches de Kubernetes natif et adaptés à des variantes limitées. Pour installer Argo CD, j'utiliserais plutôt Helm : les versions du logiciel, ses paramètres et ses composants sont déjà empaquetés dans un chart maintenu, ce qui évite de gérer manuellement tous les manifests.

**Q17.** Les tests E2E Playwright ne font pas partie de la chaîne. Où les placeriez-vous dans une chaîne GitOps ?

Je les placerais dans un environnement de validation, idéalement sur une Pull Request ou dans un namespace éphémère. Le workflow construirait ou téléchargerait l'image, déploierait celle-ci avec un état Git de test, puis Playwright vérifierait les parcours utilisateurs avant toute livraison. Dans le workflow `Release`, une étape E2E pourrait aussi tourner après un déploiement Argo sur un staging : si les tests échouent, on ne met pas à jour la cible de production. Cela garde une chaîne GitOps cohérente : Git décrit l'état à tester, Argo l'applique, puis les tests donnent leur feu vert.
