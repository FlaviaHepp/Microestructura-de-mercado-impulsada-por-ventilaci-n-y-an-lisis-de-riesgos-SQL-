# 📊Microestructura de mercado impulsada por ventilación y análisis de riesgos SQL 

## 📌Descripción

Este proyecto reúne una colección de análisis cuantitativos orientados a eventos de mercado, desarrollados íntegramente en SQL, con foco en reacción del precio, volumen, volatilidad, tendencia y recuperación tras eventos relevantes.

El repositorio busca capturar cómo se manifiesta la información en el mercado a través del precio y el volumen durante eventos, integrando microestructura, indicadores técnicos y contexto de riesgo.

## 🎯Objetivos del Proyecto

- Analizar la relación precio-volumen en días de evento
- Medir la reacción inmediata y posterior del mercado
- Integrar volumen como confirmación o invalidación de señales
- Evaluar impacto, severidad y recuperación tras eventos
- Detectar regímenes de riesgo y liquidez
- Demostrar uso avanzado de SQL aplicado a finanzas

## 🧠Enfoque Analítico

El proyecto combina:

- Eventos de mercado (noticias, downgrades, M&A)
- Correlación precio-volumen
- Indicadores técnicos (tendencia y volatilidad)
- Análisis pre-evento, evento y post-evento
- Agregaciones a nivel activo, industria y sector

Preguntas clave:

- ¿El movimiento de precio está confirmado por volumen?
- ¿Qué tipo de eventos generan participación anómala?
- ¿Cómo cambia la liquidez durante shocks informativos?
- ¿Qué señales anticipan continuación o reversión?

## 🗂️Contenido del Repositorio
📁 Insights Principales

- Clasificación de Tickers por Robustez de la Tendencia (ADX)
- Confirmación de Tendencia Fuerte
- Clasificación de Eventos por Volatilidad Post-Evento
- Cobertura de la Volatilidad Sectorial por Eventos
- Cobertura de Noticias y Volatilidad Implícita (Kurtosis)
- Coincidencia de Eventos Negativos en la Industria
- Coincidencia de Extremos Técnicos y Noticias
- Compresión de Volatilidad previa a M&A
- Correlación de Días de Recuperación tras Downgrades
- Correlación Precio-Volumen en Días de Evento
- Cada insight está implementado como un query SQL independiente, enfocado en una hipótesis concreta de comportamiento del mercado.

## 🧮Tecnologías Utilizadas

- SQL
- Bases de datos relacionales
- Compatible con PostgreSQL / MySQL / BigQuery

## 🗃️Modelo de Datos (conceptual)

- tickers
- ticker_id
- nombre_empresa
- sector
- industria
- precios_y_volumen
- ticker_id
- fecha
- precio
- volumen
- eventos / noticias / corporativos
- ticker_id
- fecha_evento
- tipo_evento
- indicadores_tecnicos
- ticker_id
- fecha
- tendencia, volatilidad

## 📈Casos de Uso

- Confirmación de señales de precio con volumen
- Análisis de liquidez en días de evento
- Research event-driven
- Detección de movimientos institucionales
- Evaluación de riesgo y microestructura

## ⚠️Consideraciones

- El volumen confirma, no predice
- La correlación es sensible al contexto de mercado
- Recomendado complementar con:
- análisis intradiario
- gestión de riesgo
- validación histórica

## 🚀Posibles Extensiones

- Análisis intraday precio-volumen
- Detección de anomalías de volumen
- Score de convicción del movimiento
- Integración con Python / BI

## 👤Autor

Flavia Hepp
Event-Driven Market Microstructure & Risk Analytics · SQL
