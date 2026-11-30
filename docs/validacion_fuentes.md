# Validación de fuentes y endpoints

## Registro de la consulta

- Fecha de verificación: 25 de noviembre de 2026
- Hora: 10:30 a.m.
- Zona horaria: America/Bogota
- Método: consulta de metadatos y solicitud de una fila con `$limit=1`
- Resultado de la prueba inicial: los tres endpoints respondieron y devolvieron una fila de muestra. Esta prueba valida el acceso y la estructura básica; todavía no mide el porcentaje de coincidencia por NIT.

## Fuentes verificadas

| Fuente | Identificador | Endpoint | Campos relevantes verificados | Uso |
|---|---|---|---|---|
| SECOP II – Contratos Electrónicos | `jbjy-vk9h` | https://www.datos.gov.co/resource/jbjy-vk9h.json | `nit_entidad`, `id_contrato`, `tipo_de_contrato`, `sector`, `fecha_de_firma` | Fuente principal de contratos y entidad contratante. |
| SIGEP II – Caracterización del Empleo Público | `h8rs-jxum` | https://www.datos.gov.co/resource/h8rs-jxum.json | `nit`, `nombre_de_la_entidad`, `a_o`, `mes` y variables agregadas de empleo | Fuente propuesta para el cruce por NIT. Sus registros están agregados por entidad y periodo. |
| SIGEP II – Conjunto de servidores públicos | `2jzx-383z` | https://www.datos.gov.co/resource/2jzx-383z.json | `codigosigep`, `nombreentidad`, `niveleducativo`, `niveljerarquicoempleo` | Puede servir para análisis por entidad, pero no para unión por NIT: los campos verificados no incluyen `nit`. |

## Prueba de respuesta

| Fuente | Código HTTP | Filas solicitadas | Resultado |
|---|---:|---:|---|
| SECOP II (`jbjy-vk9h`) | 200 | 1 | Endpoint accesible; se verificó el campo `nit_entidad`. |
| SIGEP II (`h8rs-jxum`) | 200 | 1 | Endpoint accesible; se verificó el campo `nit`. |
| SIGEP II (`2jzx-383z`) | 200 | 1 | Endpoint accesible; no se encontró un campo `nit` en los metadatos revisados. |

## Periodo de los datos consultados

- SECOP II: la prueba inicial solicitó una fila sin aplicar el filtro del proyecto; por tanto, esa fila no representa todavía el periodo de análisis.
- SIGEP II (`h8rs-jxum`): la muestra devuelta incluía `a_o = 2026` y `mes = 9`. Confirmar en el portal cuál es el periodo más reciente antes de realizar el cruce definitivo.
- Cruce por NIT: pendiente de calcular sobre los contratos filtrados del proyecto y el periodo SIGEP seleccionado.

## Evidencia y limitaciones

La prueba inicial fue una consulta mínima (`$limit=1`), no una descarga de las bases completas. Confirma que los endpoints responden y permite revisar los nombres de campo.

El conjunto `2jzx-383z` no permite hacer el cruce por NIT con SECOP II porque no se encontró ese campo. Para el cruce se utilizará `h8rs-jxum`, sujeto a medir la coincidencia de NIT entre las entidades de ambas fuentes.

No se deben interpretar los resultados de la prueba mínima como el resultado del análisis ni como el porcentaje de entidades coincidentes.

## Resultados

