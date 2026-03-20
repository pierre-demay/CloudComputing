# Analyse d'un Outil de Smart Contract

Groupe : Pierre · Alexandre · Hugo

---

## Phase 1 — Observation de l'interface

### 1.1 — Ce que vous voyez sans wallet

Les résultats du vote s'affichent-ils avant que vous ayez connecté MetaMask ?

Oui.

Si oui : comment est-ce possible ?

Grâce à la transparence de la blockchain : les données d'un smart contract sont publiques et lisibles par tous, sans avoir besoin de wallet. Le frontend fait des appels en lecture gratuits via les fonctions view du contrat.

Éléments identifiés dans l'interface :

- Adresse du contrat déployé : oui, dans la section Smart Contract et dans le footer
- Lien vers Etherscan : oui, boutons "Voir le contrat", "Transactions", "Events"
- Nombre de votes par candidat : oui, dans la section Candidats avec les barres de progression
- Historique des transactions : oui, dans le Blockchain Explorer
- Explication du fonctionnement : oui, dans l'accordéon "Comment fonctionne le vote on-chain"

---

### 1.2 — Connexion MetaMask

Quelle information nouvelle s'affiche après connexion ?

L'adresse publique du wallet, le solde en SepoliaETH, et les boutons "Voter" sous chaque candidat.

MetaMask a-t-il demandé un mot de passe ou un login ?

Non. Juste une autorisation de partager l'adresse publique.

Qu'est-ce que cela vous dit sur le modèle d'authentification Web3 par rapport au Web2 ?

En Web2 on a un login/mot de passe stocké sur un serveur. En Web3 l'identité c'est la paire de clés du wallet. Pas de serveur, pas de mot de passe, l'utilisateur contrôle son identité lui-même.

---

## Phase 2 — Voter et observer la transaction

### 2.1 — Envoyer un vote

Quelle adresse de contrat est indiquée dans la popup MetaMask ?

0x291Ac3C6a92dF373dEa40fee62Ad39831B8A1DDC

Quel est le coût en gas estimé affiché ?

[À COMPLÉTER — environ 70 000 – 90 000 unités de gas]

Pourquoi votre vote coûte-t-il du gas ?

Parce que voter modifie l'état de la blockchain (écriture en storage). Sur l'EVM chaque opération a un coût en gas. Les écritures sont les plus chères. Le gas rémunère les validateurs et empêche le spam.

---

### 2.2 — Analyser la transaction confirmée

Hash de votre transaction : [À COMPLÉTER]

- Numéro du bloc : [À COMPLÉTER]
- Timestamp du bloc : [À COMPLÉTER]
- Gas utilisé (gasUsed) : [À COMPLÉTER]
- Gas limit fixé : [À COMPLÉTER]
- Statut : Success
- Fonction appelée : vote(uint256 candidateIndex)

Qu'est-ce que gasUsed ? Pourquoi est-il inférieur au gasLimit ?

gasUsed c'est le gas réellement consommé par la transaction. gasLimit c'est le maximum autorisé, une marge de sécurité. Le gasLimit est toujours plus haut pour éviter un échec. La différence n'est pas facturée.

---

### 2.3 — Le cooldown de 3 minutes

Que se passe-t-il ?

Un compte à rebours s'affiche et les boutons "Voter" disparaissent pendant 3 minutes.

Cette restriction est-elle dans le frontend ou dans le smart contract ?

Dans le smart contract. La fonction vote() contient un require() qui vérifie le cooldown. Même en modifiant le frontend, la transaction serait rejetée par la blockchain.

Quelle variable Solidity et quelle fonction permettent ce mécanisme ?

- Variable : mapping(address => uint256) public lastVoteTime
- Constante : uint256 public constant COOLDOWN = 3 minutes
- Fonction : getTimeUntilNextVote(address voter)
- Vérification : require() dans vote() qui compare block.timestamp à lastVoteTime[msg.sender] + COOLDOWN

---

## Phase 3 — Investigation on-chain via Etherscan

### 3.1 — Onglet "Transactions"

