# Costo de Distribucion Electrica con Drones y GPS
**Curvas de nivel, integral de linea y multiplicadores de Lagrange (Corredor Atlautla–Tepetlixpa, Edo. de Mex.)**

Proyecto final desarrollado para la materia de **Calculo de Varias Variables** en la **Universidad Politecnica de Atlautla (UPA)**, carrera de Ingenieria en Tecnologias de la Informacion.

* **Alumno:** Jose Alfredo Guzman Mejia
* **Docente:** Javier Garcia Lara
* **Grupo:** 142
* **Fecha:** 05/12/2026

---

## Descripcion del proyecto
Este repositorio contiene la investigacion formal y el simulador interactivo para evaluar el costo energetico y economico de inspeccionar infraestructura electrica con un dron guiado por GPS sobre un terreno con desnivel. 

Para modelar el reliebe se utilizo un recorte real del **Continuo de Elevaciones Mexicano 3.0 (CEM 3.0) del INEGI** (resolucion de 15 m, cotas entre 2,307 y 2,362 m s. n. m.) y se consulto la API de **OpenStreetMap** para verificar postes y torres en la zona. Como enel recorte consultado OSM reporto 0 etiquetas electricas (`power=pole` / `power=tower`), se establecieron puntos de control hipoteticos A y B para comparar tres trayectorias:
1. **Ruta directa ($a = 0.00\text{ m}$):** Costo de **$2,300.96 MXN** y consumo de **48.82 Wh**.
2. **Ruta optima con Multiplicadores de Lagrange ($a = -92.04\text{ m}$):** Reduce el costo a **$2,143.58 MXN** (ahorro del 6.8%) ajustandose exactamente al limite de bateria ($B_{\max} = 49.20\text{ Wh}$) con un multiplicador local $\lambda \approx 180.2\text{ MXN/Wh}$.
3. **Ruta de menor costo sin limite ($a = -172.60\text{ m}$):** Baja a **$2,082.62 MXN**, pero consume **50.13 Wh** y rebasa la bateria disponible, por lo que no es factible.

---

## Contenido del repositorio
* `index.html` — Simulador web interactivo con mapa topografico, curvas de nivel cada 5 m, campo vectorial $-\nabla C$, graficas sincronizadas y animacion de vuelo. **Al darle clic a cada marcador del mapa se abre su ficha tecnica con el enlace directo a la pagina oficial del dato abierto.**
* `Costo_Distribucion_Drones_GPS.docx` — Documento cientifico completo con el planteamiento matematico, metodologia numerica, validaciones y referencias en formato APA.
* `app-debug.apk` — Aplicacion empaquetada para Android lista para instalarce y probar el simulador desde el celular.

---

## Como ejecutar el simulador
1. **En linea (GitHub Pages):** Abre directamente el enlace publicado en la seccion *Deployments* / *About* de este repositorio desde cualquier navegador web o celular.
2. **En Android (APK):** Descarga el archivo `.apk` incluido en este repo, instalalo en tu telefono (permitiendo origenes desconocidos) y toca cualquiera de los marcadores en el mapa para consultar las fuentes oficiales de INEGI, OpenStreetMap, CFE y el DOF.
3. **En local:** Descarga el archivo `index.html` y abrelo con doble clic en Chrome, Edge o Brave (no requiere servidor ni instalacion de librerias externas).

---

## Fuentes de datos abiertos consultadas
* **INEGI (CEM 3.0):** [Continuo de Elevaciones Mexicano](https://www.inegi.org.mx/app/geo2/elevacionesmex/) (Licencia de libre uso INEGI).
* **OpenStreetMap:** [Mapa del corredor Atlautla–Tepetlixpa](https://www.openstreetmap.org/#map=15/19.0250/-98.7850) (Licencia ODbL).
* **CFE / Datos Abiertos:** [Catalogo de datos abiertos CFE](https://datos.gob.mx/busca/dataset?query=CFE%20distribuci%C3%B3n) y especificaciones de distribucion de media tension (13.2 kV / 23 kV).
* **Normatividad (DOF):** NOM-009-STPS-2011 (seguridad en trabajos en altura) y NOM-107-SCT3-2019 (operacion de drones/RPAS).

> *Nota academica: Los parametros monetarios y los puntos de control de la trayectoria son valores ilustrativos de simulacion para la materia de Calculo de Varias Variables y no representan tarifas oficiales de CFE ni un plan de vuelo autorizado.*
