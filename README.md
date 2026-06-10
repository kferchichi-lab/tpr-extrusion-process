# 🏭 Ligne d'Extrusion d'Aluminium - TPR

Ce dépôt contient la cartographie complète de la chaîne de processus d'extrusion ainsi que l'analyse fonctionnelle des équipements de la ligne de presse au sein de **TPR (Tunisie Profilés Aluminium)**.

## 📊 Graphe de la Chaîne du Processus

```mermaid
graph TD
    %% Configuration des styles
    classDef amont fill:#e1f5fe,stroke:#03a9f4,stroke-width:2px,color:#000;
    classDef thermique fill:#fff3e0,stroke:#ff9800,stroke-width:2px,color:#000;
    classDef presse fill:#ffebee,stroke:#f44336,stroke-width:2px,color:#000;
    classDef tirage fill:#e8f5e9,stroke:#4caf50,stroke-width:2px,color:#000;
    classDef finition fill:#f3e5f5,stroke:#9c27b0,stroke-width:2px,color:#000;

    %% Les Étapes du Processus
    subgraph Step1 [1. Alimentation & Préparation]
        A[Table de Chargement<br/><i>Brossage & Mesure</i>]:::amont
    end

    subgraph Step2 [2. Chauffage & Coupe]
        B[Four à Billettes<br/><i>6 zones - 480°C</i>]:::thermique --> C[Cisaille à Chaud<br/><i>Découpe du Lopin</i>]:::thermique
        C --> D[Chargeur & Lubrificateur<br/><i>Produit STAG11</i>]:::thermique
    end

    subgraph Step3 [3. Extrusion Haute Pression]
        E[Presse d'Extrusion<br/><i>Conteneur 420°C & Piston</i>]:::presse --> F[Coulisseau<br/><i>Verrouillage Filière</i>]:::presse
        F --> G[Table de Sortie Presse<br/><i>Refroidissement Air/Eau</i>]:::presse
    end

    subgraph Step4 [4. Tirage & Alignement]
        G --> H[Pullers Droit/Gauche<br/><i>Asservissement vitesse</i>]:::tirage
        H --> I[Scie Suiveuse<br/><i>Coupe à la volée</i>]:::tirage
        I --> J[Banc de Traction<br/><i>Étirage & Redressage</i>]:::tirage
    end

    subgraph Step5 [5. Finition & Traitement Thermique]
        J --> K[Table de Transfert<br/><i>5 tapis & Ventilateurs</i>]:::finition
        K --> L[Scie de Débitage<br/><i>Coupe commerciale</i>]:::finition
        L --> M[Stacker / Empileur<br/><i>Mise en paniers</i>]:::finition
        M --> N[Robot de Manutention<br/><i>6 convoyeurs</i>]:::finition
        N --> O[Fours de Revenu<br/><i>Cuisson structural 185°C</i>]:::finition
    end

    %% Liens inter-subgraphs
    A --> B
    D --> E
