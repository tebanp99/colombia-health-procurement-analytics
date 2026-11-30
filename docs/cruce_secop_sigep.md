# Cruce SECOP II–SIGEP II por NIT

## Fecha de ejecución

- Fecha: 25/11/2026
- Hora local: 11:50 a.m.
- Notebook utilizado: `notebooks/01_validacion_fuentes.ipynb`

## Periodo y filtros

- SECOP II: contratos firmados desde el 1 de enero de 2024 hasta el 16 de noviembre de 2026.
- SIGEP II: Septiembre de 2026.
- Criterios SECOP: prestación de servicios, proveedor con cédula, entidad del sector Salud y Protección Social o entidad identificada por nombre como hospital, E.S.E. o secretaría de salud, y valor del contrato de hasta $1.000 millones.
- Campos usados para comparar: `nit_entidad` en SECOP II y `nit` en SIGEP II.

## Resultados

- NIT únicos en SECOP: 195
- NIT únicos en SIGEP: 3358
- NIT coincidentes: 100
- Coincidencia sobre SECOP: 51.3 %
- Coincidencia sobre SIGEP: 3.0 %

## Interpretación

Se encontraron coincidencias por NIT para 100 de las 195 entidades identificadas en SECOP II, lo que equivale al 51,3 % de las entidades de SECOP incluidas en este análisis. Por tanto, el cruce con SIGEP permitiría complementar la información de aproximadamente la mitad de esas entidades, pero no cubriría el universo completo.

El 3,0 % calculado sobre SIGEP corresponde a 100 de sus 3.358 NIT. Este porcentaje debe interpretarse con cautela: SIGEP incluye entidades de distintos sectores, mientras que el análisis de SECOP se limita a contratación asociada con salud. Por eso, ese denominador amplio no mide por sí solo la calidad del cruce para el sector salud.

Las coincidencias representan entidades, no contratos ni personas. Antes de incorporar SIGEP al tablero, conviene revisar que las entidades coincidentes sean de salud y dejar documentadas las que no cruzan. Los indicadores que combinen ambas fuentes deberán calcularse solo para las entidades coincidentes y señalar esa cobertura; no deben presentarse como representativos de todas las entidades del análisis.

## Evidencia

Los filtros y el cálculo están documentados en `notebooks/01_validacion_fuentes.ipynb`. Los resultados se obtuvieron agrupando los registros por NIT, sin descargar las bases completas.

### Hallazgos de calidad de la tabla limpia

- Filas: 271.483
- Duplicados de `id_contrato`: 0
- Valores vacíos en los campos clave revisados: 0
- Fechas de firma inválidas: 0
- Valores superiores a $1.000 millones: 0
- Contratos sin duración calculable: 4.032
- Contratos con duración negativa: 78
- Contratos marcados como EBS en 2026: 8.857
- Diferencia por reconciliar frente a la cifra de 3.647 de la propuesta: revisar periodo de consulta y definición exacta del filtro EBS.


### Validación y actualización del indicador EBS

- Regla aplicada: el objeto contractual contiene “equipo básico” o “equipos básicos”.
- Revisión manual inicial: los 20 ejemplos revisados parecen referirse a Equipos Básicos de Salud.
- Contratos marcados en 2026: 8.857.
- Periodo del 1 de enero al 6 de agosto: 2024 = 1.595; 2025 = 4.483; 2026 = 7.337.
- Periodo del 7 de agosto al 16 de noviembre: 2024 = 1.898; 2025 = 3.735; 2026 = 1.520.
- Variación 2026 frente a 2025, 1 de enero–6 de agosto: +63,7 %.
- Variación 2026 frente a 2025, 7 de agosto–16 de noviembre: -59,3 %.
- Variación 2026 frente a 2024, 7 de agosto–16 de noviembre: -19,9 %.
- Las cifras difieren de la propuesta preliminar; el análisis final usa la extracción consultada el 25 de noviembre de 2026.
- Los resultados describen contratos y no establecen causalidad.