Combien de transactions ce contrat a-t-il reçues au total ?

[À COMPLÉTER sur Etherscan]

Quelle est la date et l'heure de la toute première transaction (le déploiement) ?

[À COMPLÉTER sur Etherscan]

Pourquoi la première transaction est-elle différente des suivantes ?

La première c'est le déploiement du contrat (méthode : Contract Creation). Elle envoie le bytecode à la blockchain et crée l'adresse du contrat. Les suivantes sont des appels à vote().

---

### 3.2 — Onglet "Events"

Quel est le nom de l'event émis à chaque vote ?

Voted

Cet event contient deux paramètres. Lesquels ?

voter (address) et candidateIndex (uint256)

Pourquoi émettre un event plutôt que simplement modifier une variable ?

Une variable d'état stocke juste la valeur actuelle, pas l'historique. Un event c'est un log moins cher en gas qui permet au frontend d'écouter les votes en temps réel et de reconstituer l'historique. Le contrat fait les deux : il modifie voteCount ET émet Voted.

---

### 3.3 — Onglet "Contract" (code source vérifié)

Le code source est-il visible ?

Oui.

Quelle ligne vérifie le cooldown de 3 minutes ?

Le require() dans vote() :
require(lastVoteTime[msg.sender] == 0 || block.timestamp >= lastVoteTime[msg.sender] + COOLDOWN, "Cooldown actif, attendez avant de revoter")

Que se passe-t-il si cette condition n'est pas respectée ?

La transaction est annulée (revert) avec le message d'erreur. L'état ne change pas mais le gas est quand même consommé.

---

### 3.4 — Analyse d'un bloc via le Blockchain Explorer

- parentHash : [À COMPLÉTER]
- gasUsed (transaction) : [À COMPLÉTER]
- gasLimit (bloc) : [À COMPLÉTER]
- Validateur (miner) : [À COMPLÉTER]

Qu'est-ce que le parentHash ? Pourquoi est-il fondamental pour l'immuabilité ?

C'est le hash du bloc précédent. Chaque bloc est lié au précédent par ce hash. Si on modifie un bloc son hash change, ça invalide le bloc suivant, et ainsi de suite. C'est ce qui rend la blockchain immuable.

Le bloc précédent contient-il aussi un vote ?

Probablement non. Un bloc est créé toutes les 12s et contient les transactions de tout le réseau pas juste de cette dApp. Il faudrait que deux personnes votent en moins de 12s.

---

## Phase 4 — Analyse critique

### 4.1 — Ce que la blockchain apporte ici

- Immuabilité : oui, les votes ne peuvent pas être modifiés une fois confirmés, pas de fonction de suppression dans le contrat.
- Transparence : oui, les résultats sont lisibles par tous sans wallet et vérifiables sur Etherscan.
- Désintermédiation : oui, pas de serveur central, le contrat tourne sur la blockchain et le frontend est juste une interface.
- Décentralisation : partiellement, le contrat s'exécute de façon décentralisée mais les candidats ont été choisis par le déployeur seul.

---

### 4.2 — Les limites

Ce vote est-il vraiment anonyme ?

Non. L'event Voted enregistre l'adresse du votant et le candidat choisi. Tout est visible sur Etherscan. C'est pseudonyme pas anonyme.

Un utilisateur technique pourrait-il contourner le cooldown ?

Oui. Il suffit de créer plusieurs wallets et voter depuis chaque adresse. Le cooldown est par adresse pas par personne.

N'importe qui pourrait-il déployer une interface différente connectée au même contrat ?

Oui. Le contrat est public et l'ABI visible sur Etherscan. N'importe qui peut créer un autre frontend. Le développeur ne contrôle pas l'accès au contrat, seulement son interface.

---

### 4.3 — Verdict final

La dApp est bien conçue pour un usage pédagogique : transparence, immuabilité et suivi de transaction fonctionnent bien. Mais pour un vrai vote il manque l'anonymat (les votes sont publics) et la protection contre le multi-compte. L'usage de la blockchain est justifié pour la transparence mais pas suffisant seul pour un vote démocratique.