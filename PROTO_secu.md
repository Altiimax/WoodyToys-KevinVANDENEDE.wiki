## Analyse de sécurité
- Identification des risques

- Contre-mesures contrant les risques identifiés

- Choix des contre-mesures et justification.

- Identification des risques résiduels (non-couverts par des contre-mesures)

## Contre-mesures mises en place
Liste des contre-mesures réellement mises en place sur les VPS et leur configuration (Fail2Ban, Firewall etc.) + état des lieux de leur fonctionnement.

- [ ] Création d'un profil utilisateur autre que root ( + 1 profil pour Madame VDS) => Mettre ensuite les 2 profils en Sudoers et supprimer le root. ==> _Ici ca permet d'éviter les attaque root_.
- [ ] Mise en place de Fail2Ban ==> _Evite les tentatives de connexions en brute force._
- [ ] Connexion en ssh ==> _Plus sécuriser que connexion avec mot de passe!_
- [ ] Changer le port du SSH (__normalement mais ici par simplicité pour VDS laisser le port 22 mais parler de cette soluce!!__)