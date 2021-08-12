# General Information
## About timehub
Timehub is made with the intention of providing an open-source alternative for the Google Nest Hub and similar products. It is **not** a drop-in replacement for the Google Nest Hub, but rather a different take on a similar product category.
## Privacy
The beautiful thing about open-source software is that it (mostly) doesn't contain spyware or tracking features. While timehub provides a similar feature set as the Google Nest Hub, it does so by running almost everything **on-device**. There is one exception: the to-do list. To be able to sync it to a smartphone or computer, the database lives in the cloud (in a supabase backend).
## Internet
Even though almost everything happens on-device, there is still the need for a  internet connection. The weather / forecast is built using OpenWeatherMap and needs to be connected to the OpenWeatherMap server. The to-do list stores the items in a supabase backend and needs the internet connection too.
## Services
To be able to use services like the weather / forecast, you have to provide your own OpenWeatherMap API-Key.