# Architecture Overview

![Architecture Diagram](https://github.com/gabrielbmoro/MovieDB-Android/assets/9204234/b7b3eb69-e53b-4255-8772-171e77125a2b)

## Data
This layer provides a concrete implementation of a repository, and includes different Data Sources.

### Mappers
They are used to convert the data objects to entity objects recognized by the domain layer.

### API
The APP fetches data from the [Movie DB API](https://www.themoviedb.org). There is a code infrastructure using *Retrofit* where it is possible to keep this communication between the app and the server.

### Local Database
The user can select their favorite movies and store them on a local database. There is a code layer using the *Room* library to keep easy the communication between the app and the database.

### Local Preferences
The user can also define which is the application theme. Currently, the app supports night mode, light mode, and automatic (defined by Android OS).

## Domain

### Use Cases
This layer is the entry point to access the business entities of the app.

## UI
Contains all UI elements.

### Screens
Each package inside of screens represents a screen.

A screen is defined by a `Composable` function, a `ViewModel` related, and a data holder object which represents the UI state for that screen.

### Common
`Composable` widgets, navigation graph definition, and others.

## Core
The core layer starts the Dependency injection engine, the network setup, and the database configuration.