### Prueba de endpoints
SECOP II 200 application/json;charset=utf-8
Filas recibidas: 1
Campos: ['ciudad', 'codigo_de_categoria_principal', 'codigo_entidad', 'codigo_proveedor', 'condiciones_de_entrega', 'criterios_ambientales_en_la_evaluaci_n_de_las_ofertas', 'criterios_de_sostenibilidad_ambiental', 'departamento', 'descripcion_del_proceso', 'descripcion_documentos_tipo', 'destino_gasto', 'dias_adicionados', 'direcci_n_de_ejecuci_n_del_contrato', 'documento_proveedor', 'documentos_tipo', 'domicilio_representante_legal', 'duraci_n_del_contrato', 'el_contrato_puede_ser_prorrogado', 'entidad_centralizada', 'es_grupo', 'es_pyme', 'espostconflicto', 'estado_contrato', 'fecha_de_fin_del_contrato', 'fecha_de_firma', 'fecha_de_inicio_del_contrato', 'g_nero_representante_legal', 'habilita_pago_adelantado', 'id_contrato', 'identificaci_n_representante_legal', 'justificacion_modalidad_de', 'liquidaci_n', 'localizaci_n', 'modalidad_de_contratacion', 'n_mero_de_cuenta', 'n_mero_de_documento_ordenador_de_pago', 'n_mero_de_documento_ordenador_del_gasto', 'n_mero_de_documento_supervisor', 'nacionalidad_representante_legal', 'nit_entidad', 'nombre_del_banco', 'nombre_entidad', 'nombre_ordenador_de_pago', 'nombre_ordenador_del_gasto', 'nombre_representante_legal', 'nombre_supervisor', 'objeto_del_contrato', 'obligaci_n_ambiental', 'obligaciones_contractuales_o_poscontractuales_a_nivel_ambiental', 'obligaciones_posconsumo', 'obligaciones_postconsumo', 'orden', 'origen_de_los_recursos', 'pilares_del_acuerdo', 'presupuesto_general_de_la_nacion_pgn', 'proceso_de_compra', 'proveedor_adjudicado', 'puntos_del_acuerdo', 'rama', 'recursos_de_credito', 'recursos_propios', 'recursos_propios_alcald_as_gobernaciones_y_resguardos_ind_genas_', 'referencia_del_contrato', 'requisitos_ambientales_en_las_especificaciones_t_cnicas', 'reversion', 'saldo_cdp', 'saldo_vigencia', 'sector', 'sistema_general_de_participaciones', 'sistema_general_de_regal_as', 'tipo_de_contrato', 'tipo_de_cuenta', 'tipo_de_documento_ordenador_de_pago', 'tipo_de_documento_ordenador_del_gasto', 'tipo_de_documento_supervisor', 'tipo_de_identificaci_n_representante_legal', 'tipodocproveedor', 'urlproceso', 'uso_de_etiquetado_ecol_gico', 'valor_amortizado', 'valor_de_pago_adelantado', 'valor_del_contrato', 'valor_facturado', 'valor_pagado', 'valor_pendiente_de', 'valor_pendiente_de_ejecucion', 'valor_pendiente_de_pago']

SIGEP II por entidad 200 application/json;charset=utf-8
Filas recibidas: 1
Campos: ['a_o', 'c_digo_sigep', 'clasificaci_n_org_nica', 'edad_30_39', 'edad_40_49', 'edad_50_62', 'edad_63_y_mas', 'edad_menor_o_igual_a_29', 'experiencia_laboral_de_1', 'experiencia_laboral_de_11', 'experiencia_laboral_de_21', 'experiencia_laboral_de_31', 'experiencia_laboral_mayor', 'experiencia_laboral_menor', 'experiencia_laboral_sin_datos', 'fuente', 'genero_hombre', 'genero_mujer', 'genero_no_binario', 'mes', 'naturaleza_jur_dica', 'nit', 'nivel', 'nivel_educativo_doctorado', 'nivel_educativo_especializaci', 'nivel_educativo_maestr_a', 'nivel_educativo_primaria', 'nivel_educativo_profesional', 'nivel_educativo_secundaria', 'nivel_educativo_sin_datos', 'nivel_educativo_t_cnica_tecnol', 'nombre_de_la_entidad', 'orden', 'salario_mensual_promedio', 'sector', 'tipo_de_vinculaci_n']

SIGEP II servidores 200 application/json;charset=utf-8
Filas recibidas: 1
Campos: ['asignacionbasicasalarial', 'codigosigep', 'denominacionempleoactual', 'departamentodenacimiento', 'dependenciaempleoactual', 'fecha_de_vinculaci_n', 'iddepartamentodenacimiento', 'idmunicipiodenacimiento', 'mesesdeexperienciadocente', 'mesesdeexperienciaindependiente', 'mesesdeexperienciaprivado', 'mesesdeexperienciapublico', 'municipiodenacimiento', 'naturalezajuridica', 'niveleducativo', 'niveljerarquicoempleo', 'nombreentidad', 'orden', 'sexo', 'tipodenombramiento']

### Cruce SECOP II–SIGEP II por NIT
NIT únicos en SECOP: 195
NIT únicos en SIGEP: 3358
NIT coincidentes: 100
Coincidencia sobre SECOP: 51.3 %
Coincidencia sobre SIGEP: 3.0 %

### Volumen estimado de SECOP II
2024 HTTP 200
Contratos encontrados: 85411

2025 HTTP 200
Contratos encontrados: 98793

2026 hasta el 16 de noviembre HTTP 200
Contratos encontrados: 87279