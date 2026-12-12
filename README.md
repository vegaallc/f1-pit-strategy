# Estrategia de paradas en F1: degradación de neumáticos y coste de entrar en boxes

Medir cuánto se degrada cada compuesto en cada circuito y cuánto tiempo cuesta una parada
(paso por el pit lane + coche parado). Con esas dos piezas, simular la carrera con distintas estrategias
(1 o 2 paradas, distintos compuestos y vueltas de parada) para encontrar la más rápida, y compararla con
lo que hicieron los equipos.

Datos de la API pública [OpenF1](https://openf1.org): temporadas 2025 y 2026, 47 carreras.

## Estructura

```
notebooks/
  01_descarga_datos      descarga de OpenF1: vueltas, stints, paradas, race_control, carreras
data/raw/                datos tal cual salen de la API (no versionados)
data/processed/          datos limpios (no versionados)
cache/                   caché HTTP de OpenF1 (no versionada)
models/                  modelos (no versionados)
docs/img/                gráficas del README
```

## Puesta en marcha

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Ejecuta los notebooks en orden desde la carpeta `notebooks/`. La primera descarga tarda bastante por el
límite de peticiones de OpenF1. Después todo sale de la caché.
