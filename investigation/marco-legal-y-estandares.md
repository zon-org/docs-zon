# Marco legal y estándares

Documento de estudio y referencia. Ordena el marco normativo y técnico que la calculadora de huella debe considerar, en tres bloques:

1. **Leyes**: obligaciones de cumplimiento en Argentina.
2. **Parámetros, marcos y normas**: cómo medir y cómo trabajar de forma defendible y comparable.
3. **Agregados**: capacidades opcionales que suman valor legal o de confianza (firma, sello, verificación).

Origen del contenido: épica *Estándares y normas (ISO/IRAM)* (issue #50 de `zon-org/calculadora-motor`) y los documentos de investigación [firma-digital.md](./firma-digital.md) y [ghg-protocol.md](./ghg-protocol.md).

---

## 1. Leyes (Argentina)

### 1.1 Ley 25.326 — Protección de Datos Personales

**Qué regula.** Protege los datos personales, entendidos como toda información sobre una persona identificada o identificable. Establece un deber de seguridad y confidencialidad para quien los trata, y reconoce derechos de acceso, rectificación y supresión.

**Obligaciones operativas relevantes para el proyecto**

- Recolectar solo los datos que el cálculo necesita y declarar la finalidad.
- Mantener un inventario de datos personales: qué campo se procesa, dónde queda cada copia (archivo de entrada, salida, caché, logs, temporales), cuánto se conserva y quién puede leerla.
- Minimizar: para calcular una distancia alcanza con la localidad o las coordenadas. Un modo anonimizado debe reemplazar identificadores antes de escribir cualquier archivo, y las cachés y los logs no deben recibir campos personales.
- Poder localizar y eliminar todas las copias de los datos de una persona, con un procedimiento documentado y probado al menos una vez.
- Apoyar la protección en los controles de seguridad (restricción de acceso al directorio de salida, protección en reposo cuando corresponda, límites de retención). No se requiere un mecanismo separado.

**Aplicación a nuestro trabajo.** La calculadora procesa orígenes, destinos, nombres de evento y datos de contacto que llegan en los formularios. Esos datos pueden identificar personas, por lo que la ley aplica desde el momento en que se almacenan. El entregable asociado es `docs/legal-baseline-ar.md`, con el inventario de campos personales, su ubicación y la retención.

### 1.2 Ley 25.506 — Firma Digital

**Qué regula.** Distingue dos figuras con consecuencias jurídicas distintas:

- **Firma electrónica**: cualquier método de identificación o consentimiento digital que no cumple los requisitos formales de la ley (por ejemplo, usuario y contraseña, un PIN, un registro interno). Es válida, pero en caso de litigio la carga de la prueba recae sobre quien sostiene su validez.
- **Firma digital**: se basa en un certificado emitido por un certificador licenciado dentro de la infraestructura oficial de clave pública. Goza de presunción de autoría e integridad, equivalente a la firma ológrafa certificada, e invierte la carga de la prueba.

**Aplicación a nuestro trabajo**

- Los informes que genera la herramienta son documentos electrónicos sin firma. Deben presentarse como tales y nunca como documentos firmados digitalmente.
- La firma digital es una compuerta condicional: se incorpora solo si un documento necesita validez legal por sí mismo, y en ese caso exige un certificado licenciado y un esquema estándar (CMS/PAdES). Una firma casera no es aceptable.

---

## 2. Parámetros, marcos y normas

### 2.1 GHG Protocol — marco metodológico (ubicación y función)

**Qué es.** El Greenhouse Gas Protocol (WRI/WBCSD) es el marco metodológico internacional de referencia para cuantificar y reportar emisiones. No es una ley: es la base de cálculo que adoptan normas como ISO 14064-1 y esquemas de reporte. Por eso se ubica en este bloque y no en el de leyes.

**Límites organizacionales.** La organización define qué operaciones entran en el inventario: control operacional (100% de lo que opera), control financiero o participación accionaria.

**Límites operacionales: los tres alcances**

- **Alcance 1 (directas)**: combustión fija y móvil propia, emisiones fugitivas de refrigerantes y emisiones de proceso.
- **Alcance 2 (indirectas por energía adquirida)**: electricidad, vapor, calor o frío comprados. Admite doble reporte: según el promedio de la red (*location-based*) y según contratos (*market-based*).
- **Alcance 3 (cadena de valor)**: quince categorías; entre ellas, viajes de negocios (categoría 6) y traslados del personal (categoría 7).

**Fórmula operativa**

```
Emisiones (tCO2e) = Σ (dato de actividad × factor de emisión × GWP)
```

- **Dato de actividad**: magnitud medible con respaldo (km, litros, kWh, kg de refrigerante).
- **Factor de emisión**: emisión por unidad de actividad, por gas.
- **GWP**: potencial de calentamiento global relativo al CO2 en un horizonte de 100 años, según la versión del informe IPCC utilizada (AR5, AR6).

**Aplicación a nuestro trabajo.** La calculadora cubre movilidad de eventos: kilómetros recorridos por los participantes. Eso corresponde al Alcance 3, categoría 6. El GHG Protocol aporta la lógica de cálculo, la exigencia de declarar la versión de GWP y la necesidad de ser explícitos con los límites.

**Riesgos a controlar**

- Factores locales desactualizados o sin fuente; hay que versionarlos y declarar su procedencia.
- Doble contabilización entre alcances y categorías.
- Cambios de GWP entre versiones del IPCC: modifican resultados históricos, por lo que la versión debe ser configurable y auditable.
- Datos incompletos de Alcance 3: la incertidumbre debe declararse, nunca ocultarse.

### 2.2 IRAM-ISO 14064-1:2019

**Qué es.** Norma argentina (adopción de ISO 14064-1:2018) que especifica cómo una organización cuantifica y reporta sus emisiones y remociones: límites organizacionales y de reporte, categorías de emisión, cuantificación, conversión a CO2e con GWP declarado, año base, incertidumbre, calidad de datos y contenido del informe. La verificación de una declaración es ISO 14064-3, fuera del alcance de la herramienta.

**Aplicación a nuestro trabajo.** La herramienta no produce un inventario organizacional completo: entrega los insumos de una categoría (viajes). "Alineado" significa que esa parte está bien hecha: factor con procedencia estructurada (editor, referencia, año, geografía, gases, unidad, incertidumbre), conversión por gas con GWP declarado, clasificación por categoría, exclusiones informadas con conteo y una marca dura cuando se usan factores de prueba. Un factor *placeholder* nunca debe producir una cifra que parezca conforme.

**Entregable asociado.** `docs/iso-14064-1-methodology.md` con tabla requisito → evidencia y sección de limitaciones.

### 2.3 IRAM-ISO 14067:2019

**Qué es.** Norma argentina (adopción de ISO 14067:2018) para la huella de carbono de un producto o servicio. Se apoya en ISO 14040/14044 y exige unidad funcional o declarada, límite del sistema explícito, criterios de corte, calidad de datos, regla de asignación, GWP declarado y un informe de estudio.

**Aplicación a nuestro trabajo.** Permite expresar la huella de la movilidad de un evento por unidad declarada (por participante, por evento), siempre como huella parcial con las etapas fuera de límite listadas. Cuando un viaje es compartido, la regla de asignación debe ser explícita (por vehículo o por pasajero) y los totales deben reconciliar sin doble conteo. Reutiliza el esquema de factores y el GWP de la tarea 14064-1; no duplica el modelo.

**Entregable asociado.** `docs/iso-14067-methodology.md` y una exportación de la huella con unidad, límite, desglose, factores, GWP, calidad de datos, cortes, exclusiones, incertidumbre y limitaciones.

### 2.4 Seguridad: OWASP Top 10, OWASP ASVS e ISO/IEC 27001/27002

**Qué son.** Listas de buenas prácticas y controles de seguridad de la información. OWASP Top 10 agrupa los riesgos más comunes; ASVS ofrece requisitos verificables por nivel de garantía; ISO/IEC 27001 y 27002 aportan el catálogo de controles (acceso, criptografía, respaldo, registros, proveedores). No se busca certificación.

**Aplicación a nuestro trabajo.** La herramienta es un proceso por lotes que lee archivos, llama a servicios de mapas locales y escribe resultados que otras personas abren. El trabajo aplicable hoy es: validar toda entrada (filas malformadas fallan por fila, sin romper el lote), neutralizar inyección de fórmulas en celdas de CSV/XLSX, no guardar credenciales en el proyecto, no volcar datos personales en logs, borrar temporales en éxito y en fallo, y escanear dependencias. Autenticación y permisos quedan fuera de alcance hasta que exista una superficie de acceso, con el disparador documentado.

**Entregable asociado.** `docs/security-baseline.md` con modelo de amenazas, nivel ASVS por componente y checklist con evidencia.

### 2.5 ISO/IEC 25010 — modelo de calidad (solo documentación)

**Qué es.** Define un modelo de calidad de producto: idoneidad funcional, eficiencia de desempeño, compatibilidad, fiabilidad, seguridad, mantenibilidad y portabilidad.

**Aplicación a nuestro trabajo.** No agrega código, pruebas ni pasos de build. Sirve para nombrar las cualidades que ya se prometen y probamos, y para ordenar cada una en una tabla con su evidencia (prueba, comando, métrica o campo de salida) y su estado. Las brechas se registran como brechas, no se inventan.

**Entregable asociado.** `docs/iso-25010-quality-mapping.md`, que alimenta la matriz de cumplimiento.

---

## 3. Agregados

Capacidades opcionales que agregan valor legal o de confianza. No son requisitos actuales.

### 3.1 Firma y sello de PDF

- **Firma electrónica simple**: registro interno de quién generó el informe. Válida, pero discutible.
- **Firma digital en el PDF (PAdES, ETSI EN 319 142)**: firma criptográfica CMS/PKCS#7 incrustada en el documento. Da presunción legal y detecta cualquier modificación posterior. Requiere certificado licenciado.
- **Sello de hora (RFC 3161)**: prueba el momento en que el documento existía, y mantiene la validez cuando caduca el certificado.

**Límites**: la clave privada debe custodarse en un servicio de gestión de claves o módulo de hardware; firmar consume recursos y en volumen exige procesamiento asíncrono; cualquier modificación posterior del PDF (comprimir, marcar, unir páginas) rompe la firma.

### 3.2 Código QR de verificación

El sistema calcula la huella criptográfica (SHA-256) del PDF y genera un QR que apunta a una página pública de consulta. Permite verificar un informe impreso comparando los datos de pantalla con los del papel. Es un agregado intermedio útil; no reemplaza la firma digital legal.

### 3.3 Cuándo corresponde sumar la firma

Solo cuando un documento deba tener validez legal por sí mismo. Mientras los informes sean de trabajo interno o de consulta, alcanza con declararlos como documentos electrónicos sin firmar.

---

## 4. Tabla resumen

| Bloque | Elemento | Naturaleza | Exigencia | Entregable |
|---|---|---|---|---|
| Leyes | Ley 25.326 | Ley nacional | Obligatoria | `docs/legal-baseline-ar.md` |
| Leyes | Ley 25.506 | Ley nacional | Condicional (solo si se firma) | Etiqueta de documento sin firma |
| Parámetros | GHG Protocol | Marco metodológico | Base de cálculo | Metodología del motor |
| Parámetros | IRAM-ISO 14064-1 | Norma técnica | Alineación parcial (viajes) | `docs/iso-14064-1-methodology.md` |
| Parámetros | IRAM-ISO 14067 | Norma técnica | Alineación parcial (huella por unidad) | `docs/iso-14067-methodology.md` |
| Parámetros | OWASP / ISO 27001-27002 | Buenas prácticas | Aplicable sin certificación | `docs/security-baseline.md` |
| Parámetros | ISO/IEC 25010 | Modelo de calidad | Solo documentación | `docs/iso-25010-quality-mapping.md` |
| Agregados | Firma PAdES y sello de hora | Capacidad opcional | Cuando se exija validez legal | Pendiente |
| Agregados | QR de verificación | Capacidad opcional | Conveniencia | Pendiente |

---

## 5. Fuentes

- Épica *Estándares y normas (ISO/IRAM)*: https://github.com/zon-org/calculadora-motor/issues/50
- IRAM-ISO 14064-1: https://github.com/zon-org/calculadora-motor/issues/49
- IRAM-ISO 14067: https://github.com/zon-org/calculadora-motor/issues/51
- Seguridad (OWASP / ISO 27001): https://github.com/zon-org/calculadora-motor/issues/52
- Marco legal argentino: https://github.com/zon-org/calculadora-motor/issues/53
- ISO/IEC 25010: https://github.com/zon-org/calculadora-motor/issues/54
- Firma digital y sellado de PDF: [firma-digital.md](./firma-digital.md)
- GHG Protocol: [ghg-protocol.md](./ghg-protocol.md)
