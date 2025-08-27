# 📚 Mini-bibliothèque — Guide + Code (Markdown)

## 🧩 Structure des fichiers

```
/MiniBibliothèque
├── index.html
├── styles.css
└── script.js   ← le fichier ci-dessous
```

**IDs requis dans `index.html`** 

* `#liste`, `#recherche`, `#filtre-genre`, `#tri`, `#reset`, `#form-ajout`
* `#stat-total`, `#stat-pages`, `#stat-notes` (les 3 spans pour les stats)
* Dans le formulaire d’ajout : `name="titre" | "auteur" | "genre" | "pages" | "annee" | "note"`

---

## 🧠 Principe général

1. Attendre que le **DOM soit prêt**.
2. Travailler sur un **tableau d’objets** `livres`.
3. **Lire** les filtres sélectionnés, **filtrer** puis **trier** la liste.
4. **Afficher** les cartes de livres + **mettre à jour** les **stats** (sur la liste affichée).
5. Gérer les **événements** (recherche, genre, tri, reset, ajout d’un livre).

---

## 🧪 Comportement détaillé

### État

* `recherche` : texte dans l’input (titre OU auteur).
* `genre` : valeur sélectionnée dans le `<select>`.
* `tri` : valeur du `<select id="tri">` (ex. `titre-az`, `annee-desc`, etc.).

### Mapping des valeurs de tri

L'HTML renvoie des valeurs "humaines" (ex. `titre-az`). 
On les **mappe** à des clés internes simples : `titre`, `auteur`, `annee`, `pages`, `note`.

### Pipeline `majUI()`

1. Copie du tableau (pour ne pas muter l’original).
2. `filter` par recherche + genre.
3. `sort` selon le tri demandé (ordre FR pour les textes).
4. Appel d’`afficherLivres(data)` → injecte le HTML + calcule les stats.

### Stats

* **Total** = `data.length`
* **Moy. pages** = somme des pages / total (arrondi entier)
* **Moy. notes** = somme des notes / total (arrondi au dixième)

### Ajout d’un livre

* Récupère les champs avec `FormData`.
* Convertit `pages`, `annee`, `note` en **Number**.
* Valide les bornes (pages ≥ 1, année ≥ 0 ≤ 2025 , note entre 1 et 5).
* Ajoute au tableau, **reset** le formulaire, **ré-initialise** les genres, **rafraîchit** l’UI.

---

## 🚑 Débug rapide

* **Rien ne s’affiche** → vérifie que `script.js` est bien chargé (chemin/nom) et que tous les **IDs** existent.
* **Erreur `Cannot set properties of null`** → un ID manque dans l’HTML (typo) ou le script s’exécute trop tôt (garde `defer`).


---

## ✅ Code complet — `script.js`

