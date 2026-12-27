# Crépuscule

Claude, ChatGPT, Gemini, Mistral et d'autres IA dans une seule application légère, pour Windows et Linux. Tu utilises tes propres comptes, tes clés, ou des modèles installés sur ton ordinateur.

**[Télécharger la dernière version](https://github.com/ManBoyx/crepuscule-versions/releases/latest)** · **[Signaler un problème](https://github.com/ManBoyx/crepuscule-versions/issues/new/choose)**

## Quel fichier prendre ?

| Ton ordinateur | Fichier qui finit par | À savoir |
| --- | --- | --- |
| Windows 10 ou 11, 64 bits | `installateur.exe` | Il télécharge le reste, donc il faut internet. Pas besoin d'être administrateur. |
| Windows, sans rien installer | `portable.zip` | Décompresse le dossier, puis ouvre `crepuscule.exe`. |
| Debian ou Ubuntu, 64 bits | `.deb` | Ubuntu 22.04, Debian 12 ou plus récent. |
| Autre Linux, 64 bits | `.AppImage` | Rends le fichier exécutable, puis ouvre-le. |

Le fichier `.7z` sert à l'installateur : pas besoin de le prendre.

**Windows affiche « Windows a protégé votre ordinateur » ?** L'installateur n'est pas signé. Vérifie d'abord que le fichier vient bien de cette page, puis clique sur « Informations complémentaires » et « Exécuter quand même ».

## Ce que tu installes

- **Crépuscule** : la fenêtre, pour discuter, créer des images et des sons, ou travailler sur un projet de code.
- **Crépuscule (terminal)** : la même chose dans un terminal, avec la commande `crepuscule-cli`.
- **Crépuscule Agent** : une équipe d'agents, chacun avec son métier et son planning.

## Premiers pas

1. Ouvre Crépuscule, puis la page **Connexions**.
2. Relie une IA :
   - colle une clé d'API, le service est reconnu tout seul ;
   - ou sers-toi d'un agent déjà installé, comme Claude Code ou Codex ;
   - ou prends un modèle gratuit qui tourne sur ton ordinateur (voir plus bas).
3. Écris ta première question.

Les services d'IA peuvent être payants. C'est ton compte chez eux qui est utilisé.

## Une IA sur ton ordinateur

Crépuscule regarde ton matériel, conseille un modèle pour « Texte » ou pour « Texte et code », puis l'installe et le règle. Il faut internet pour le télécharger et de la place sur le disque. La vitesse dépend de ton ordinateur.

Tu as déjà Ollama ou LM Studio ? Leurs modèles se relient aussi.

## Tes clés et tes accords

- Tes clés sont rangées dans le coffre du système : le Gestionnaire d'identification sous Windows, le trousseau sous Linux. Sans trousseau sous Linux, elles vont dans un fichier que toi seul peux lire.
- Le mode **« Agir sans demander »** laisse l'IA tout faire sans demander : fichiers, commandes, suppressions et créations payantes. Garde-le éteint pour commencer.

## Pas encore sous Windows

- la dictée ;
- les appels avec un agent ;
- le contrôle de l'écran par un agent.

## Mettre à jour

Crépuscule ne prévient pas encore quand une version sort. Reviens sur cette page, télécharge la nouvelle et installe-la par-dessus.

## Signaler un problème

Le [formulaire](https://github.com/ManBoyx/crepuscule-versions/issues/new/choose) prend deux minutes et demande un compte GitHub. Tout le monde peut lire ce que tu écris : ne mets jamais de clé d'API, de mot de passe ou de discussion privée.

## Vérifier un fichier

Les empreintes sont dans `SHA256SUMS`, avec les téléchargements. Sous Windows, dans PowerShell :

```powershell
Get-FileHash .\nom-du-fichier.exe
```

Le résultat doit être le même que dans `SHA256SUMS`.

## Licences des éléments utilisés

Polices Hanken Grotesk et JetBrains Mono, sous licence OFL 1.1. Les logos des services appartiennent à leurs propriétaires. Crépuscule n'est lié à aucun d'eux.
