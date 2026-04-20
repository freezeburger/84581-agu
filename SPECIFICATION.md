


# Project Specification

> Le terme "front" désigne le code `./apps/front-app`
> Le terme "server" désigne le code `./apps/server-app`
> Le terme "shared" ou "library" désigne le code `./apps/shared-lib`


---

## Utilisation de la SPEC (Current File) par un worker NHI

Le fichier de spécification devra être réanalyser avant toute action.

---

## Architecture Decision Records (ADR)

Le worker NHI **doit produire et maintenir des Architecture Decision Records (ADR)** pour les décisions structurantes prises dans le cadre de cette mission.

### Objectifs des ADR
- Rendre explicites les décisions d’architecture
- Documenter les alternatives envisagées
- Justifier les choix retenus au regard des contraintes pédagogiques et techniques
- Faciliter la relecture humaine et la reproductibilité

### Décisions devant faire l’objet d’un ADR (liste minimale)
Le worker doit au minimum produire un ADR pour les décisions suivantes :
- Réprésenter une décision exitante non documentée.
- Réprésenter une décision nouvelle non documentée.
- Toute ADR contredisant une précedente devra y faire référence.

### Format et emplacement
- Les ADR doivent être stockés dans le répertoire : `.adr`
- Nom de fichier recommandé : `ADR-XXXX-titre-court.md`

- Chaque ADR doit suivre une structure simple et homogène :
- Contexte
- Décision
- Alternatives considérées
- Conséquences (positives et négatives)

### Contraintes
- Les ADR doivent être rédigés **au moment de la prise de décision**, pas a posteriori
- Toute décision non couverte par un ADR doit être considérée comme **implicite** et donc à éviter
- Les ADR ne doivent pas justifier des choix hors du périmètre de la spécification

### Principe méthodologique
> À chaque décision structurante correspond un ADR.  
> À chaque ADR correspond un impact observable dans le code ou l’infrastructure.

