# 🕷️ ScrapeAPI — Convierte cualquier web en una API REST

Plataforma para scrapear cualquier sitio web (incluyendo los protegidos con Cloudflare) y exponerlo como una API REST consumible en tiempo real.

---

## 🚀 Quick Start

### Opción 1: Docker (recomendado)
```bash
git clone https://github.com/tu-usuario/scrapeapi
cd scrapeapi

cp .env.example .env
# Edita .env con tus configuraciones

docker-compose up -d
```

### Opción 2: Local
```bash
# 1. Crear entorno virtual
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 2. Instalar dependencias
pip install -r requirements.txt

# 3. Instalar Playwright (browser)
playwright install chromium

# 4. Configurar variables de entorno
cp .env.example .env

# 5. Levantar Redis (necesitas Docker o Redis local)
docker run -d -p 6379:6379 redis:7-alpine

# 6. Iniciar servidor
uvicorn app.main:app --reload --port 8000
```

Abre → http://localhost:8000/docs

---

## 📡 Endpoints

### Scrapear una URL
```bash
POST /api/v1/scrape
Content-Type: application/json

{
  "url": "https://books.toscrape.com",
  "strategy": "auto",
  "extract": ["lists", "tables", "prices", "ratings"],
  "use_cache": true
}
```

**Respuesta:**
```json
{
  "api_id": "api_abc123xyz",
  "url": "https://books.toscrape.com",
  "title": "Books to Scrape",
  "schema_fields": [
    {"name": "title", "type": "string", "sample": "A Light in the Attic"},
    {"name": "price", "type": "price",  "sample": "£51.77"},
    {"name": "rating","type": "string", "sample": "Three"}
  ],
  "stats": {
    "total_items": 20,
    "fields_detected": 4,
    "load_time_ms": 1240,
    "bypass_used": false,
    "strategy_used": "http",
    "cached": false
  },
  "endpoints": [
    {"method": "GET", "path": "/api/v1/apis/api_abc123xyz/data"},
    {"method": "GET", "path": "/api/v1/apis/api_abc123xyz/schema"},
    {"method": "POST","path": "/api/v1/apis/api_abc123xyz/refresh"}
  ]
}
```

### Consumir datos (tu nueva API)
```bash
# Todos los datos
GET /api/v1/apis/{api_id}/data

# Con paginación
GET /api/v1/apis/{api_id}/data?page=2&limit=10

# Filtrar
GET /api/v1/apis/{api_id}/data?filter=price&q=20

# Ordenar
GET /api/v1/apis/{api_id}/data?sort_by=price&sort_order=asc

# Descargar CSV
GET /api/v1/apis/{api_id}/data?format=csv

# Schema
GET /api/v1/apis/{api_id}/schema

# Estado
GET /api/v1/apis/{api_id}/status

# Re-scrapear
POST /api/v1/apis/{api_id}/refresh
```

### Scheduler automático
```bash
# Activar re-scrape cada hora
POST /api/v1/schedules
{
  "api_id": "api_abc123xyz",
  "interval_minutes": 60,
  "enabled": true
}

# Listar schedules
GET /api/v1/schedules

# Cancelar
DELETE /api/v1/schedules/{api_id}
```

### Health check
```bash
GET /api/v1/health
```

---

## 🛡️ Estrategias de Bypass

| Estrategia | Cuándo usar | Velocidad |
|---|---|---|
| `http` | Sin protección | ⚡⚡⚡ Muy rápido |
| `stealth` | Cloudflare básico | ⚡⚡ Rápido |
| `bypass` | Bot Fight Mode | ⚡ Medio |
| `zenrows` | Turnstile/hCaptcha | ⚡ Medio (requiere API key) |
| `auto` | Siempre (recomendado) | Auto |

### Configurar Zenrows (para máxima protección)
```bash
# En .env
ZENROWS_API_KEY=zr_xxxxxxxxxxxxxxxxxxxxxx
```

Obtén tu key en → https://www.zenrows.com (tiene free tier)

---

## 💡 Ejemplos de uso

### JavaScript / Node.js
```javascript
// Scrapear
const scrape = await fetch('http://localhost:8000/api/v1/scrape', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    url: 'https://quotes.toscrape.com',
    strategy: 'auto',
    extract: ['lists']
  })
});
const { api_id } = await scrape.json();

// Consumir
const res = await fetch(`http://localhost:8000/api/v1/apis/${api_id}/data`);
const { data, total } = await res.json();
console.log(data);
```

### Python
```python
import requests

# Scrapear
r = requests.post('http://localhost:8000/api/v1/scrape', json={
    'url': 'https://books.toscrape.com',
    'strategy': 'auto',
    'extract': ['lists', 'prices', 'ratings']
})
api_id = r.json()['api_id']

# Consumir
data = requests.get(f'http://localhost:8000/api/v1/apis/{api_id}/data').json()
print(data['data'])

# Descargar CSV
csv_data = requests.get(f'http://localhost:8000/api/v1/apis/{api_id}/data?format=csv')
with open('datos.csv', 'wb') as f:
    f.write(csv_data.content)
```

### curl
```bash
# Scrapear
curl -X POST http://localhost:8000/api/v1/scrape \
  -H "Content-Type: application/json" \
  -d '{"url":"https://books.toscrape.com","strategy":"auto"}'

# Obtener datos
curl http://localhost:8000/api/v1/apis/api_abc123xyz/data
```

---

## 🚢 Deploy en Railway

```bash
# 1. Instala Railway CLI
npm install -g @railway/cli

# 2. Login y deploy
railway login
railway init
railway up

# 3. Agrega Redis
railway add redis

# 4. Configura variables de entorno en Railway Dashboard
REDIS_URL=<Railway te da esto automáticamente>
PLAYWRIGHT_HEADLESS=true
```

## 🚢 Deploy en Render

1. Conecta tu repo en https://render.com
2. Selecciona **Web Service** con Docker
3. Agrega un **Redis** service
4. Configura env vars desde `.env.example`

---

## 📁 Estructura del proyecto

```
scrapeapi/
├── app/
│   ├── main.py              # FastAPI app
│   ├── core/
│   │   ├── config.py        # Settings / env vars
│   │   └── redis_client.py  # Cache Redis
│   ├── models/
│   │   └── schemas.py       # Pydantic models
│   ├── routers/
│   │   ├── scrape.py        # POST /scrape
│   │   ├── apis.py          # CRUD APIs generadas
│   │   ├── scheduler.py     # Auto re-scrape
│   │   └── status.py        # Health check
│   └── services/
│       ├── scraper.py       # Motor multi-estrategia
│       └── api_store.py     # Storage de APIs
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── .env.example
```
## Configuración Windows:
# 1. Descomprime el ZIP
cd scrapeapi

# 2. Crear entorno virtual
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Mac/Linux

# 3. Instalar dependencias
pip install fastapi uvicorn httpx beautifulsoup4 lxml pydantic-settings redis

# 4. Configurar
cp .env.example .env

# 5. Arrancar
uvicorn app.main:app --port 8000
---

## 🔗 Sitios de prueba

Estos sitios son seguros para testear:

| URL | Tipo | Protección |
|---|---|---|
| https://books.toscrape.com | E-commerce | ❌ Ninguna |
| https://quotes.toscrape.com | Listados | ❌ Ninguna |
| https://toscrape.com | Portal | ❌ Ninguna |
| https://httpbin.org/html | Debug HTML | ❌ Ninguna |

Realizado: Jose López Reinoso
email: lopezq2001@yahoo.com
