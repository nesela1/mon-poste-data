# Mon poste de Data Analyst

Dépôt de validation de mon environnement de travail, réalisé par **Nesrine ELAGRARI**.

## Outils installés

| Outil | Version | Statut |
|---|---|---|
| Git / Git Bash | 2.56.1.windows.2 | OK |
| VS Code | 1.149.0 fd90a6deb021003d28f232fd2199a70348aa3d28x64| OK |
| Python | Python 3.14.10 | OK |
| pandas | ... | OK |
| Notebook (Jupyter VS Code ou Colab) | Jupyter VS Code | OK |
| MySQL Server | 8.4.x LTS | OK |
| MySQL Workbench | 8.0.25 | OK |
| Power BI Desktop | 2.160.1233.0 | OK |

## Structure du dépôt

- `donnees/` : fichier de ventes de Café Data (janvier 2026)
- `scripts/` : `hello.py` et `ventes.py`
- `notebooks/` : analyse exploratoire avec graphique
- `sql/` : requêtes MySQL
- `powerbi/` : rapport Power BI
- `captures/` : preuves de fonctionnement de chaque outil

## Lancer le projet

```bash
python -m venv .venv
source .venv/Scripts/activate
pip install -r requirements.txt
python scripts/ventes.py
```

## Résultat : chiffre d'affaires par produit

| Produit | CA (euros) |
|---|---|
| Latte | 280 |
| Cappuccino | 164 |
| Expresso | 140 |
| Cookie | 114 |
| Chocolat | 87 |
| Croissant | 64 |
| **Total** | **849** |

Le même résultat est obtenu en Python, dans le notebook, en SQL et dans Power BI.

## Captures

### Terminal CMD
![CMD](captures/01_cmd/2.png)

### Git Bash
![Git Bash](captures/02_gitbash/3.png)

### Dépôt GitHub
![GitHub](captures/03_github.png)

### Python : hello.py
![hello.py](captures/04_python_hello/1.png)

### Python : ventes.py
![ventes.py](captures/05_python_ventes.png)

### Notebook
![Notebook](captures/06_notebook.png)

### MySQL Workbench
![MySQL](captures/07_mysql.png)

### Power BI
![Power BI](captures/08_powerbi.png)

## Ce que j'ai appris / mes difficultés

- J'ai appris à utiliser le terminal, Git, Python, SQL et Power BI.
- Mes difficultés : confondre PowerShell et CMD, un espace caché qui bloquait la connexion MySQL, et quelques bugs. 
