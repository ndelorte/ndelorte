# Nicolás Delorte

Estudiante de Ingeniería en Sistemas en la UTN FRBA (en 2027 curso materias de 3.º y 4.º año) y dueño de un club de tenis en Quilmes. Desarrollo el software con el que funciona el club: la web, los torneos y el sistema de turnos y cobros.

**Busco mi primer trabajo en sistemas:** un puesto trainee o junior de tiempo completo, o una pasantía, en desarrollo web, datos o IA. Remoto y con horario flexible para cursar.

[LinkedIn](https://www.linkedin.com/in/nicolas-delorte-72aa28228/) · [delorte85@gmail.com](mailto:delorte85@gmail.com)

## En producción

### [Web y torneos de Parque Tenis Club](https://github.com/ndelorte/parque-tenis-club-liga-invierno)
En producción: [parquetenisclub.com.ar](https://www.parquetenisclub.com.ar). Fixture, resultados, posiciones y ranking, que antes circulaban por grupos de WhatsApp. La organización carga los datos desde un panel.
`Next.js` `React` `TypeScript` `Supabase` `Vitest`

### [Organizador de turnos](https://github.com/ndelorte/turnos-club-tenis)
El sistema interno del club: turnos, clases, torneos, cobros y caja. Reemplaza una planilla de Google Sheets e impide reservar dos veces la misma cancha, aunque dos personas lo intenten a la vez.
`Next.js` `TypeScript` `PostgreSQL` `Prisma` `Playwright`

## Trabajo en equipo

### [DonaTrack](https://github.com/tsorren/DonaTrack-TP-DDS)
Trabajo práctico de Diseño de Sistemas, en un equipo de 9: gestión de donaciones con microservicios. Trabajé sobre todo en el servicio de Donaciones, donde implementé la API GraphQL, y participé en Logística y en la interfaz web.
`Java 21` `Spring Boot` `RabbitMQ` `PostgreSQL` `GraphQL`

## IA y datos

### [Agente para los días de lluvia](https://github.com/ndelorte/agente-lluvia)
Se le avisa que va a llover y propone cómo reprogramar los turnos de un club, con los mensajes ya redactados. El cálculo lo hace el código y una persona aprueba. Datos ficticios. De 28 avisos de prueba escritos con IA, unas reglas simples resolvieron 19 y el modelo, los otros 9.
`TypeScript` `Claude Agent SDK` `MCP` `Vitest`

### [Asistente del reglamento](https://github.com/ndelorte/asistente-reglamento)
Contesta sobre el reglamento de una liga de tenis citando el artículo, y el código comprueba que la cita exista. Lo evalué con 40 preguntas escritas con IA y separadas de las de ajuste: usar el texto entero dio menos errores que un RAG básico.
`Python` `Claude` `BM25` `pytest`

### [Servidor MCP para un club de tenis](https://github.com/ndelorte/mcp-club)
Permite que un asistente de IA consulte turnos, canchas libres, liga y ranking. Son seis herramientas de solo lectura, con datos ficticios.
`TypeScript` `MCP` `Zod` `Vitest`

### [Ocupación de canchas](https://github.com/ndelorte/ocupacion-canchas)
Un año de turnos sintéticos analizado en SQL: qué horarios quedan vacíos, cuánta plata se podría recuperar y cuándo conviene un descuento. Muestra el método, no un hallazgo.
`SQL` `DuckDB` `Python`

### [Ranking Elo](https://github.com/ndelorte/ranking-elo-circuito)
¿El Elo predice mejor que el ranking por puntos? En 358 partidos del circuito acertó el 70,9 % contra el 66,1 %: un indicio, no una prueba firme. El porcentaje de victorias, más simple, acertó el 71,8 %.
`Python` `pandas` `pytest`

## App de iPhone

### [RallyScope](https://github.com/ndelorte/RallyScope)
App de iPhone para llevar el marcador y las estadísticas de un partido de tenis, sin conexión. El partido se guarda como una lista de puntos y todo lo demás se calcula, así que deshacer o corregir un punto no rompe nada.
`Swift` `SwiftUI` `SwiftData`

## Cómo trabajo

Programo con asistencia de IA (Claude Code). En los README de mis proyectos propios lo aclaro, y cuento las decisiones técnicas y qué aprendí. En DonaTrack también trabajamos con asistencia de IA.

---

**In English:** Information Systems Engineering student at UTN FRBA, Argentina (taking 3rd- and 4th-year courses in 2027), and tennis club owner. I build the software my club runs on. Looking for a full-time trainee or junior role, or an internship, in web development, data or AI. Remote, with flexible hours around classes.
