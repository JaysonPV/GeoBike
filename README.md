# GeoBike

Application iPhone pour trouver un vélo en libre-service : les stations des réseaux JCDecaux en France (Amiens, Lyon, Toulouse, Nantes, Marseille…), leur disponibilité en temps réel, sur une carte ou triées par distance.

Projet de Master 2 Cloud Computing & Mobility (INSSET), réalisé seul.

![Carte d’Amiens, stations à proximité et fiche d’une station](docs/apercu.jpg)

## Fonctionnalités

- **Carte** des stations, avec une pastille colorée selon la disponibilité, et une fiche rapide au toucher.
- **À proximité** : les stations les plus proches, triées par distance depuis la position GPS.
- **Liste** des stations de la ville, avec recherche et filtres (disponibles, électriques, places libres).
- **Fiche station** : vélos mécaniques et électriques, places libres, taux de remplissage, itinéraire vers Plans.
- **Favoris** et **alertes de disponibilité** par notification locale.
- **Choix de la ville** parmi les réseaux JCDecaux actifs, avec détection automatique de la plus proche ; les villes sans station sont masquées.
- **Bilan carbone** : chaque trajet enregistré ajoute la distance parcourue et le CO₂ économisé par rapport à la voiture (115 g/km, ADEME).
- **Widget** d'écran d'accueil (petit et moyen) avec les stations proches.
- **Live Activity** et **Dynamic Island** pour suivre une station en temps réel.
- **Profil** : avatar personnalisable, ville, alertes ; synchronisé dans Firestore.
- **Premier lancement** : écrans d'accueil, puis un tutoriel interactif qui parcourt les onglets.

## Technologies

- Swift, SwiftUI, architecture MVVM
- MapKit, Core Location, UserNotifications
- WidgetKit et ActivityKit (cible `GeoBikeWidget`)
- Firebase (Auth anonyme, Firestore, Analytics), ajouté avec Swift Package Manager
- [API open data JCDecaux](https://developer.jcdecaux.com) (v3)

## Organisation du code

```
GeoBike/
├── Model/        Station, Contract (ville), AppUser
├── ViewModel/    StationViewModel : chargement, filtres, favoris, alertes, Live Activity
├── View/         un fichier par écran, et Components/ pour les cartes réutilisables
└── Services/     JCDecauxAPI, FirebaseService, LocationService, NotificationService, WidgetDataManager
GeoBikeWidget/    widget d'écran d'accueil et Live Activity
```

## Lancer le projet

Prérequis : un Mac avec Xcode 26.6 ou plus récent (cible iOS 26.5).

1. Ouvrir `GeoBike.xcodeproj` : Xcode récupère le SDK Firebase.
2. Le projet attend un `GoogleService-Info.plist` dans `GeoBike/` (projet Firebase avec l'authentification anonyme et Firestore activés).
3. La clé de l'API JCDecaux se trouve dans `GeoBike/Services/JCDecauxAPI.swift` ; une clé gratuite s'obtient sur [developer.jcdecaux.com](https://developer.jcdecaux.com).
4. Choisir un simulateur iPhone et lancer (⌘R). Pour tester la localisation : *Features › Location › Custom Location* dans le simulateur.
