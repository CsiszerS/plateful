# Plateful

A calorie, macro and workout tracker that runs in the browser and installs to a phone's home screen.

- Log food by photo, barcode, nutrition label, description or search
- Goals, limits, daily score, workouts, weight and progress charts
- All data stays in the browser on the device

Photo and text estimates use [OpenRouter](https://openrouter.ai) with your own key, entered in Settings. Never put a key in this repository.

Product data comes from [Open Food Facts](https://world.openfoodfacts.org) (ODbL). Nutrition numbers are estimates, not medical advice.

There is no build step: serve the folder over HTTPS. When a file changes, bump `V` in `sw.js` so installed copies update.