```javascript
// Tout démarre après que le DOM soit prêt
document.addEventListener('DOMContentLoaded', () => {
  // Donné dans l'exercice
  const livres = [
    { id: 1,  titre: "Dune", auteur: "Frank Herbert", genre: "SF", pages: 600, annee: 1965, note: 5 },
    { id: 2,  titre: "1984", auteur: "George Orwell", genre: "Fiction", pages: 328, annee: 1949, note: 4 },
    { id: 3,  titre: "Le Seigneur des Anneaux", auteur: "J.R.R. Tolkien", genre: "Fantasy", pages: 1000, annee: 1954, note: 5 },
    { id: 4,  titre: "Foundation", auteur: "Isaac Asimov", genre: "SF", pages: 255, annee: 1951, note: 4 },
    { id: 5,  titre: "Sapiens", auteur: "Yuval Noah Harari", genre: "Essai", pages: 464, annee: 2011, note: 5 },
    { id: 6,  titre: "Harry Potter à l'école des sorciers", auteur: "J.K. Rowling", genre: "Jeunesse", pages: 320, annee: 1997, note: 4 },
    { id: 7,  titre: "Les Misérables", auteur: "Victor Hugo", genre: "Fiction", pages: 1232, annee: 1862, note: 5 },
    { id: 8,  titre: "Le Petit Prince", auteur: "Antoine de Saint-Exupéry", genre: "Jeunesse", pages: 96, annee: 1943, note: 5 },
    { id: 9,  titre: "Neuromancien", auteur: "William Gibson", genre: "SF", pages: 271, annee: 1984, note: 4 },
    { id: 10, titre: "La Peste", auteur: "Albert Camus", genre: "Fiction", pages: 320, annee: 1947, note: 4 },
    { id: 11, titre: "L'Étranger", auteur: "Albert Camus", genre: "Fiction", pages: 184, annee: 1942, note: 5 },
    { id: 12, titre: "Les Fleurs du Mal", auteur: "Charles Baudelaire", genre: "Poésie", pages: 382, annee: 1857, note: 4 },
    { id: 13, titre: "Hyperion", auteur: "Dan Simmons", genre: "SF", pages: 482, annee: 1989, note: 5 },
    { id: 14, titre: "American Gods", auteur: "Neil Gaiman", genre: "Fantasy", pages: 635, annee: 2001, note: 4 },
    { id: 15, titre: "La Horde du Contrevent", auteur: "Alain Damasio", genre: "Fantasy", pages: 724, annee: 2004, note: 5 },
    { id: 16, titre: "L'Alchimiste", auteur: "Paulo Coelho", genre: "Fiction", pages: 208, annee: 1988, note: 4 },
    { id: 17, titre: "Les Trois Mousquetaires", auteur: "Alexandre Dumas", genre: "Aventure", pages: 832, annee: 1844, note: 5 },
    { id: 18, titre: "Voyage au centre de la Terre", auteur: "Jules Verne", genre: "Aventure", pages: 320, annee: 1864, note: 4 },
    { id: 19, titre: "Vingt Mille Lieues sous les mers", auteur: "Jules Verne", genre: "Aventure", pages: 512, annee: 1870, note: 5 },
    { id: 20, titre: "Le Nom de la rose", auteur: "Umberto Eco", genre: "Polar", pages: 552, annee: 1980, note: 5 }
  ];

  // Appel au DOM
  const liste        = document.getElementById("liste");
  const rechercheInp = document.getElementById("recherche");
  const filtreGenre  = document.getElementById("filtre-genre");
  const triSelect    = document.getElementById("tri");
  const statTotalEl  = document.getElementById("stat-total");   // tes 3 éléments de stats
  const statPagesEl  = document.getElementById("stat-pages");
  const statNotesEl  = document.getElementById("stat-notes");
  const resetBtn     = document.getElementById("reset");
  const form         = document.getElementById("form-ajout");

  // Petit test si manque quelque chose (trouvé avec Chat GPT)
  if (!liste || !rechercheInp || !filtreGenre || !triSelect || !resetBtn || !form) {
    console.error("Un élément obligatoire manque :", { liste, rechercheInp, filtreGenre, triSelect, resetBtn, form });
    return;
  }

  // Initiallisation de l'état
  let recherche = "";
  let genre = "";
  let tri = triSelect.value || "titre-az"; // on colle à tes valeurs HTML

  // Conversion select => valeurs simples
  const mapTri = (v) => {
    switch (v) {
      case "auteur-az":  return "auteur";
      case "annee-desc": return "annee";
      case "pages-asc": return "pages"; 
      case "note-desc":  return "note";
      case "titre-az":
      default:           return "titre";
    }
  };

  //* STATS (utilise les spans s'ils sont présents)
  function majStats(data) {
    const total = data.length;
    const moyP  = total ? Math.round(data.reduce((s, l) => s + l.pages, 0) / total) : 0;
    const moyN  = total ? (data.reduce((s, l) => s + l.note, 0) / total).toFixed(1) : 0;

    if (statTotalEl) statTotalEl.textContent = String(total);
    if (statPagesEl) statPagesEl.textContent = String(moyP);
    if (statNotesEl) statNotesEl.textContent = String(moyN);
  }

  //* AFFICHAGE
  function afficherLivres(data) {
    if (!data.length) {
      liste.innerHTML = "<p>Aucun résultat</p>";
      majStats([]);
      return;
    }

    liste.innerHTML = data.map(l => `
      <div class="livre">
        <h3>${l.titre}</h3>
        <p>Auteur : ${l.auteur}</p>
        <p>Genre  : ${l.genre}</p>
        <p>Année  : ${l.annee ?? ""}</p>
        <p>Pages  : ${l.pages}</p>
        <p>Note   : ${"★".repeat(l.note)}${"☆".repeat(5 - l.note)}</p>
      </div>
    `).join("");

    majStats(data);
  }

  //* FILTRER / TRIER / METTRE A JOUR
  function majUI() {
    let data = [...livres];

    if (recherche) {
      const q = recherche.toLowerCase().trim();
      data = data.filter(l =>
        l.titre.toLowerCase().includes(q) || l.auteur.toLowerCase().includes(q)
      );
    }

    if (genre) data = data.filter(l => l.genre === genre);

    // tri via mapping
    switch (mapTri(tri)) {
      case "auteur": data.sort((a, b) => a.auteur.localeCompare(b.auteur, "fr")); break;
      case "annee":  data.sort((a, b) => b.annee - a.annee); break;
      case "pages":  data.sort((a, b) => a.pages - b.pages); break;
      case "note":   data.sort((a, b) => b.note - a.note); break;
      default:       data.sort((a, b) => a.titre.localeCompare(b.titre, "fr"));
    }

    afficherLivres(data);
  }

  function initGenres() {
    const genres = Array.from(new Set(livres.map(l => l.genre))).sort((a, b) => a.localeCompare(b, "fr"));
    filtreGenre.innerHTML = '<option value="">Tous genres</option>' +
      genres.map(g => `<option value="${g}">${g}</option>`).join("");
  }

  //* EVENTS
  rechercheInp.addEventListener("input", (e) => { recherche = e.target.value; majUI(); });
  filtreGenre.addEventListener("change", (e) => { genre = e.target.value; majUI(); });
  triSelect.addEventListener("change", (e) => { tri = e.target.value; majUI(); });

  resetBtn.addEventListener("click", () => {
    recherche = ""; genre = ""; tri = "titre-az";
    rechercheInp.value = ""; filtreGenre.value = ""; triSelect.value = "titre-az";
    majUI();
  });

  form.addEventListener("submit", (e) => {
    e.preventDefault();
    const data = new FormData(form);

    const nouveau = {
      id: Date.now(),
      titre:  (data.get("titre")  || "").trim(),
      auteur: (data.get("auteur") || "").trim(),
      genre:  (data.get("genre")  || "").trim(),
      pages:  Number(data.get("pages")),
      annee:  Number(data.get("annee")), 
      note:   Number(data.get("note"))
    };

    // Simple valid.
    const okTitre  = !!nouveau.titre;
    const okAuteur = !!nouveau.auteur;
    const okGenre  = !!nouveau.genre;
    const okPages  = Number.isFinite(nouveau.pages) && nouveau.pages >= 1;
    const okAnnee  = Number.isFinite(nouveau.annee) && nouveau.annee >= 0;
    const okNote   = Number.isFinite(nouveau.note)  && nouveau.note >= 1 && nouveau.note <= 5;

    if (!okTitre || !okAuteur || !okGenre || !okPages || !okAnnee || !okNote) {
      alert("Remplis correctement les champs (pages ≥ 1, année ≥ 0 ≤ 2025, note entre 1 et 5).");
      return;
    }

    livres.push(nouveau);
    form.reset();
    initGenres(); // si nouveau genre
    majUI();
  });

  //! ON DEMARRE
  initGenres();
  majUI();
});

```

---


