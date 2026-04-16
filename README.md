
# 🍕 PizzaApp - TP Android


https://github.com/user-attachments/assets/a208fb48-d765-4478-8a0c-0688a9a26501

## 📱 Fonctionnalités

- Splash screen animé
- Liste des pizzas avec `ListView` et adapter personnalisé
- Affichage des détails (ingrédients, description, etc.) dans une seconde activité
- Passage de données entre activités (`Serializable`)
- Architecture modulaire (models, dao, service, adapter, ui)

## 🗂️ Structure du projet

```
com.example.pizzaapp/
├── models/Pizza.java
├── dao/PizzaDao.java & PizzaDaoImpl.java
├── service/PizzaService.java
├── adapter/PizzaAdapter.java
└── ui/
    ├── SplashActivity.java
    ├── MainActivity.java
    └── DetailActivity.java
res/
├── layout/ (activity_splash, activity_main, activity_detail, list_item_pizza)
├── drawable/ (images des pizzas et logo)
├── values/ (strings, colors, styles)
└── anim/ (splash_animation.xml)
```
