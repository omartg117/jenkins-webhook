# TP — Intégration Slack avec Jenkins (Pipeline CI)

**Étudiant :** Omar Taghrot  
**Branche :** `SlackPipeLine-omartaghrot`  
**Dépôt :** https://github.com/omartg117/jenkins-webhook

## 1. Objectif

Mettre en place un pipeline Jenkins qui :

1. se déclenche automatiquement à chaque `push` sur GitHub (webhook) ;
2. compile un projet Java avec Maven ;
3. envoie le résultat (**SUCCESS** ou **FAILURE**) dans un canal Slack.

## 2. Architecture

```
GitHub (push) ──webhook──▶ ngrok (URL publique HTTPS) ──▶ Jenkins (localhost:8080)
                                                              │
                                                    Build Maven (Jenkinsfile)
                                                              │
                                                              ▼
                                                  Slack (#jenkins) via bot "Jenkins"
```

## 3. Contenu de la branche

| Fichier | Rôle |
|---|---|
| `pom.xml` | Configuration Maven (Java 17) |
| `src/main/java/App.java` | Programme Java simple à compiler |
| `Jenkinsfile` | Pipeline : build Maven + notification Slack |
| `README.md` | Ce document |

![Branche et fichiers](images/01-branche-et-fichiers.png)

### `Jenkinsfile`

```groovy
pipeline {
    agent any
    tools { maven 'M3' }
    stages {
        stage('Build') {
            steps {
                sh 'mvn -B clean package'
            }
        }
    }
    post {
        success {
            slackSend channel: '#jenkins', color: 'good',
                message: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
        }
        failure {
            slackSend channel: '#jenkins', color: 'danger',
                message: "FAILURE: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
        }
    }
}
```

## 4. Mise en place

### 4.1 Webhook GitHub avec ngrok

Jenkins tourne en local ; GitHub ne peut pas l'atteindre directement. ngrok crée une URL publique :

```bash
ngrok config add-authtoken <TOKEN>
ngrok http 8080
```

Dans GitHub : **Settings → Webhooks → Add webhook**

- Payload URL : `https://<adresse-ngrok>/github-webhook/`
- Content type : `application/json`
- Événement : *Just the push event*

![Webhook GitHub actif](images/02-webhook-github.png)

ngrok reçoit bien les requêtes `POST /github-webhook/` avec le code `200 OK` :

![Requêtes reçues par ngrok](images/03-ngrok-requetes.png)

### 4.2 Application Slack

1. Création du canal `#jenkins` dans l'espace de travail Slack.
2. Création d'une application **Jenkins** sur https://api.slack.com/apps à partir d'un manifest (bot user + droits `chat:write`, `channels:read`, `groups:read`, `chat:write.customize`).
3. Installation de l'application dans l'espace de travail, récupération du *Bot User OAuth Token*.
4. Invitation du bot dans le canal : `/invite @Jenkins`.

![Manifest de l'application Slack](images/04-manifest-slack.png)

### 4.3 Configuration de Jenkins

- Plugin installé : **Slack Notification**.
- Outil Maven nommé `M3` (installation automatique) dans *Manage Jenkins → Tools*.
- *Manage Jenkins → System → Slack* : workspace, credential (Secret text contenant le token du bot), canal par défaut `#jenkins`, option **Custom slack app bot user** cochée.

Le test de connexion renvoie **Success** :

![Configuration Slack dans Jenkins](images/05-jenkins-slack-success.png)

### 4.4 Pipeline Multibranch

*New Item → Multibranch Pipeline → Branch Sources → GitHub* avec l'URL du dépôt, mode de build **by Jenkinsfile**. Jenkins détecte automatiquement les branches `main` et `SlackPipeLine-omartaghrot` :

![Scan du dépôt](images/06-scan-repository.png)

## 5. Résultats d'exécution

Le build **#5** de la branche `SlackPipeLine-omartaghrot` se termine avec succès (durée : 23 s) :

![Build 5 réussi](images/07-build-5-success.png)

Slack reçoit les notifications du bot Jenkins : l'échec du build #2, puis le succès du build #5 :

![Messages dans Slack](images/08-messages-slack.png)

## 6. Problème rencontré et solution

Le build **#2** a échoué avec l'erreur :

```
java.io.IOException: Batch scripts can only be run on Windows nodes
```

**Cause :** le `Jenkinsfile` utilisait `bat`, réservé à Windows, alors que le nœud Jenkins fonctionne sous Linux.  
**Solution :** remplacer `bat 'mvn -B clean package'` par `sh 'mvn -B clean package'`.  
Après la correction, le build passe au vert et Slack affiche **SUCCESS**.

## 7. Conclusion

La chaîne complète fonctionne : un `push` sur GitHub déclenche Jenkins via ngrok, le projet est compilé avec Maven, et le résultat est notifié automatiquement dans Slack. L'échec du build #2 a aussi confirmé que les notifications `FAILURE` fonctionnent.
