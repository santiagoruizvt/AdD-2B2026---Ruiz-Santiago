# AdD-2B2026---Ruiz-Santiago

Este repositorio contiene los trabajos individuales de la asignatura Análisis de Datos. El objetivo principal es realizar un análisis exploratorio de datos (EDA) sobre el dataset "Premier League All Players Stats 23/24".

## Descripción del proyecto

En este proyecto se explora el rendimiento de jugadores de la Premier League 2023/2024 con técnicas de análisis de datos y visualización. El análisis incluye:
- Carga y limpieza de datos
- Estadísticas descriptivas
- Comparación de métricas ofensivas y defensivas
- Identificación de patrones y tendencias por posición y nacionalidad

## Dataset

El dataset utilizado es `dataset/premier-player-23-24.csv`.

### Columnas principales y su significado

- `Player`: El nombre del jugador.
- `Nation`: La nacionalidad del jugador.
- `Pos`: La posición del jugador (por ejemplo, delantero, centrocampista, defensor).
- `Age`: La edad del jugador.
- `MP` (Minutes Played): Total de minutos jugados por el jugador.
- `Starts`: Número de partidos que el jugador inició.
- `Min` (Minutes): Total de minutos jugados por el jugador (puede coincidir con `MP`).
- `90s` (90s Played): Equivalente en partidos de 90 minutos jugados por el jugador (por ejemplo, 1.5 = 135 minutos).
- `Gls` (Goals): Número total de goles anotados por el jugador.
- `Ast` (Assists): Número total de asistencias realizadas por el jugador.
- `G+A` (Goals + Assists): Total de goles y asistencias combinados.
- `G-PK` (Goals - Penalty Kicks): Total de goles anotados excluyendo penales.
- `PK` (Penalty Kicks): Número de goles de penal convertidos por el jugador.
- `PKatt` (Penalty Kicks Attempted): Número de penales intentados por el jugador.
- `CrdY` (Yellow Cards): Número de tarjetas amarillas recibidas por el jugador.
- `CrdR` (Red Cards): Número de tarjetas rojas recibidas por el jugador.
- `xG` (Expected Goals): Goles esperados a partir de los tiros del jugador.
- `npxG` (Non-Penalty Expected Goals): Goles esperados excluyendo penales.
- `xAG` (Expected Assists): Asistencias esperadas a partir de los pases del jugador.
- `npxG+xAG` (Non-Penalty xG + xAG): Total de goles esperados no penal y asistencias esperadas.
- `PrgC` (Progressive Carries): Cantidad de veces que el jugador llevó el balón hacia adelante.
- `PrgP` (Progressive Passes): Número de pases que llevaron el balón hacia adelante.
- `PrgR` (Progressive Runs): Cantidad de veces que el jugador hizo carreras hacia adelante con el balón.
- `G+A-PK` (Goals + Assists - Penalty Kicks): Total de goles y asistencias menos los goles de penal.
- `xG+xAG` (Expected Goals + Expected Assists): Total de goles esperados y asistencias esperadas.
- `Team` (Team): Equipo del cual forma parte

> Nota: algunas métricas aparecen repetidas en el dataset porque se usan diferentes combinaciones o versiones de conteo, pero su significado general ya está descrito arriba.
