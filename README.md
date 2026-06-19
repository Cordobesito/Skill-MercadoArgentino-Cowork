# argentina-market-data

Skill de Claude para obtener y analizar datos del mercado financiero argentino en tiempo real, sin API key ni registro.

## Qué hace

Trae datos públicos y gratuitos de:

- **Dólar**: oficial, mayorista, blue, MEP, CCL, cripto/USDT, tarjeta y solidario.
- **Riesgo país** (EMBI, puntos básicos).
- **Inflación INDEC** (mensual e interanual).
- **Tasas BCRA**: TAMAR, BADLAR, caución (vía proxy), reservas internacionales, base monetaria, M2.
- **Plazo fijo**: ranking de TNA por banco.
- **Letras** (LECAP/BONCAP): ticker, vencimiento, valor presente.
- **FCI**: cantidad de fondos por categoría.
- **REM**: relevamiento de expectativas de mercado del BCRA.

## Por qué no usa la API de BYMA

BYMA exige estar registrado como Agente Miembro y pedir credenciales por mail — no es viable para un usuario individual. En su lugar, esta skill combina dos fuentes públicas sin auth:

- [BCRA — Estadísticas Monetarias v4.0](https://api.bcra.gob.ar) (oficial)
- [ArgentinaDatos](https://api.argentinadatos.com) (no oficial, MIT, agrega dólar/inflación/tasas/FCI/letras)

## Instalación

1. Descargar `argentina-market-data.skill` (o clonar este repo).
2. En Claude, ir a Settings → Capabilities → Skills → Add skill, y subir el archivo `.skill`.

## Uso

```bash
python3 scripts/fetch_market_data.py                        # reporte completo en texto
python3 scripts/fetch_market_data.py --json                  # mismo dato en JSON
python3 scripts/fetch_market_data.py --section dolar tasas    # solo secciones puntuales
```

Secciones disponibles: `dolar`, `riesgo_pais`, `inflacion`, `tasas`, `plazo_fijo`, `fci`, `letras`, `rem`.

Una vez instalada la skill, simplemente preguntale a Claude por el dólar, el riesgo país, las tasas, etc. — no hace falta invocar el script a mano.

## Estructura del repo

```
argentina-market-data/
├── SKILL.md                       # definición de la skill (frontmatter + instrucciones)
└── scripts/
    └── fetch_market_data.py       # script que consulta BCRA + ArgentinaDatos
```

## Notas sobre los datos

- `reservas`, `base_monetaria` y `m2` se muestran en miles de millones (el script ya hace la conversión de unidades).
- `caucion_proxy` no es la caución bursátil real, sino la tasa de pases entre terceros a 1 día (lo más cercano que publica el BCRA sin registro).
- Si una fuente falla, esa sección devuelve `{"error": "..."}` en vez de abortar todo el reporte.

## Cruce con Google Sheets / Docs / Slides

La skill solo obtiene datos. Para llevarlos a Sheets/Docs/Slides: generar el reporte con `--json` y combinarlo con las skills `xlsx`/`docx`/`pptx` o un conector de Google, si está disponible.

## Licencia

MIT. Los datos provienen de fuentes públicas (BCRA, ArgentinaDatos) sujetas a sus propios términos de uso. Esta skill no constituye asesoramiento financiero.
