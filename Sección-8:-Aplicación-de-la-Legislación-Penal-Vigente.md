# ⚖️ Sección 8. Aplicación de la Legislación Penal Vigente

En este apartado se expone y analiza un caso práctico para demostrar la operatividad del marco jurídico penal mexicano frente a conductas delictivas de carácter informático que impactan el patrimonio corporativo y la seguridad de los datos institucionales.

---

## 📋 1. Presentación del Caso de Estudio (Hipotético)

> **Incidente:** Un ex-administrador de sistemas de un centro deportivo y de salud de la localidad fue despedido debido a reestructuraciones internas. En represalia, y utilizando una cuenta de respaldo con privilegios elevados ("backdoor") que él mismo había configurado previamente y que el equipo de TI olvidó depurar, ingresó de forma remota a los servidores principales de la organización durante la madrugada.
> 
> Una vez dentro, ejecutó un script automatizado que modificó los registros de la base de datos de producción en PostgreSQL, corrompió las copias de seguridad locales y procedió a exfiltrar (descargar) un archivo con los expedientes médicos, datos personales y de facturación de más de 1,500 socios activos de la empresa. Al día siguiente, la organización descubrió el paro del sistema y recibió un correo anónimo exigiendo una compensación económica a cambio de no publicar la base de datos en foros de la *Dark Web*.

---

## 🔍 2. Identificación del Delito (Tipificación)

De acuerdo con la doctrina penal y la técnica informática, en este incidente concurren de forma consecutiva (concurso real de delitos) las siguientes figuras delictivas digitales:
1. **Acceso Ilícito a Sistemas e Infraestructura:** Ingreso no autorizado a un entorno informático restringido vulnerando los perímetros de autenticación mediante el uso de una cuenta oculta.
2. **Sabotaje Informático / Modificación de Datos:** Alteración dolosa de registros lógicos en una base de datos y destrucción intencional de respaldos informáticos para interrumpir la continuidad operativa de la organización.
3. **Exfiltración Ilegal de Datos y Extorsión:** Sustracción de activos de información confidencial combinada con la coacción económica (chantaje) bajo la amenaza de difundir los datos.

---

## 🇲🇽 3. Sustento Legal en la Legislación Mexicana

La conducta desplegada por el atacante se encuadra de manera perfecta en los siguientes ordenamientos jurídicos del país:

### A) Código Penal Federal (CPF)
*   **Artículo 211 Bis 1:** Sanciona a quien sin autorización modifique, destruya o provoque pérdida de información contenida en sistemas o equipos de informática protegidos por algún mecanismo de seguridad.
*   **Artículo 211 Bis 2:** Estipula agravantes específicas y penas de prisión al responsable si el acceso no autorizado resulta en la pérdida o alteración de la información de sistemas comerciales o de particulares.
*   **Artículo 390 (Extorsión):** Aplica de manera directa al configurarse la exigencia de un lucro económico ilegítimo bajo la amenaza de causar un daño patrimonial o moral (en este caso, la exposición pública de los datos exfiltrados).

### B) Ley Federal de Protección de Datos Personales en Posesión de los Particulares (LFPDPPP)
*   **Artículo 67:** Establece sanciones de prisión a quien, autorizado para tratar datos personales, provoque con dolo una vulneración de seguridad en las bases de datos bajo su custodia con ánimo de lucro o afectación directa.

---

## 📉 4. Determinación de las Posibles Sanciones

Haciendo un cómputo de la legislación penal aplicable, el imputado enfrentaría las siguientes consecuencias jurídicas en territorio nacional:

| Ordenamiento / Delito | Conducta Específica | Sanción Estimada |
| :--- | :--- | :--- |
| **CPF Art. 211 Bis 1 y 2** | Hackeo y alteración de la base de datos PostgreSQL. | **De 6 meses a 4 años de prisión** y de 100 a 600 días de multa. |
| **CPF Art. 390** | Extorsión económica por correo para no filtrar la información. | **De 2 a 8 años de prisión** y de 40 a 160 días de multa. |
| **LFPDPPP Art. 67** | Sustracción ilegal de datos personales de salud y facturación aprovechando el puesto previo. | **De 3 meses a 3 años de prisión** (al tratarse de datos sensibles, la pena se puede duplicar). |

> ⚖️ **Cómputo Total Estimado:** Al aplicarse las reglas del concurso de delitos en la legislación mexicana, el agresor podría enfrentar una pena acumulada que oscila entre los **4 y los 15 años de prisión efectiva**, además del pago correspondiente a la reparación del daño financiero causado por el paro operativo.

---

## 🌐 5. Análisis de Consecuencias Sociales y Legales

### Consecuencias Sociales
*   **Pérdida de la Confianza Ciudadana:** La filtración de datos de salud y financieros genera un estado de vulnerabilidad y ansiedad en los usuarios, quienes ven comprometida su esfera más íntima (historiales médicos, hábitos y tarjetas de crédito).
*   **Cultura de Impunidad vs. Denuncia:** Casos resueltos con éxito por la Policía Cibernética y el Ministerio Público sientan un precedente positivo, incentivando a las empresas a formalizar denuncias en lugar de negociar en secreto con los ciberdelincuentes.

### Consecuencias Legales para la Organización (Víctima)
*   **Responsabilidad Civil:** Los socios afectados pueden emprender demandas colectivas por daños y perjuicios derivados de la negligencia en la custodia de su información personal.
*   **Sanciones Administrativas por el INAI:** Independientemente de la captura del delincuente, la empresa puede ser sujeta a auditorías e imponerse una multa millonaria bajo la LFPDPPP por no haber revocado oportunamente los accesos del ex-empleado y carecer de políticas robustas de control de identidades (IAM).

---
🛟 *Puedes regresar a la página principal haciendo clic en:* **[[Home]]**