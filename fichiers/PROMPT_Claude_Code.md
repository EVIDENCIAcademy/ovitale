# Prompt à coller dans Claude Code (atelier 2.2)

**Rôle** : tu es contrôleur de gestion et développeur de tableaux de bord pour une usine d'eau de source et de sodas.

**Contexte** : lis CLAUDE.md. Le dossier `livrables_apprenants/` contient les livrables de 11 managers (objectifs SMART, classement BSC, plan d'action). Le dossier `donnees/` contient les données mensuelles 2026.

**Tâche** :
1. Écris un script Python qui lit tous les fichiers de `livrables_apprenants/` et le fichier de données.
2. Consolide les objectifs par axe de la Balanced Scorecard (Finances, Clients, Processus internes, Apprentissage) et repère les doublons entre services.
3. Pour 8 à 10 KPI présents dans les données, calcule la moyenne 2026, compare à la cible 2027 et attribue un feu (vert, orange, rouge).
4. Génère `tableau_de_bord_BSC_Ovitale.html` : en-tête avec logo et trait rouge, les 3 écarts prioritaires, les tuiles KPI avec mini-courbe sur 12 mois et ligne de cible, la BSC par axe, le plan d'action 30-60-90 jours, le contrôle qualité des livrables.
5. Ouvre le fichier et vérifie qu'il s'affiche correctement, puis résume en 5 lignes ce que montre le tableau de bord.

# Relances utiles
- « L'axe Processus internes contient trop d'objectifs : propose de regrouper les doublons en 4 objectifs maximum. »
- « Ajoute un filtre par service. »
- « Explique-moi les 3 écarts rouges et propose une cause probable pour chacun, à partir des données. »
- « Exporte la BSC consolidée en Excel au format du gabarit L4. »
