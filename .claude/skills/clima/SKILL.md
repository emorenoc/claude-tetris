---
name: clima
description: Consulta el clima actual y el pronóstico de los próximos días en Mérida, Yucatán, México (o en otra ciudad si se indica). Úsalo cuando el usuario pregunte por el clima, la temperatura, si va a llover o escriba /clima.
argument-hint: "[ciudad]"
allowed-tools: Bash(curl *)
---

# Clima

Obtiene el clima desde wttr.in (sin API key) y lo resume en español.

## Pasos

1. Determina la ubicación:
   - Por defecto la ubicación es **Mérida, Yucatán, México**: usa `M%C3%A9rida,Yucatan,Mexico`.
   - Si el usuario pasó otra ciudad como argumento (`$ARGUMENTS`), úsala en su lugar. Reemplaza los espacios por `+` (ej. `Buenos+Aires`).

2. Consulta los datos en JSON, con `curl` y un timeout:

   ```bash
   curl -s --max-time 15 "https://wttr.in/<CIUDAD>?format=j1&lang=es"
   ```

   Ejemplo por defecto: `https://wttr.in/M%C3%A9rida,Yucatan,Mexico?format=j1&lang=es`.

3. Del JSON toma:
   - `nearest_area[0]`: ciudad y país, para confirmar el lugar.
   - `current_condition[0]`: `temp_C`, `FeelsLikeC`, `humidity`, `windspeedKmph`, `winddir16Point`, `lang_es[0].value` (o `weatherDesc[0].value`).
   - `weather[0..2]`: `date`, `mintempC`, `maxtempC` y la probabilidad de lluvia (`hourly[*].chanceofrain`, usa el máximo del día).

4. Responde en español, corto y con este formato:

   ```
   📍 <Ciudad, País>
   Ahora: <temp>°C (sensación <x>°C), <descripción>. Humedad <h>%, viento <v> km/h <dir>.
   Hoy: <min>–<max>°C, lluvia hasta <p>%.
   Mañana: ...
   Pasado mañana: ...
   ```

## Si falla

- Si `curl` da error, timeout o una respuesta que no es JSON, dilo tal cual. No inventes datos del clima.
- Si la ciudad no se reconoce, pide al usuario que la escriba de otra forma, por ejemplo con el país.
