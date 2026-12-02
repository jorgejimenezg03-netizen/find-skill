# INTEGRATIONS — Auditoría y arquitectura operativa
_Auditoría: 2026-12-01. Solo hechos verificados. Lo que no pude verificar está marcado._

## 1. Estado real de mis accesos hoy
| Plataforma | ¿Tengo acceso? | Detalle |
|---|---|---|
| RestOrTrain | ❌ | Sin conector instalado. Su sitio está bloqueado por la red de mi entorno; usé solo resultados de búsqueda. |
| Garmin Connect | ❌ | Sin conector. Garmin no ofrece API personal (solo un programa para empresas). |
| Zwift | ❌ | Sin API pública para individuos. Las sesiones se entregan por archivo .zwo o por integraciones de partners. |
| Intervals.icu | ✅ desde 2026-12-01 (athlete i825517, lectura y escritura por API) | Tiene **API REST abierta** (API key u OAuth) para leer y escribir actividades, wellness y workouts. |
| Apple Health | ❌ | Sin conector. |
| Conectores MCP en tu cuenta de Claude | Ninguno de deporte instalado | En el directorio existen "Strava" (solo lectura) y "athletedata" (Garmin, Apple Health y otros; envía workouts al reloj; proveedor externo). |
| ironman.com | ❌ | No se puede obtener desde mi entorno → los datos de Cozumel son de fuentes secundarias. |

**Conclusión:** hoy no puedo leer tu historial ni escribir en ningún calendario. Todo lo de la semana 1 va por archivo (.zwo) y entrada manual.

## 2. Lo que se sabe de RestOrTrain (fuentes: sus páginas indexadas, Zwift Forums y the5krunner)
- Fuentes de datos: Garmin, Intervals.icu, Wahoo, Hammerhead, COROS, Zwift, Rouvy y Apple Health. Strava **ya no** funciona como fuente.
- Zwift: se vincula desde *Data Sync* en RestOrTrain. Envía los workouts planificados a Zwift y recibe las actividades.
- Readiness: usa sueño, HRV y FC en reposo **si están disponibles**, junto con la carga. Calcula carga, FTP y fatiga sin IA.
- **Riesgo:** su IA "construye cada workout por ti". Si lo dejamos libre, genera un segundo plan.
- No verificado: si permite desactivar la generación de planes, si acepta workouts importados de terceros y si tiene API pública o MCP.

## 3. Arquitectura recomendada (un solo plan maestro)
```
Fénix 3 HR ──► Garmin Connect ──► Intervals.icu ◄──► Zwift (workouts de bici ↓, actividades ↑)
                                   ▲      │
     IRON PERFORMANCE (API key) ───┘      └──► RestOrTrain (lectura: readiness y segunda opinión)
     Plan maestro = archivos de este repo → calendario de Intervals.icu
```
**Decisión:** Intervals.icu es el **hub y el calendario maestro**. Motivos: API abierta y documentada (la única vía por la que puedo leer y escribir de verdad), integración directa con Zwift y Garmin, cálculo de CTL/ATL/TSB, desacoplamiento, eficiencia y wellness manual. Además es gratuito en su nivel básico.
**RestOrTrain:** se conecta como **consumidor** (Garmin o Intervals.icu como fuente) para su lectura diaria de rest/train. **No vincules su entrega de workouts a Zwift** (evita workouts duplicados) y no aceptes los planes que proponga. Su recomendación diaria entra como **un dato más** de mi semáforo, no como decisión.
**Límite del Fénix 3 HR:** no proporciona HRV, por lo que la readiness de RestOrTrain se apoyará en FC en reposo, sueño básico y carga. Lo tomo en cuenta al interpretarla.

## 4. Estado (2026-12-01): cuenta creada, API funcionando, semana 1 en el calendario. Garmin (actividades, bienestar, subida de workouts) y Zwift (actividades y workouts) **vinculados el 2026-12-02**. Historial: 0 actividades → falta la importación retroactiva desde Garmin. Bici en interior: grabar solo en Zwift para evitar duplicados.

## 4b. Qué necesito que hagas (estrictamente necesario, en este orden)
1. **Crear una cuenta en Intervals.icu** → conectar **Garmin Connect** (importa tu historial y las actividades nuevas) y **Zwift** (envío de workouts y retorno de actividades). Para qué: historial, CTL/ATL/TSB y entrega automática de sesiones.
2. **Generar tu API key** en Intervals.icu (Settings → Developer Settings) y anotar tu **Athlete ID**. **No pegues la key en el chat.** Cuando me digas que la tienes, te muestro un formulario seguro de este entorno para guardarla y te pido permiso para permitir el host `intervals.icu`. Con eso podré: leer actividades y wellness, y escribir las sesiones en tu calendario.
3. **RestOrTrain:** fuente = Garmin (o Intervals.icu). Comprueba en la app si se puede **desactivar la creación automática de planes** o dejarla solo en modo consulta, y dime qué ves.
4. **Banda pectoral** (ver ATHLETE_PROFILE).
5. Opcional, después: wellness diario en Intervals.icu (FC en reposo, sueño, peso, fatiga, campo personalizado para el tobillo) → elimina el check-in manual.

## 5. Mientras tanto (semana 1)
- Bici: importa los .zwo en Zwift. En Windows/Mac: `Documentos/Zwift/Workouts/<tu ID de Zwift>/`. Aparecen en "Custom Workouts".
- Natación y gimnasio: este repo (WEEKLY_PLAN.md) + registro en Garmin (Fénix 3: modo natación en piscina, 25 m).
- Datos: me envías el check-in diario (README.md) y las exportaciones .fit o capturas.

## 6. Automatización
- Seguimiento semanal: con Intervals.icu conectado, puedo dejar una **tarea programada los domingos** que lea tu semana y genere el reporte. No la creo hasta tener acceso a los datos; sin ellos, un reporte automático sería vacío.
- No prometo ejecución en segundo plano fuera de lo que este entorno permite.
