# Asistente de Planificación de Rutas y Evaluación de Seguridad en Senderismo de Montaña

**Trabajo Práctico Integrador · Aprendizaje Automático · Universidad Nacional de Luján (2026)**  
**Estudiante:** Ignacio Juez  
**Informe completo en PDF:** [Ver Informe del Proyecto (`Informe.pdf`)]

---

## 1. Problema y datos

### Situación real y propósito
En travesías y salidas grupales de montaña, los coordinadores de grupos juveniles/scouts, guías de trekking y excursionistas deben decidir de forma rápida y fundamentada si las condiciones meteorológicas y de equipamiento habilitan continuar el ascenso o si resulta necesario reprogramar o evacuar hacia un punto seguro. 

Este prototipo surge a partir de una experiencia real vivida durante el fin de semana largo de octubre de 2026 al coordinar una salida de 22 integrantes de un grupo Scout al **Cerro Tres Picos** (Parque Provincial Ernesto Tornquist, Provincia de Buenos Aires), donde la consulta aislada de pronósticos generales y redes sociales locales resultó insuficiente para anticipar precipitaciones nocturnas que afectaron el campamento.

El sistema recibe como entrada variables climáticas observadas, estado del equipamiento/abastecimiento del grupo, horario y ubicación actual, y produce:
1. Un **veredicto lógico** sobre la habilitación del ascenso y la necesidad de activar un protocolo de escape.
2. La **ruta óptima de menor esfuerzo energético** hacia la cumbre o hacia el refugio/punto de escape más cercano.

### Datos reales y fuentes
El proyecto utiliza tres conjuntos de datos estructurados en formato CSV incluidos directamente en este repositorio para garantizar su reproducibilidad:

* **`nodos.csv`:** Contiene los 8 hitos principales del sendero hacia el Cerro Tres Picos (`N1` a `N8`), con sus coordenadas geográficas reales (latitud y longitud en grados decimales), elevación sobre el nivel del mar (`altitud_m`) y un indicador booleano (`es_escape`) que señala si el punto ofrece resguardo natural, agua potable o salida rápida.
  * *Fuente:* Cartografía topográfica abierta del Parque Provincial Ernesto Tornquist relevada a partir de [OpenStreetMap](https://www.openstreetmap.org) e [Instituto Geográfico Nacional (IGN)](https://www.ign.gob.ar) (consultados en noviembre de 2026).
* **`tramos.csv`:** Define las 16 aristas dirigidas que conectan los hitos del recorrido (incluyendo variantes técnicas y tramos de retorno en descenso), especificando distancia en metros, desnivel positivo acumulado (`desnivel_pos_m`) y dificultad del terreno (`baja`, `media`, `alta`).
* **`escenarios_clima.csv`:** Reúne 6 casos de prueba representativos (`E1` a `E6`) con mediciones de velocidad del viento ($\text{km/h}$), visibilidad ($\text{m}$), alerta de tormenta, disponibilidad de agua, equipo de abrigo y hora actual, incluyendo un escenario con datos sensoriales incompletos (`None`).
  * *Fuente:* Registros y umbrales meteorológicos del [Servicio Meteorológico Nacional (SMN)](https://www.smn.gob.ar) y protocolos públicos de seguridad de parques provinciales.

---

## 2. Enfoque e implementación

El sistema implementa una **arquitectura híbrida** en Python 3 que articula dos enfoques de Inteligencia Artificial:

1. **Agente Basado en Conocimiento (`SymPy` — Lógica Proposicional):**
   * Formaliza reglas de seguridad de montaña utilizando equivalencias  para inferir `ClimaSeguro`, `PreparacionOK` y `HabilitadoAscenso`, e implicaciones  para disparar `ActivarEscape` ante peligros climáticos (`VientoFuerte > 60 km/h`, `BajaVisibilidad < 300 m` o `Tormenta`).
   * Implementa consultas `TELL` / `ASK` mediante refutación (`satisfiable`), operando bajo el supuesto de mundo abierto para distinguir hechos demostrados (`VERDADERO`), refutados (`FALSO`) o indeterminados por falta de datos (`DESCONOCIDO`).

2. **Búsqueda Informada ($A^*$ frente a UCS y Greedy Best-First):**
   * El costo real de cada tramo $g(u,v)$ se modela mediante la **Regla de Naismith** ($5\text{ km/h}$ en llano + $1\text{ min}$ por cada $10\text{ m}$ de desnivel positivo), ponderada por un factor de dificultad del terreno ($1{,}0$, $1{,}15$ o $1{,}3$).
   * Para $A^*$ ($f(n) = g(n) + h(n)$), se utiliza como heurística $h(n)$ la distancia geodésica en línea recta (fórmula de Haversine) dividida por la velocidad máxima en llano ($83{,}33\text{ m/min}$). Al ignorar desnivel y terreno, $h(n)  h^*(n)$ resulta **admisible** y garantiza la optimalidad de la ruta encontrada.

