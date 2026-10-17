# Investigación – Unidad I  
## Introducción a los Sistemas Operativos

**Asignatura:** Sistemas Operativos  

El objetivo de esta unidad es entender qué son los sistemas operativos, cómo fueron evolucionando con el tiempo, cómo están organizados por dentro y cuáles son los tipos más importantes que existen.

---

## 1. Historia de los Sistemas Operativos

Los sistemas operativos no siempre existieron. Fueron apareciendo poco a poco según las computadoras iban mejorando.

| Generación | Años | Qué pasaba |
|------------|------|------------|
| 1ª | 1945-1955 | No había sistema operativo. Había que programar todo a mano, con cables y tarjetas perforadas. |
| 2ª | 1955-1965 | Aparecen los sistemas por lotes. Se juntaban varios trabajos y se procesaban uno detrás de otro. |
| 3ª | 1965-1980 | Nace la multiprogramación y el tiempo compartido. Varias personas podían usar la computadora al mismo tiempo. Aquí nace **UNIX**. |
| 4ª | 1980-1990 | Llegan las computadoras personales y las pantallas con ventanas (Windows y Macintosh). |
| Actual | 1990 hasta hoy | Linux, Windows moderno, Android, iOS, la nube y los contenedores. |

**Cosas importantes que hay que recordar:**

- **UNIX** salió en 1969 y fue un gran cambio. De él salieron después Linux, macOS y Android.
- **Linux** apareció en 1991 gracias a Linus Torvalds. Hoy se usa en casi todos los servidores del mundo y también en celulares.

---

## 2. Estructura de un Sistema Operativo

El sistema operativo es como el intermediario entre el hardware (la parte física) y los programas que nosotros usamos.

Se puede ver más o menos así:

### Las partes principales:

- **Kernel:** Es lo más importante. Controla el procesador, la memoria, los archivos y los dispositivos.
- **Shell:** Es la forma en que hablamos con el sistema. Puede ser escribiendo comandos o usando ventanas.
- **Llamadas al sistema:** Son las peticiones que hacen los programas al kernel para que les dé permisos o recursos.

---

## 3. Interfaces de comandos (CLI)

Son las pantallas negras donde se escriben comandos. Aunque parecen antiguas, se usan mucho todavía, sobre todo para administrar servidores.

| Interfaz | Dónde se usa | Cómo es |
|----------|--------------|---------|
| **cmd** | Windows | La más vieja y sencilla |
| **bash** | Linux y macOS | La más usada en servidores. Es bastante poderosa |
| **PowerShell** | Windows | Más moderna. Trabaja de forma distinta a las otras |

Hoy en día mucha gente usa **Windows Terminal**, que permite tener las tres juntas en una sola ventana.

---

## 4. Variables de entorno

Son como “notitas” que el sistema guarda para que los programas sepan información importante. Por ejemplo, dónde buscar los programas o cuál es la carpeta del usuario.

Algunas de las más comunes son:

| Variable | Para qué sirve |
|----------|----------------|
| `PATH` | Le dice al sistema dónde buscar los programas |
| `HOME` o `USERPROFILE` | Es la carpeta personal del usuario |
| `TEMP` | Carpeta donde se guardan archivos temporales |
| `USER` | El nombre del usuario que está usando la computadora |

---

## 5. Tipos de Sistemas Operativos

| Tipo | Explicación sencilla |
|------|----------------------|
| Por lotes | Procesa varios trabajos uno detrás de otro sin que el usuario intervenga |
| Multitarea | Puede tener varios programas abiertos al mismo tiempo |
| Tiempo compartido | Varias personas pueden usar el sistema al mismo tiempo |
| Tiempo real | Responde en tiempos muy exactos (se usa en aviones, fábricas, etc.) |
| Distribuidos | Varias computadoras trabajan juntas como si fueran una sola |
| En la nube | Los recursos están en internet (AWS, Azure, Google Cloud…) |
| Móviles / Embebidos | Están hechos para celulares o dispositivos pequeños (Android, iOS) |

---

## ¿Para qué sirve esta unidad?

Sirve de base para todo lo que viene después:
- Aprender a usar la línea de comandos
- Entender cómo el sistema maneja los recursos (Unidad II)
- Empezar a trabajar con herramientas de la nube (Unidad III)

---

## Fuentes

- Silberschatz – *Operating System Concepts*
- Tanenbaum – *Modern Operating Systems*
- Documentación oficial de Linux, Windows y PowerShell
