# price-watcher

Monitor **configurable** de precio y stock para páginas de producto públicas.
A partir de un archivo YAML (o JSON) revisa una lista de productos, guarda el
histórico, detecta cambios respecto a la corrida anterior y envía una alerta
(email por SMTP y/o webhook/ntfy) **solo cuando algo cambia**.

Pensado para correr una vez al día de forma programada (cron, systemd timer o
GitHub Actions) y avisarte al celular cuando baja un precio o vuelve el stock.

> Demo de portafolio. El ejemplo apunta a
> [books.toscrape.com](https://books.toscrape.com), un sitio público creado
> expresamente para practicar scraping. **No** incluye secretos ni se hace
> pasar por un navegador.

## Qué muestra esta demo

- Scraping configurable por **selectores CSS**: para otro sitio se cambia el
  config, sin tocar el código, siempre que el precio y el stock vengan en el
  HTML de la página (no ejecuta JavaScript) y los términos del sitio permitan
  leerlo.
- Histórico en CSV + estado en JSON para comparar entre corridas.
- Detección de cambios: baja/sube de precio, se agota, vuelve el stock.
- Alertas por **email (SMTP)** y **webhook/ntfy**, configuradas por variables
  de entorno (nunca en el repo).
- **User-Agent honesto e identificable** (no imita a Chrome), pausa entre
  peticiones y solo datos públicos.
- Tests con `pytest` y licencia MIT.

## Cómo funciona

```
config.yaml ──▶ scraper (requests + BeautifulSoup) ──▶ observaciones
                                                          │
                     ┌────────────────────────────────────┤
                     ▼                                     ▼
            histórico (data/history.csv)        estado previo (data/state.json)
                     │                                     │
                     └──────────────▶ diff ◀───────────────┘
                                       │
                           ¿hay cambios? ──sí──▶ alertas (email / webhook / ntfy)
                                       │
                                       └──no──▶ nada (solo guarda el histórico)
```

## Instalación

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env     # plantilla de variables para las alertas; el programa no la carga solo (ver «Alertas»)
```

## Uso

```bash
# Revisa los productos del config, guarda histórico y manda alertas si hay cambios
python -m price_watcher.cli -c config.example.yaml

# Solo revisar y guardar, sin enviar alertas
python -m price_watcher.cli -c config.example.yaml --no-notify
```

### Configuración

Cada producto define su URL y los selectores CSS del precio y del stock:

```yaml
settings:
  user_agent: "price-watcher-demo/1.0 (+https://github.com/IxSnow/price-watcher-demo; monitor de portafolio)"
  request_delay_seconds: 2.0
  currency: "GBP"

products:
  - id: "light-in-the-attic"
    name: "A Light in the Attic"
    url: "https://books.toscrape.com/catalogue/a-light-in-the-attic_1000/index.html"
    price_selector: "p.price_color"
    stock_selector: "p.availability"
```

Para otro sitio se cambian `url`, `price_selector` y `stock_selector` (y, si
hace falta, los regex de stock); ver `config.example.yaml`. Funciona con
páginas que traen el precio en el HTML: el programa no ejecuta JavaScript ni
inicia sesión. Antes de apuntarlo a un sitio, revisa sus términos de uso y su
`robots.txt`.

### Alertas (variables de entorno)

Se configuran con variables de entorno; `.env.example` trae la lista. El
programa no carga el archivo `.env` por sí solo: hay que exportar las
variables en la terminal (o en la línea de cron) antes de ejecutarlo. Si
faltan, esa alerta se omite y la corrida igual guarda el histórico:

- **Email:** `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`,
  `ALERT_EMAIL_FROM`, `ALERT_EMAIL_TO`.
- **Webhook genérico** (Slack/Discord/Make/n8n...): `WEBHOOK_URL`
  (recibe `POST` con `{"title", "message"}`).
- **ntfy** (push al celular): `NTFY_SERVER`, `NTFY_TOPIC`.

### Programación diaria (ejemplo con cron)

```cron
# Todos los días a las 09:00
0 9 * * * cd /ruta/a/price-watcher && .venv/bin/python -m price_watcher.cli -c config.example.yaml >> data/cron.log 2>&1
```

## Salida de ejemplo

Las dos primeras corridas son reales contra books.toscrape.com, sin nada
modificado. Primera corrida (todo nuevo):

```
=== price-watcher 1.0.0 — resumen de la corrida ===
  A Light in the Attic: GBP 51.77 — en stock (22 u.)
  Tipping the Velvet: GBP 53.74 — en stock (20 u.)
  Soumission: GBP 50.10 — en stock (20 u.)
  Sharp Objects: GBP 47.82 — en stock (20 u.)

--- Cambios respecto a la corrida anterior ---
  [new] A Light in the Attic: Nuevo producto monitoreado a GBP 51.77.
  ...
```

La salida de una corrida sin cambios está completa en
[`examples/sample_run_sin_cambios.txt`](examples/sample_run_sin_cambios.txt).

### Ejemplo de alerta: el estado anterior es simulado

**La baja de precio y la vuelta de stock de este ejemplo no ocurrieron en el
sitio.** books.toscrape.com no cambia sus precios ni su stock, así que para
mostrar una alerta se simuló la corrida anterior. Antes de la tercera corrida
se editó `data/state.json` desde fuera del programa, con un script de pocas
líneas. Ese archivo es donde cada corrida deja lo que vio, y contra él compara
la siguiente; se le pusieron dos valores inventados:

- precio de "A Light in the Attic": GBP 55.00 (el sitio mostraba GBP 51.77);
- "Soumission": agotado (el sitio mostraba stock).

En esa tercera corrida los precios y el stock sí se leyeron del sitio; los dos
cambios salen de compararlos con esos valores inventados. El programa no tiene
una opción de simulación: para reproducirlo, corre una vez, cambia esos dos
valores en `data/state.json` (`"price": 55.0` y `"in_stock": false`) y vuelve a
correr.

Salida de esa tercera corrida (desde la sección de cambios), con la alerta
enviada a un receptor webhook local de prueba en `127.0.0.1`:

```
--- Cambios respecto a la corrida anterior ---
  [price_drop] A Light in the Attic: El precio bajó de GBP 55.00 a GBP 51.77 (-3.23).
  [back_in_stock] Soumission: Volvió a haber stock.

--- Alertas ---
  email omitido (faltan SMTP_HOST o ALERT_EMAIL_TO)
  send_webhook: enviado
```

Cuerpo JSON que recibió ese receptor:

```json
{
  "title": "price-watcher: 2 cambio(s) detectado(s)",
  "message": "Se detectaron los siguientes cambios:\n\n- [price_drop] A Light in the Attic: El precio bajó de GBP 55.00 a GBP 51.77 (-3.23).\n  https://books.toscrape.com/catalogue/a-light-in-the-attic_1000/index.html\n- [back_in_stock] Soumission: Volvió a haber stock.\n  https://books.toscrape.com/catalogue/soumission_998/index.html"
}
```

En [`examples/`](examples/) están el histórico de las tres corridas
(`sample_history.csv`) y el estado que dejó la última (`sample_state.json`);
los dos guardan lo que se leyó del sitio, no los valores simulados. Los
transcripts `sample_run_primera.txt` y `sample_run_sin_cambios.txt` se
generaron justo después, repitiendo desde cero una primera corrida y una
corrida sin cambios: su salida es igual a la de las dos primeras, pero esas
dos repeticiones no están en el histórico. El transcript de la tercera corrida
no se guardó.

## Tests

```bash
pip install -r requirements-dev.txt
pytest -q          # 13 tests (parseo de precio, stock y detección de cambios)
```

## Uso responsable

- Solo **datos públicos**; sin logins ni captchas.
- **User-Agent honesto** que te identifica y enlaza al repositorio.
- Pausa configurable entre peticiones para no sobrecargar el sitio.
- Los términos de uso y el `robots.txt` del sitio los revisas tú antes de
  usarlo: el programa no los comprueba por sí solo.

## Licencia

MIT — ver [LICENSE](LICENSE).
