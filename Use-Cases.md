# Schéma des Use Cases

![uc_ek drawio](https://user-images.githubusercontent.com/114054413/219409628-51dbfb97-8fb6-4707-80f1-bcf27294d4ac.png)

# Use Cases sous forme de tableau
# Cas 1 Menu principal
### Cas 1.1 (Lancer une partie)
| Cas d'utilisation | Lancer une partie |
| ------ | ------ |
| Acteur: | Utilisateur |
| Pré-condition: | Démarrer Eternal Kingdoom |
| Déroulement: | Cliquer sur le bouton jouer lance une partie |
| Déroulement alternatif: | - |
| Post-condition: | Une partie se lance |

### Cas 1.2.1 (Ouvrir les crédits)
| Cas d'utilisation | Ouvrir les crédits |
| ------ | ------ |
| Acteur: | Utilisateur |
| Pré-condition: | Démarrer Eternal Kingdoom |
| Déroulement: | Cliquer sur le bouton crédit ouvre un message avec le logo de la HE-Arc et les crédits |
| Déroulement alternatif: | - |
| Post-condition: | Les crédits sont ouverts |

### Cas 1.2.2 (Quitter les crédits)
| Cas d'utilisation | Quitter les crédits |
| ------ | ------ |
| Acteur: | Utilisateur |
| Pré-condition: | Ouvrir les crédits |
| Déroulement: | Cliquer sur le bouton quitter de la fenêtre ou le bouton retour ferme les crédits et on se retrouve sur le menu principal |
| Déroulement alternatif: | - |
| Post-condition: | Les crédits sont ouverts |

### Cas 1.3 (Quitter le jeu)
| Cas d'utilisation | Quitter le jeu |
| ------ | ------ |
| Acteur: | Utilisateur |
| Pré-condition: | Démarrer Eternal Kingdoom |
| Déroulement: | Cliquer sur le bouton quitter ferme l'application |
| Déroulement alternatif: | - |
| Post-condition: | L'application est éteinte |

# Cas 2 Déroulement du jeu
### Cas 2.1 (Quitter le jeu)
| Cas d'utilisation | Quitter le jeu |
| ------ | ------ |
| Acteur: | Utilisateur |
| Pré-condition: | Une partie est lancée |
| Déroulement: | Cliquer sur le bouton quitter de la fenêtre lance un message de confirmation, si il est accepté, la partie s'arrête et on se retrouve au menu principal |
| Déroulement alternatif: | - |
| Post-condition: | On se retrouve au menu d'accueil |

### Cas 2.2 (Carte de base affichée)
| Cas d'utilisation | Carte de base affichée |
| ------ | ------ |
| Acteur: | Utilisateur |
| Pré-condition: | Une partie est lancée, une carte aléatoire de type basique s'affiche |
| Déroulement: | Le joueur choisit une des 2 réponses possibles au scénario de la carte. Selon la réponse, les jauges sont impactées |
| Déroulement alternatif: | - |
| Post-condition: | La prochaine carte s'affiche et le nombre d'année s'incrémente de 1 |

### Cas 2.3 (Carte énigme affichée)
| Cas d'utilisation | Carte énigme affichée |
| ------ | ------ |
| Acteur: | Utilisateur |
| Pré-condition: | Une partie est lancée, une carte aléatoire de type énigme s'affiche |
| Déroulement: | Le joueur choisit une des 2 réponses possibles au scénario de la carte. S'il accepte l'énigme, une énigme se lance |
| Déroulement alternatif: | Le joueur choisit une des 2 réponses possibles au scénario de la carte. S'il refuse l'énigme, les jauges sont impactées |
| Post-condition: | L’énigme se lance |
| Post-condition alternative: | La prochaine carte s'affiche et le nombre d'année s'incrémente de 1 |

### Cas 2.4 (Énigme donnée)
| Cas d'utilisation | Énigme donnée|
| ------ | ------ |
| Acteur: | Utilisateur |
| Pré-condition: | Une partie est lancée, une carte aléatoire de type énigme a été acceptée|
| Déroulement: | Une énigme est donnée et le joueur a le choix entre 4 réponses. Selon la réponse, les jauges sont impactées au retour sur la partie|
| Déroulement alternatif: | - |
| Post-condition: | La partie continue |
| Post-condition alternative: | La prochaine carte s'affiche et le nombre d'année s'incrémente de 1 |

### Cas 2.5 (Carte combat affichée)
| Cas d'utilisation | Carte combat affichée |
| ------ | ------ |
| Acteur: | Utilisateur |
| Pré-condition: | Une partie est lancée, une carte aléatoire de type combat s'affiche |
| Déroulement: | Le joueur choisit une des 2 réponses possibles au scénario de la carte. S'il accepte le combat, un combat se lance |
| Déroulement alternatif: | Le joueur choisit une des 2 réponses possibles au scénario de la carte. S'il refuse le combat, les jauges sont impactées |
| Post-condition: | Le combat se lance |
| Post-condition alternative: | La prochaine carte s'affiche et le nombre d'année s'incrémente de 1 |

### Cas 2.6 (Combat lancé)
| Cas d'utilisation | Combat lancé|
| ------ | ------ |
| Acteur: | Utilisateur |
| Pré-condition: | Une partie est lancée, une carte aléatoire de type Combat a été acceptée|
| Déroulement: | L’ennemi annonce avant son tour s'il va réaliser une attaque forte ou faible, le joueur peut ensuite choisir d'attaquer ou de se défendre. Puis l'ennemi attaque et le joueur réalise son action, les dégâts sont enfin appliqué. Ceci est répété jusqu'à ce qu'un des 2 meurt. Si le joueur est le dernier en vie, il a gagné sinon il a perdu. Les jauges sont impactées selon le résultat |
| Déroulement alternatif: | - |
| Post-condition: | La partie continue |
| Post-condition alternative: | La prochaine carte s'affiche et le nombre d'année s'incrémente de 1 |

### Cas 2.7 (Joueur perd)
| Cas d'utilisation | Joueur perd|
| ------ | ------ |
| Acteur: | Système|
| Pré-condition: | Une partie est en cours |
| Déroulement: | Le joueur atteint 0 dans une de ses jauges, il meurt donc selon la jauge vidée. Le menu de fin s'affiche avec le nombre d'année survécus et la cause de la mort |
| Déroulement alternatif: | - |
| Post-condition: | La partie est terminée |

### Cas 2.8 (Joueur gagne)
| Cas d'utilisation | Joueur gagne |
| ------ | ------ |
| Acteur: | Système|
| Pré-condition: | Une partie est en cours |
| Déroulement: | Le joueur survit jusqu'à sa 99ème année et décède sereinement. Le menu de fin s'affiche avec le nombre d'année survécus et la cause de la mort |
| Déroulement alternatif: | - |
| Post-condition: | La partie est terminée |

# Cas 3 Menu Fin
### Cas 3.1 (Rejouer)
| Cas d'utilisation | Rejouer |
| ------ | ------ |
| Acteur: | Utilisateur |
| Pré-condition: | Terminer une partie |
| Déroulement: | Cliquer sur le bouton rejouer lance une nouvelle partie |
| Déroulement alternatif: | - |
| Post-condition: | Une partie se lance |

### Cas 3.2 (Quitter le jeu)
| Cas d'utilisation | Quitter le jeu |
| ------ | ------ |
| Acteur: | Utilisateur |
| Pré-condition: | Terminer une partie |
| Déroulement: | Cliquer sur le bouton quitter ferme l'application |
| Déroulement alternatif: | - |
| Post-condition: | L'application est éteinte |

[Retour Home](Home)