# Ma Vie — Guide de design (v4)

Méthode inspirée des **Human Interface Guidelines d'Apple** et de **Material Design 3 (Google)** :
on part des besoins, on organise l'information, puis on applique un système de design unique.

## 1. Principes
1. **Clarté** — une page = une question. Le chiffre clé d'abord, le détail au toucher (*divulgation progressive*).
2. **Une seule place par chose** — chaque fonction vit dans une rubrique, une seule.
3. **Cohérence** — mêmes composants, mêmes tailles, mêmes gestes partout.
4. **Respect de la vie privée** — tout reste sur l'iPhone ; ce qui sort est dit clairement.
5. **Accessibilité** — zones tactiles ≥ 44 pt, contrastes AA, libellés VoiceOver, mouvement réduit respecté.

## 2. Architecture de l'information (5 onglets max)
| Onglet | Rôle | Contenu |
|---|---|---|
| **Agenda** (rouge) | *Le temps* | Mois / Semaine / Jour · bouton **Listes** : tâches, routine, courses, comptes à rebours |
| **Aperçu** (indigo) | *Le résumé* | Une alerte · actions rapides · aujourd'hui · tuiles (touche = détail) |
| **Finances** (vert) | *L'argent* | Budget (mois type → mois réel) · Ce mois · Bilan · Outils |
| **Sport** (orange) | *Le corps* | Semaine · programmes · outils (records, corps, objectifs) · séances |
| **Réglages** | *Les réglages uniquement* | Profil · Général · Sécurité · Finances · Données |

Règles de navigation : barre d'onglets pour les rubriques ; **pile** (glisser depuis le bord pour revenir) pour le détail ;
**feuille** (fenêtre du bas) pour créer/modifier ; toucher l'onglet actif = retour en haut.

## 3. Jetons (tokens)
- **Espacements** (grille 4 pt) : 4 · 8 · 12 · 16 · 20 · 24 · 32 · 40 (`--s1` … `--s10`)
- **Arrondis** : 10 · 14 · 18 · 24 (`--r-sm` … `--r-xl`)
- **Texte** (styles iOS) : Large 34 · Title1 28 · Title2 22 · Title3 20 · Headline 17 semibold · Body 17 · Subhead 15 · Footnote 13 · Caption 12
- **Couleurs** : rôles sémantiques (`--label`, `--label2`, `--card`, `--fill`, `--sep`), une couleur d'action (`--accent`, bleu),
  une couleur **de repère** par rubrique (`--c-agenda`, `--c-home`, `--c-money`, `--c-sport`) — jamais utilisée pour un bouton.
- **Mouvement** : `--ease` (courbe iOS), 180 / 280 / 420 ms. Tout est désactivé si « Réduire les animations » est activé.

## 4. Composants
| Composant | Usage |
|---|---|
| `Title` | Grand titre de page (+ actions à droite, 44 pt) |
| `hero` | Le chiffre clé de la page (une seule par page) |
| `Tile` | Résumé compact cliquable (Aperçu, Sport) |
| `list` / `Row` | Listes groupées façon Réglages iOS |
| `Segmented` | Changer de vue dans une même page (2–3 choix) |
| `Sheet` | Créer / modifier (titre fixe, Annuler / OK en haut) |
| `alert-pill` | **Une** alerte à la fois, la plus importante |
| `disclosure` | « Plus d'options » : les réglages avancés sont cachés par défaut |
| `Stepper` | Petites valeurs numériques (jours, mois, personnes) |

## 5. Écriture
Tutoiement, phrases courtes, verbes d'action sur les boutons (« Importer », « Ajouter »), pas de jargon bancaire.
Les nombres : `1 234,56 €`, dates `2 déc.`.
