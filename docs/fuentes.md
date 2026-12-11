# Fuentes: qué son, qué aportan y cómo se usan

Glosario de todas las fuentes del proyecto. Para cada una se indica **qué es**, **qué
información aporta**, **cómo se usó** y **dónde** está en el repositorio. Las descargas las
hace `scripts/01_descargar_datos.py` (las URL exactas están ahí); lo transcrito a mano está en
`params/`; el control de cada número contra su fuente, en la [trazabilidad](trazabilidad_datos.md). Cómo se
combinan, en los [diagramas](diagramas.md); el método completo, en la [metodología](metodologia.md).

## Resumen

| Fuente | Quién la produce | Para qué se usa | Entra en el cálculo |
|---|---|---|---|
| [EPH](#eph-encuesta-permanente-de-hogares) | INDEC | Ingresos de cada persona; deciles | Sí, es la base |
| [ENGHo](#engho-encuesta-nacional-de-gastos-de-los-hogares) | INDEC | Cuánto y qué consume cada nivel de ingreso | Sí |
| [Recaudación por impuesto](#recaudación-por-impuesto-dniaf) | DNIAF (Min. de Economía) | Cuánto se cobró de cada impuesto | Sí |
| [Anuarios de estadísticas tributarias](#anuarios-de-estadísticas-tributarias-arca) | ARCA (ex AFIP) | Ingreso, Ganancias y patrimonio declarados por tramo | Sí |
| [Normativa de Ganancias](#normativa-de-ganancias-dniaf) | DNIAF | Escalas y deducciones de cada año | Sí (`params/`) |
| [Tablas del monotributo](#tablas-del-monotributo) | ARCA; Ley 25.865 | Cuota de cada categoría | Variante |
| [Normativa de seguridad social](#normativa-de-seguridad-social) | Leyes, decretos, Res. ANSES | Aportes, contribuciones y su tope | Sí (`params/`) |
| [Consumo privado y PIB](#consumo-privado-y-pib-cuentas-nacionales) | INDEC | Escala de los impuestos al consumo; validación | Sí |
| [Cuenta de generación del ingreso](#cuenta-de-generación-del-ingreso-cgi) | INDEC | Total de salarios e ingreso mixto del país | Variante |
| [Posición de inversión internacional](#posición-de-inversión-internacional-pii) | INDEC | Activos externos privados | Variante |
| [Tipo de cambio A 3500](#tipo-de-cambio-comunicación-a-3500) | BCRA | Pasar activos externos a pesos | Variante |
| [Población total](#población-total-banco-mundial) | Banco Mundial | Llevar la encuesta al total del país | Sí |
| [RIPTE](#ripte) | Secretaría de Trabajo | Anualizar sueldos; actualizar ingresos | Sí |
| [Haber mínimo jubilatorio](#haber-mínimo-jubilatorio) | ANSES | Tope de aportes; deducción de jubilados | Sí |
| [Salario mínimo (SMVM)](#salario-mínimo-vital-y-móvil-smvm) | Secretaría de Trabajo | Régimen cedular de Ganancias 2024 | Sí |
| [Índices de precios (IPC)](#índices-de-precios-al-consumidor-ipc) | INDEC y San Luis | Pesos constantes (`fig6b`) | Sólo gráficos |
| [Canasta básica total](#canasta-básica-total-cbt) | INDEC | Ingreso medido en canastas | Sólo gráficos |
| [Tabla de equivalencias](#tabla-de-equivalencias-adulto-equivalente) | INDEC | Pasar personas a adultos equivalentes | Sólo gráficos |
| [Distribución del ingreso (informe)](#evolución-de-la-distribución-del-ingreso-indec) | INDEC | Validar los deciles | Sólo validación |
| [Argendata / Pessino et al.](#argendata-fundar--pessino-rasteletti-artana-y-lustig) | Fundar; Oxford Open Economics | Comparar; dos supuestos tomados | Comparación |
| [International Tax Observatory](#international-tax-observatory-ito) | Paris School of Economics | Comparar | Comparación |
| [De Rosa, Flores y Morgan](#de-rosa-flores-y-morgan-2024) | World Development | Comparar; multiplicador de rentas | Comparación y variante |
| [Alstadsæter, Johannesen y Zucman](#alstadsæter-johannesen-y-zucman-2019) | American Economic Review | Escenario de ingreso no declarado del 1% | Control del 1% |
| [Sinceramiento fiscal 2016](#sinceramiento-fiscal-2016-ley-27260) | AFIP | Evidencia de bienes no declarados | Sólo texto |
| [Londoño-Vélez y Tortarolo](#londoño-vélez-y-tortarolo-2025) | EU Tax Observatory | Evidencia de patrimonio no declarado en la cima | Sólo texto |
| [Revenue Statistics (OCDE)](#revenue-statistics-in-latin-america-and-the-caribbean-ocde) | OCDE, CEPAL, CIAT, BID | Entender la comparación con el ITO | Comparación |
| [Estudios previos](#estudios-previos-de-incidencia-en-argentina) | CEPAL, CEQ y otros | Comparar | Comparación |

"Variante" quiere decir que sólo se usa en una medida alternativa, no en la principal.
"Comparación": no entra en ningún número del proyecto.

---

## 1. Encuestas a hogares

### EPH (Encuesta Permanente de Hogares)

- **Qué es.** La encuesta trimestral del INDEC sobre empleo e ingresos, en 31 aglomerados
  urbanos (65% de la población del país en 2025). Microdatos por persona y por hogar,
  2003T3-2025T4.
- **Qué aporta.** El ingreso de cada persona por fuente (sueldo, jubilación, cuentapropia,
  rentas, aguinaldo), si es asalariado registrado (tiene descuento jubilatorio), el tamaño del
  hogar y el ingreso per cápita familiar. Es la población del estudio.
- **Cómo se usó.**
  - Ordenar a las personas por ingreso per cápita familiar y armar deciles y percentiles.
  - Saber qué independientes pagan monotributo (pregunta PP05I, desde 2023T4) y su rama de
    actividad (variante `con_monotributo`).
  - Simular persona por persona aportes, contribuciones y Ganancias (de neto a bruto), con las
    reglas de cada mes.
  - Corregir el aguinaldo a base devengada.
  - Promediar los trimestres disponibles de cada año (faltan 2007T3, 2015T3-T4 y 2016T1).
- **Dónde.** `data/raw/eph/`, `src/incidencia/eph.py`, `src/incidencia/directos.py`,
  `scripts/04_microsimulacion_eph.py`. Cómo funciona el simulador: [microsimulación](microsimulacion.md).
- **Limitaciones.** Sólo aglomerados urbanos; los de más ingresos declaran menos de lo que
  ganan o no responden; 2007-2015 con el INDEC intervenido.

### ENGHo (Encuesta Nacional de Gastos de los Hogares)

- **Qué es.** La encuesta del INDEC sobre qué compra cada hogar, artículo por artículo.
  Ediciones 2004/05, 2012/13 y 2017/18.
- **Qué aporta.** Cuánto gasta cada nivel de ingreso respecto de lo que gana y en qué (alimentos
  exentos de IVA o con alícuota reducida, tabaco, alcohol, autos, telefonía, etc.).
- **Cómo se usó.**
  - A cada decil de la EPH se le asigna el gasto y la canasta de los hogares de la ENGHo con su
    mismo ingreso relativo a la media.
  - Cada artículo se clasifica por su alícuota de IVA y su impuesto interno.
  - Entre ediciones se interpola en el tiempo.
- **Dónde.** `data/raw/engho/`, `scripts/02_procesar_engho.py`, `src/incidencia/clasificador.py`,
  `src/incidencia/indirectos.py`.
- **Limitaciones.** Su veintil más alto es el techo de lo que se observa: por encima, el consumo
  del 1% se extrapola. La última edición es de 2017/18.

---

## 2. Impuestos y normativa

### Recaudación por impuesto (DNIAF)

- **Qué es.** La serie de recaudación nominal, nacional y provincial, de la Dirección Nacional de
  Investigaciones y Análisis Fiscal del Ministerio de Economía, desde 1991, con clasificación
  internacional.
- **Qué aporta.** Cuánto se cobró cada año de cada impuesto: Ganancias de personas y de
  sociedades, Bienes Personales, IVA, internos por rubro, cheque, combustibles, derechos de
  exportación, monotributo, aportes y contribuciones, Ingresos Brutos y el resto de los
  provinciales.
- **Cómo se usó.**
  - El nivel de los impuestos al consumo: lo recaudado por cada peso de consumo privado se
    aplica al consumo de cada decil. Así el estudio cobra lo que efectivamente se recaudó y no
    la alícuota de la ley.
  - La Ganancias que la simulación no capta (recaudado menos simulado) y Bienes Personales.
  - La cobertura del estudio (qué parte de todo lo recaudado entra) y la validación.
  - El nivel del monotributo en la variante `con_monotributo` (línea del régimen simplificado).
- **Dónde.** `data/raw/recaudacion/dniaf_recaudacion_nominal_clasif_internacional.xlsx`,
  `scripts/03_recaudacion_macro.py` → `data/processed/recaudacion_macro.csv`.
- **Nota.** El pipeline baja también otras planillas de la DNIAF y de ARCA (presión tributaria,
  series anuales por impuesto) que hoy no se usan.

### Anuarios de estadísticas tributarias (ARCA)

- **Qué es.** Los anuarios de ARCA (ex AFIP), 2003-2025, con las declaraciones juradas de
  Ganancias de personas humanas agrupadas por tramo de ingresos gravados (años fiscales
  2002-2024).
- **Qué aporta.** Por tramo: cuántas personas declaran, su ingreso (ingresos gravados,
  ganancia neta sujeta a impuesto, resultado neto, rentas exentas), el impuesto determinado y el
  patrimonio neto que declaran en esa misma presentación. También: el ingreso de cada categoría
  (cuadros 2.2.2.1.1 y 2.2.2.1.2; la 4ta es el trabajo personal), las deducciones generales con los
  aportes y cuántos aportan como empleados (2.2.2.1.4) y el "monto consumido", que el sistema de
  ARCA calcula como saldo de la justificación patrimonial (2.2.2.1.8). Es la única fuente que ve
  bien a los de más ingresos. No se usan las declaraciones de Bienes Personales.
- **Cómo se usó.**
  - Completar la cima de la EPH: donde lo declarado al fisco más supera a la encuesta, se les
    suma a esas personas el ingreso que la encuesta no capta y la Ganancias que pagan por él.
  - Repartir el resto de la Ganancias no simulada y Bienes Personales (este último según el
    patrimonio declarado en Ganancias).
  - Estimar el 1% más rico sólo con declaraciones juradas: la medida de control (figuras 10 y A.4
    del informe; `fig7_top1`).
  - Saber quién tiene bienes en el exterior: los declaran en Bienes Personales unas 87.000 personas
    (cuadro 2.5.1.2.3), lo que justifica atribuir la renta de la cartera externa al 1% más rico.
  - 2025 usa las declaraciones de 2024 actualizadas (las de 2025 todavía no se publicaron).
- **Dónde.** `data/raw/anuarios_arca/`, `scripts/aux_anuarios_arca.py`,
  `scripts/09_ingresos_altos.py`, `scripts/10_top1.py`.

### Normativa de Ganancias (DNIAF)

- **Qué es.** El documento de la DNIAF "Impuesto a las Ganancias desde el año 2000 al 2025", con
  las escalas, deducciones y regímenes especiales de cada período.
- **Qué aporta.** Las reglas para calcular la Ganancias de un asalariado o jubilado en cada mes:
  mínimo no imponible, cargas de familia, deducción especial, escala, reducción de deducciones
  hasta 2008, Dto. 1242/2013, Ley 27.617, régimen cedular de 10/2023 a 06/2024.
- **Cómo se usó.** Transcrita a `params/ganancias.yaml` y aplicada en la microsimulación. Cada
  número fue buscado en el PDF (`docs/trazabilidad_datos.md`, B).
- **Dónde.** `data/raw/normativa/`, `params/ganancias.yaml`, `src/incidencia/directos.py`.

### Tablas del monotributo

- **Qué es.** Las categorías del Régimen Simplificado de cada período: Ley 25.865 (2004-2009, texto
  original) y las 22 tablas de "Montos y categorías anteriores" de ARCA (2010 a 2026).
- **Qué aporta.** El tope de facturación de cada categoría y la cuota mensual separada en impuesto
  integrado (servicios y venta de bienes), aporte jubilatorio y obra social.
- **Cómo se usó.** Para la variante `con_monotributo`: a cada independiente que paga se le asigna la
  cuota de su categoría. Cada fila se controló contra su total; las correcciones están anotadas.
- **Dónde.** `params/monotributo.yaml`, `monotributo_mes` en `src/incidencia/directos.py`.

### Normativa de seguridad social

- **Qué es.** Leyes, decretos y resoluciones de la ANSES: Dto. 814/2001 y modificatorias, Ley
  27.430, Ley 27.541, Dto. 390/2003, Ley 26.222, resoluciones de movilidad, entre otras.
- **Qué aporta.** Alícuotas de aportes (jubilación, INSSJP) y de contribuciones patronales, el
  aporte reducido a las AFJP hasta 2007 y el tope de la base de aportes.
- **Cómo se usó.** Transcrita a `params/seguridad_social.yaml` y `params/lmi.csv` (tope de
  aportes, armado por `scripts/aux_construir_lmi.py` con la serie del haber mínimo y anclas en
  resoluciones). Algunas alícuotas siguen marcadas como no verificadas.
- **Dónde.** `params/`, `src/incidencia/directos.py`.

---

## 3. Cuentas Nacionales y datos macroeconómicos

### Consumo privado y PIB (Cuentas Nacionales)

- **Qué es.** Consumo privado y PIB a precios corrientes, anuales, base 2004 (INDEC; series
  `4.3_DGCP_2004_A_27` y `4.3_OGP_2004_A_17` de datos.gob.ar).
- **Qué aporta.** El total de lo que consumen los hogares del país y el tamaño de la economía.
- **Cómo se usó.** El consumo privado es el denominador de "recaudado por peso de consumo",
  la tasa que se aplica al consumo de cada decil. El PIB, para expresar recaudación y
  cobertura como porcentaje del producto.
- **Dónde.** `data/raw/macro/`, `scripts/03_recaudacion_macro.py`.

### Cuenta de generación del ingreso (CGI)

- **Qué es.** La cuenta del INDEC que reparte el valor agregado entre trabajo asalariado,
  ingreso mixto (cuentapropistas) y excedente, desde 2016.
- **Qué aporta.** Cuánto suman en el país los salarios y el ingreso de los cuentapropistas.
- **Cómo se usó.** Sólo en la variante `ajuste_cn`: se llevan los salarios y el ingreso
  cuentapropista de la EPH al total de Cuentas Nacionales, cada uno con su factor. Para 2004-2015
  se usa la cobertura promedio de 2016-2018.
- **Dónde.** `data/raw/macro/serie_cgi_10_26.xls`, `scripts/aux_cuentas_nacionales.py`.

### Posición de inversión internacional (PII)

- **Qué es.** El cuadro del INDEC con los activos y pasivos externos del país (cuadro 18, "otros
  sectores", es decir, el sector privado no financiero).
- **Qué aporta.** Cuántos activos tiene afuera el sector privado: inversión de cartera (acciones,
  fondos, bonos) y moneda y depósitos (sobre todo billetes fuera del sistema).
- **Cómo se usó.** En la versión B del informe (panel B de `fig0`; ingreso completado, estimado): una renta de 4% anual
  sobre la inversión de cartera, atribuida al 1% más rico. La moneda y depósitos no se usa en la
  versión central (no rinde y está repartida); sí en la cota alta, 3% sobre todo el stock
  ([metodología](metodologia.md), sección 6).
- **Dónde.** `data/raw/macro/cin_II_2026.xls`, `scripts/aux_cuentas_nacionales.py`.

### Tipo de cambio (Comunicación A 3500)

- **Qué es.** El tipo de cambio mayorista de referencia del BCRA (serie `168.1_T_CAMBI500_D_0_0_17`).
- **Qué aporta.** El promedio anual de pesos por dólar.
- **Cómo se usó.** Para pasar a pesos los activos externos de la PII.

### Población total (Banco Mundial)

- **Qué es.** La población total de Argentina por año (indicador `SP.POP.TOTL`).
- **Qué aporta.** Cuántas personas tiene el país, no sólo los aglomerados de la EPH.
- **Cómo se usó.** Para pasar lo recaudado en todo el país a la escala de la encuesta ("por
  habitante", en la corrección de ingresos altos) y para la validación. No es la proyección del
  INDEC; difieren poco.
- **Dónde.** `data/raw/macro/poblacion_total_wb.json`, `scripts/03_recaudacion_macro.py`.

---

## 4. Salarios, precios y canastas

### RIPTE

- **Qué es.** La remuneración imponible promedio de los trabajadores estables, mensual
  (Secretaría de Trabajo).
- **Qué aporta.** Cómo evolucionan los sueldos registrados mes a mes.
- **Cómo se usó.** Para anualizar el sueldo mensual de la EPH al calcular Ganancias (que es
  anual) y para actualizar ingresos en el contrafáctico de población fija.

### Haber mínimo jubilatorio

- **Qué es.** El haber mínimo de la ANSES, mensual (serie `58.1_MP_0_M_13`).
- **Qué aporta.** La referencia de la movilidad previsional.
- **Cómo se usó.** Para encadenar el tope de la base de aportes entre resoluciones y para la
  deducción de jubilados en Ganancias (6 u 8 veces el haber mínimo, según el año).

### Salario mínimo, vital y móvil (SMVM)

- **Qué es.** El salario mínimo mensual (serie `57.1_SMVMM_0_M_34`).
- **Qué aporta.** Su valor en cada mes.
- **Cómo se usó.** Para el régimen cedular de Ganancias de 2024, definido en múltiplos del SMVM.

### Índices de precios al consumidor (IPC)

- **Qué es.** El IPC-GBA del INDEC hasta 2006, el IPC de San Luis para 2007-2016 (por la
  intervención del INDEC) y el IPC Nacional del INDEC desde 2017.
- **Qué aporta.** Cuánto subieron los precios.
- **Cómo se usó.** Sólo para expresar ingresos en pesos de hoy (`fig6b`) y para llevar hacia
  atrás la canasta básica antes de 2017.
- **Dónde.** `scripts/aux_deflactor.py`.

### Canasta básica total (CBT)

- **Qué es.** El costo mensual de la canasta básica total por adulto equivalente (un varón de 30 a
  60 años) en el Gran Buenos Aires (INDEC; serie oficial desde 04/2016). Define la línea de pobreza.
- **Qué aporta.** Un umbral de "lo necesario para no ser pobre" que se actualiza solo con los
  precios.
- **Cómo se usó.** Para medir el ingreso de cada grupo en canastas (`fig6` y figuras 5 y 6 del
  informe). Antes de 2017 se usa la de 2017 llevada hacia atrás con el IPC. El ingreso
  se divide por los adultos equivalentes del grupo, no por sus personas, para que esté en la misma
  unidad que la canasta (ver la tabla de equivalencias, abajo).

### Tabla de equivalencias (adulto equivalente)

- **Qué es.** La tabla del INDEC de unidades consumidoras por edad y sexo ("La medición de la
  pobreza y la indigencia en la Argentina", diciembre de 2016, anexo 7.1). Un varón de 30 a 45 años
  vale 1; una mujer de esa edad, 0,77; un chico de 6 años, 0,64.
- **Qué aporta.** Cuánto necesita cada persona respecto de un adulto de referencia.
- **Cómo se usó.** Con la edad y el sexo de cada persona de la EPH se suman los adultos equivalentes
  de cada grupo, y el ingreso se mide por adulto equivalente al compararlo con la canasta, como en la
  medición oficial de la pobreza.
- **Dónde.** `adulto_equivalente` en `src/incidencia/eph.py`.

---

## 5. Validación

### Evolución de la distribución del ingreso (INDEC)

- **Qué es.** El informe trimestral del INDEC con los deciles de ingreso per cápita familiar.
- **Qué aporta.** Los ingresos medios y los límites de cada decil, la media y la población.
- **Cómo se usó.** Para controlar que los deciles del proyecto coinciden con los oficiales:
  coinciden los diez deciles del cuarto trimestre de 2024 (`docs/metodologia.md`, sección 10).

---

## 6. Estudios usados para comparar

Ninguno entra en los números del proyecto. Sus datos están en `data/externos/`, con su
README.

### Argendata (Fundar) / Pessino, Rasteletti, Artana y Lustig

- **Qué es.** *Distributional effects of taxation in Latin America* (Oxford Open Economics, vol.
  4), con datos de 2018 para Argentina, publicado por Fundar en su plataforma Argendata. El
  paper está en `papers/`.
- **Qué aporta.** La tasa efectiva de cada decil en 2018, abierta en cinco tipos de impuesto
  (seguridad social, en cascada, Ganancias de personas y sociedades, IVA, otros indirectos).
- **Cómo se usó.**
  - Comparación de la sección 1 del informe y de `docs/validacion.md`, sección 3.
  - Dos supuestos tomados como variantes: los bienes exentos de IVA cargan 20% de la alícuota
    por sus insumos (`iva_exentos_20`) y el cheque como impuesto en cascada (`con_cheque`).
- **Dónde.** `data/externos/argendata_presion_por_decil_2018.csv`.

### International Tax Observatory (ITO)

- **Qué es.** El informe n.° 10 del observatorio de la Paris School of Economics, *Tax
  Progressivity and Inequality: Minimum Taxation of High-Net-Worth Individuals in Latin America
  and the Caribbean* (abril 2026), y su nota sobre Argentina (con la Friedrich Ebert Stiftung).
- **Qué aporta.** La tasa efectiva de cuatro grupos (50% más pobre, 40% medio, 10% y 1% más
  ricos) por tipo de impuesto, por hogar y con ingreso de Cuentas Nacionales. No dice el año;
  sus fuentes llegan a 2019.
- **Cómo se usó.** Comparación de la sección 1 del informe. Su categoría "patrimonio" incluye el
  impuesto al cheque (ver la fuente de la OCDE más abajo).
- **Dónde.** `data/externos/ito_2026_argentina.csv` (totales del texto; composición leída del
  gráfico, aproximada).

### De Rosa, Flores y Morgan (2024)

- **Qué es.** *More unequal or not as rich? Revisiting the Latin American exception* (World
  Development, vol. 184). Distribución del ingreso nacional y de los impuestos en diez países de
  América Latina. Es la base de los números del ITO. El paper está en `papers/`.
- **Qué aporta.** Que en las encuestas el ingreso del capital es el que peor se capta: hay que
  multiplicarlo "por un factor de 5 a 10 en la mayoría de los casos" para llegar a las Cuentas
  Nacionales (para Argentina no lo miden y usan el promedio regional). Y cómo se reparten los
  impuestos por tipo (Argentina 2019): en la región la carga total resulta regresiva.
- **Cómo se usó.**
  - El multiplicador de rentas (×7, punto medio de su rango) de la variante
    `ajuste_cn_rentas`.
  - Entender de dónde salen las cifras del ITO.

### Alstadsæter, Johannesen y Zucman (2019)

- **Qué es.** *Tax Evasion and Inequality*, American Economic Review 109(6). Cruza listas filtradas
  de clientes de bancos offshore con registros de patrimonio de Noruega, Suecia y Dinamarca.
- **Qué aporta.** El 0,01% más rico evade alrededor de un cuarto de sus impuestos, contra un 3% del
  promedio; las auditorías al azar detectan menos de 5% de esa evasión.
- **Cómo se usó.** El escenario de 25% de ingreso no salarial no declarado de la medida de control
  del 1% (`scripts/10_top1.py`), como escenario alto: es un dato del 0,01% y de otros países.

### Sinceramiento fiscal 2016 (Ley 27.260)

- **Qué es.** El blanqueo de 2016. Se exteriorizaron US$116.800 millones en bienes no declarados,
  unos 254.000 contribuyentes, el 80% de lo declarado en el exterior (AFIP; notas de Ámbito y
  Chequeado).
- **Cómo se usó.** Sólo en el texto del informe (sección 4), como evidencia de que la cima declaraba
  menos patrimonio, y por lo tanto menos renta, de la que tenía.

### Londoño-Vélez y Tortarolo (2025)

- **Qué es.** *Revealing 21% of GDP in Hidden Assets: Evidence from Argentina*, documento de trabajo
  (EU Tax Observatory, versión del 31/07/2025). Estudia el blanqueo de 2016 con declaraciones
  juradas de AFIP de patrimonio e ingreso. PDF:
  https://dtortarolo.github.io/WebPage/LondonoTortarolo_ArgentinaAmnesty_v6.pdf
- **Qué aporta.** Lo exteriorizado (21% del PBI, más del 80% en el exterior) se concentró en la
  cima. El 0,1% de mayor patrimonio más que duplicó lo que declaraba en 2016 y explica casi dos
  tercios del aumento, contra una suba de 13% por debajo del 1%. Con el ranking de ingresos de 2015
  fijo, el patrimonio declarado del 0,1% de mayores ingresos también más que se duplicó. En ese
  grupo, la renta del capital pasó del 5% del ingreso en 2015 al 15% en 2017 y a más del 20% cinco
  años después, y la Ganancias que paga subió 60% entre 2015 y 2021. Antes de las reformas, los
  activos de argentinos en el exterior equivalían al 36,5% del PBI (dato de Alstadsæter, Johannesen
  y Zucman, 2018).
- **Cómo se usó.** Sólo en el texto del informe (sección 4) y en la metodología, como evidencia
  argentina de que la cima declaraba bastante menos de lo que tenía y de que los escenarios de 5% y
  10% de la medida de control probablemente quedan cortos. No fija ningún escenario: mide
  patrimonio y no ingreso, y describe la situación previa a 2016.

### Revenue Statistics in Latin America and the Caribbean (OCDE)

- **Qué es.** La base de recaudación comparable entre países de la OCDE, la CEPAL, el CIAT y el
  BID, con clasificación internacional de impuestos. Consultada por DBnomics (serie
  `DSD_REV_LAC@DF_REVARG`).
- **Qué aporta.** Qué impuesto argentino cae en cada categoría internacional y cuánto recauda.
- **Cómo se usó.** Para verificar que el "patrimonio" del ITO incluye el cheque: en 2019,
  impuestos a la propiedad 2,61% del PIB, de los cuales cheque 1,62, sellos 0,41, inmobiliario
  0,41 y Bienes Personales 0,14 (`docs/metodologia.md`, sección 15).

### Estudios previos de incidencia en Argentina

- **Qué es.** Santiere, Gómez Sabaini y Rossignolo (CEPAL, datos 1997); Gómez Sabaini, Harriague
  y Rossignolo (2008); Gaggero y Rossignolo (CEFID-AR, 2010); Rossignolo (CEQ, 2012/13), entre
  otros.
- **Qué aporta.** Tasas por decil de otros años y métodos.
- **Cómo se usó.** Comparación en `docs/validacion.md`, sección 2. Detalle de cada uno, con
  página y lo que no se pudo verificar, en `docs/literatura_previa.md`.

---

## 7. Métodos tomados de la literatura

No son datos, sino formas de hacer la cuenta que vienen de otros trabajos:

| Qué | De dónde | Dónde se usa |
|---|---|---|
| Asignar impuestos al consumo según el ingreso relativo y comparar contra el ingreso | Manual del Commitment to Equity (CEQ), Lustig (ed.) | Toda la medida principal; variante `recursos_gasto` |
| Estimar el 1% más rico con declaraciones juradas por tramo | Alvaredo (2010) | `scripts/10_top1.py` |
| Rentas de encuesta × 7 | De Rosa, Flores y Morgan (2024) | Variante `ajuste_cn_rentas` |
| Bienes exentos cargan 20% del IVA; cheque en cascada | Pessino et al. | Variantes `iva_exentos_20`, `con_cheque` |
| Evasión de IVA según el lugar de compra | Bachas, Gadenne y Jensen | Pendiente (`docs/metodologia.md`, sección 14) |
