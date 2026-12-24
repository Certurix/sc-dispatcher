<div align="center">

<img src="images/icone.png" alt="" width="96">

# SC Dispatcher

**Le poste de commandement de votre organisation Star Citizen.**

[![Version](https://img.shields.io/github/v/release/Certurix/sc-dispatcher?include_prereleases&label=version&color=0f6cbd)](https://github.com/Certurix/sc-dispatcher/releases)
![Windows](https://img.shields.io/badge/Windows-x64-0f6cbd)
![Bêta](https://img.shields.io/badge/statut-b%C3%AAta-f2a33a)

[Télécharger](https://github.com/Certurix/sc-dispatcher/releases) · [Installation](#installation) · [En jeu](#en-jeu) · [Questions fréquentes](#questions-fréquentes) · [Signaler un problème](https://github.com/Certurix/sc-dispatcher/issues)

</div>

![Une mission en cours dans SC Dispatcher, avec le fil des événements, l'équipage et les incidents à signaler](images/conduite.png)

Une opération à dix joueurs, c'est vite le chaos : la moitié des ordres se perd en vocal, personne ne sait qui est arrivé, et on découvre trop tard qu'un vaisseau n'a plus de boucliers.

SC Dispatcher rassemble tout ça au même endroit. Le chef prépare la mission et donne ses ordres, chacun répond d'un clic ou d'une touche, et toute l'équipe voit où en est l'opération. L'application est gratuite et tourne sous Windows.

## Ce que vous pouvez faire

**Avant la mission**, fixez l'objectif, l'heure et le point de ralliement, puis répartissez les joueurs dans les vaisseaux. La mission est aussi annoncée sur le Discord de votre organisation.

**Pendant**, suivez en direct qui est prêt, qui a exécuté l'ordre et qui a des ennuis. Un contact hostile ou une panne de carburant se signale en un clic, sans couper la parole à personne.

**Après**, relisez le rapport : l'application en prépare un avec la durée, les présences et ce qui s'est passé. Il ne reste qu'à le corriger et à le publier.

## Installation

SC Dispatcher s'utilise avec une organisation. Demandez d'abord à un administrateur de la vôtre de vous ajouter aux membres.

1. Téléchargez le fichier `.exe` de la [version la plus récente](https://github.com/Certurix/sc-dispatcher/releases).
2. Lancez-le. Windows peut afficher un avertissement, car l'application n'a pas de certificat payant : cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. Connectez-vous avec votre compte Discord.

C'est tout. L'application vous préviendra quand une mise à jour sortira.

## En jeu

Pas besoin de quitter Star Citizen pour suivre la mission : appuyez sur <kbd>F3</kbd> et elle s'affiche par-dessus le jeu.

![SC Dispatcher ouvert par-dessus le jeu, avec les incidents à signaler, l'équipage et l'état du vaisseau](images/overlay.png)

| Touche | Ce qu'elle fait |
| --- | --- |
| <kbd>F3</kbd> | Ouvre ou ferme l'affichage |
| <kbd>F3</kbd> puis <kbd>1</kbd> à <kbd>4</kbd> | Signale un de vos quatre incidents favoris |
| <kbd>F3</kbd> puis <kbd>5</kbd> | Annule le signalement (vous avez trois secondes) |
| <kbd>Inser</kbd> | Répond « C'est fait » à un ordre, ou confirme l'incident proposé |

Vous préférez d'autres touches ? Changez-les dans **Mon jeu > Raccourcis**.

### Relier Star Citizen

C'est facultatif, mais pratique. Une fois le jeu relié, l'application affiche l'état de votre vaisseau et vous propose de signaler une attaque ou une panne dès qu'elle arrive. La page **Mon jeu** vous guide pas à pas.

Vous pouvez même la laisser signaler à votre place votre arrivée au point de ralliement, une attaque, ou le fait que vous êtes à terre. C'est désactivé au départ : à vous de choisir dans **Paramètres > En jeu**.

## Questions fréquentes

<details>
<summary><b>Est-ce que l'application triche ou modifie le jeu ?</b></summary>
<br>

Non. Elle passe par le SDK officiel de Star Citizen, ne touche pas aux fichiers du jeu, ne lit pas sa mémoire et ne joue jamais à votre place.

</details>

<details>
<summary><b>Qu'est-ce que mon organisation voit de mon jeu ?</b></summary>
<br>

Seulement ce que vous signalez ou enregistrez, vos réponses aux ordres, et les signalements automatiques si vous les avez activés. Le reste des données du jeu ne quitte pas votre PC. Les incidents apparaissent aussi sur le Discord de l'organisation.

</details>

<details>
<summary><b>Rien ne s'affiche par-dessus le jeu.</b></summary>
<br>

Passez Star Citizen en mode fenêtré sans bordure. Vérifiez aussi que l'overlay est activé dans **Paramètres > En jeu**.

</details>

<details>
<summary><b>Les touches ne répondent pas en jeu.</b></summary>
<br>

Le jeu tourne sans doute en administrateur. Fermez-le, puis relancez le RSI Launcher normalement, sans « Exécuter en tant qu'administrateur ».

</details>

<details>
<summary><b>Je prends le <code>.exe</code> ou le <code>.msi</code> ?</b></summary>
<br>

Le `.exe`. Le `.msi` sert à installer l'application pour tous les utilisateurs d'un PC, et demande les droits d'administrateur. N'installez pas les deux.

</details>

## Un problème, une idée ?

SC Dispatcher est encore en bêta, et vos retours aident vraiment à l'améliorer. [Ouvrez une issue](https://github.com/Certurix/sc-dispatcher/issues) pour signaler un bug ou proposer une idée. Elle sera publique, donc évitez d'y mettre des informations personnelles.

---

<sub>Projet de fans non officiel, ni approuvé ni soutenu par Cloud Imperium Games ou Roberts Space Industries.</sub>
