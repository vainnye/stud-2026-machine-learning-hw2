# TP2 ML (8IAR403)

**auteur: Vianney Jacquemot**  

> **/!\ Tout le devoir est réalisé dans un seul notebook : `src/hw2.ipynb`**

> 8IAR403 : Apprentissage automatique pour la science des données  
> Devoir #2  
> Entraînement et métriques de performance de l’apprentissage  
> Travail individuel  
> Date de remise : le lundi 16 mars 2026  
<<<<<<< HEAD

=======
>>>>>>> 6d80112eac489c5df0ee8fd498599aab13a9b3ee

## Développement

> personellement j'ai utilisé `uv` plutôt que directement `pip` pour gérer l'environement virtuel et les dépendances.

installer les dépendances:

```bash
uv sync
```

ou

```bash
python -m venv .venv

# /!\ ACTIVER l'environement avec le bon script dans .venv/

pip install -r requirements.txt
```

## Mémos

### export requirements.txt

```bash
uv lock
uv export --format requirements-txt --no-hashes -o requirements.txt
```

### Lancer Jupyter lab

```bash
python -m jupyterlab
```
