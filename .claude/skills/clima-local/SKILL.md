---
name: clima-local
description: Obtiene el clima actual y el pronóstico de los próximos días para Valdivia, Chile por defecto (o otra ciudad si el usuario la indica). Úsala cuando pregunte por el clima, la temperatura, si va a llover, el pronóstico o "qué tiempo hace".
---

# Clima local

Obtiene el clima con la API gratuita y sin clave **Open-Meteo**. La ubicación por defecto es **Valdivia, Chile**. Responde siempre en español.

## Pasos

### 1. Determinar la ubicación

- Si el usuario nombró una ciudad, geocodifícala:
  ```bash
  curl -s "https://geocoding-api.open-meteo.com/v1/search?name=CIUDAD&count=1&language=es"
  ```
  Toma `results[0].latitude`, `longitude`, `name`, `country`.
- Si no indicó ninguna ciudad, **usa siempre Valdivia, Chile** (no consultes la ubicación por IP):
  - `LAT` = `-39.8142`
  - `LON` = `-73.2459`
  - Zona horaria: `America/Santiago` (con `timezone=auto` se resuelve sola).
- Si la consulta falla (sin red, límite de uso), díselo al usuario en lugar de inventar datos.

### 2. Consultar el clima

Sustituye `LAT` y `LON`:

```bash
curl -s "https://api.open-meteo.com/v1/forecast?latitude=LAT&longitude=LON&current=temperature_2m,apparent_temperature,relative_humidity_2m,precipitation,weather_code,wind_speed_10m&daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max&timezone=auto&forecast_days=3"
```

En PowerShell, si `curl` da problemas, usa `Invoke-RestMethod "<url>"`.

### 3. Interpretar `weather_code` (WMO)

| Código | Significado |
|---|---|
| 0 | Despejado |
| 1–3 | Mayormente despejado / parcialmente nublado / nublado |
| 45, 48 | Niebla |
| 51–57 | Llovizna |
| 61–67 | Lluvia |
| 71–77 | Nieve |
| 80–82 | Chubascos |
| 85–86 | Chubascos de nieve |
| 95–99 | Tormenta eléctrica |

### 4. Responder

Formato breve:

- **Ubicación**: ciudad, país (por defecto Valdivia, Chile)
- **Ahora**: temperatura (sensación térmica), condición, humedad, viento, precipitación
- **Próximos 3 días**: mín/máx y probabilidad de lluvia por día
- Una recomendación corta si aplica (paraguas, abrigo, etc.)

Usa las unidades que devuelve la API (°C, km/h, mm) y no inventes valores que no estén en la respuesta.

## Privacidad

Como la ubicación por defecto es fija, no se envía la IP del usuario a ningún servicio de geolocalización.
