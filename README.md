# Carte-bingo-generator
fonction générerNouvelleCarte() {
    const carte = document.getElementById('bingo-card');
    carte.innerHTML = ''; // En vidéo la carte actuelle

    // Plages de nombres pour les colonnes B, I, N, G, O
    plages const = [
        { min: 1, max: 15 }, // B
        { min: 16, max: 30 }, // I
        { min: 31, max: 45 }, // N
        { min: 46, max: 60 }, // G
        { min: 61, max: 75 } // O
    ];

    soit colonnes = [];

    // Générer 5 nombres uniques pour chaque colonne
    ranges.forEach(range => {
        soit nums = [];
        tant que (nums.length < 5) {
            soit n = Math.floor(Math.random() * (range.max - range.min + 1)) + range.min;
            if(!nums.includes(n)) nums.push(n);
        }
        // Trier les nombres pour un look "pro"
        colonnes.push(nums.sort((a, b) => a - b));
    });

    // Construire la grille ligne par ligne
    pour (soit i = 0 ; i < 5 ; i++) {
        pour (soit j = 0 ; j < 5 ; j++) {
            const cellule = document.createElement('div');
            cellule.classList.add('cellule');

            // Case du milieu (Espace Gratuit)
            si (i === 2 && j === 2) {
                cell.textContent = "GRATUIT";
                cellule.classList.add('free');
            } autre {
                cellule.textContent = colonnes[j][i];
                cellule.onclick = () => cellule.classList.toggle('marqué');
            }
            
            carte.appendChild(cellule);
        }
    }
}

// Générer une carte au chargement de la page
générerNouvelleCarte();
corps {
    famille de polices : 'Segoe UI', Tahoma, Genève, Verdana, sans-serif ;
    couleur de fond : #f4f4f9 ;
    affichage : flexible ;
    justifier-contenu : centre ;
    marge intérieure : 20px ;
}

.conteneur {
    text-align: centre;
    largeur maximale : 500 px ;
}

.bingo-grid {
    affichage : grille ;
    grid-template-columns: repeat(5, 1fr);
    écart : 10 px ;
    couleur de fond : #2c3e50 ;
    marge intérieure : 15 px ;
    bordure-radius: 10px;
    box-shadow: 0 10px 25px rgba(0,0,0,0.2);
}

.cellule {
    rapport d'aspect : 1/1 ;
    couleur de fond : blanc ;
    affichage : flexible ;
    aligner les éléments : centrer ;
    justifier-contenu : centre ;
    taille de police : 1,5 rem ;
    police-weight: gras;
    curseur : pointeur ;
    bordure-radius: 5px;
    transition : transformation 0,1 s, arrière-plan 0,3 s ;
}

.cell:hover {
    transformation : échelle(1,05);
}

.cell.marked {
    couleur de fond : #e74c3c ;
    couleur : blanc ;
    text-decoration: ligne barrée;
}

.cell.free {
    couleur de fond : #bdc3c7 ;
    taille de police : 0,8rem ;
}

@media print {
    .controls { display: none; }
}
