Timehub is built using [Dart](https://dart.dev) and the [Flutter](https://flutter.dev) framework. The repository contains a lot of CMake and C++ since timehub is currently developed in a Linux environment. Timehub is built using Flutter because of its ability to be deployed *(almost)* everywhere. It can be deployed on an old iPad, a crappy Android Tablet, or even a self-built smart display. 
### Weather
The weather and forecast are both provided by [OpenWeatherMap](https://openweathermap.org) and their API. Users must provide their own API-Key.
### To-do list
The to-do list's backend/database is a [PostgreSQL](https://www.postgresql.org/) hosted in the serverless [supabase.io](https://supabase.io) backend service.