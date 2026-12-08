# tfm

[![pruebas](https://github.com/juandiegounir/tfm/actions/workflows/pruebas.yml/badge.svg)](https://github.com/juandiegounir/tfm/actions/workflows/pruebas.yml)

Repositorio del prototipo de referencia del Trabajo Fin de Máster «Marco metodológico para la verificación criptográfica de la integridad y el orden de eventos en transacciones distribuidas con microservicios» (Máster Universitario en Ingeniería de Software y Sistemas Informáticos, UNIR), con el que se obtuvieron los resultados del apartado 4.6 del trabajo.

Autor: Juan Diego Medina Rojas.

## Contenido

El repositorio contiene el código del prototipo en TypeScript, con las pruebas de extremo a extremo y los datos de prueba del caso de estudio; un programa de evaluación, y la implementación independiente del modelo criptográfico en Python. Su arquitectura y la correspondencia entre el modelo y el código se describen en el apartado 4.5 del trabajo.

```
prototipo/      Prototipo en TypeScript, pruebas de extremo a extremo (Gherkin) y programa de evaluación
python/         Implementación independiente del modelo criptográfico
.github/        Integración continua en Linux, Windows y macOS
```

## Reproducción

Para reproducir la evaluación basta con clonar el repositorio y ejecutar en el directorio `prototipo`:

```bash
npm install
npm run probar
```

La orden comprueba los tipos, ejecuta el análisis estático, las pruebas de extremo a extremo y el programa de evaluación, y termina con error si algún resultado no coincide con el esperado.

La comparación con Python se ejecuta con `npm run vectores` en el directorio `prototipo` y, en el directorio `python`, con:

```bash
python -m pip install -r requirements.txt
python vectores.py
```

La ejecución documentada se realizó con Node.js 22.23.5, TypeScript 5.9.3, tsx 4.23.15, Cucumber 13.3.0, ESLint 10.15.0, typescript-eslint 8.74.0, Ruff 0.16.9 y Python 3.13.

## Datos de prueba

Los datos de prueba son ficticios: una transacción de referencia con la ejecución normal, cuatro variantes con los reintentos y reversos de los escenarios 4 y 5, y nueve transacciones para las pruebas de reintentos y de llegada fuera de orden.

Las claves Ed25519 son claves de demostración derivadas de una semilla fija y no deben utilizarse fuera de este contexto.

## Puntos de referencia del periodo

Valores completos de los puntos de referencia del periodo, calculados con SHA-256:

| Valor | SHA-256 |
|---|---|
| A₅ de TX-2026-000123 | `8b811cdbda0385eeba1dd8b43e22f4a2c0870952b2afac908dacec0c0478d807` |
| A₅ de TX-2026-000124 | `1e5c24675b6e3934ccd732b0bf284eb78cf0aedbcbab89fed2a3c36aba6ba3bd` |
| A₅ de TX-2026-000125 | `04cec0287376b1c87b76a2d71be90b4edfdf040a2163efb6c769d370c62c2578` |
| A₅ de TX-2026-000126 | `2677629033a1a5460e4d9217111938fe7d761ca3f731e44b1a2798d08a403c26` |
| A₅ de TX-2026-000127 | `778cecc59f9322639f1e481bca3bf6367402d3ea0ca16b27b18ccf683523d36d` |
| A₅ del historial reconstruido (escenario 6) | `39aceda05560f365ae8450a6975ddf1b6fb6310e3fcd78400568cfe092776a6d` |
| Raíz del periodo | `b968809d7fd6ad3d3f88d79a1a2d5efca2dbc8c02890f8fe5d43607095187c60` |
