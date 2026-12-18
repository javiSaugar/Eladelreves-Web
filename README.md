# Eladelreves-Web

Web oficial de **Ela del Revés** para gestionar las inscripciones y seguir en directo un **torneo de fútbol** y un **concurso de cocina**.

> Este repositorio contiene la **parte Web**. La **App móvil** (para jueces) es un proyecto aparte y se describe abajo como referencia.

---

## 🌐 Parte Web

### 1. Portada (Index)
- Cabecera con el **logo de Ela del Revés**.
- Presentación del evento y accesos a **Iniciar sesión** / **Crear cuenta**.
- Sección pública de resultados, visible sin iniciar sesión:
  - ⚽ **Cuadro del torneo** de fútbol (eliminatorias / fases).
  - 🏆 **Clasificaciones** del torneo de fútbol.
  - 🍳 **Clasificación del concurso de cocina** (puntuación de los platos).

### 2. Login / Crear cuenta
- **Login**: email y contraseña.
- **Registro**: nombre, apellidos, email, teléfono y contraseña.
- Tras iniciar sesión, el usuario accede a su área de inscripciones.

### 3. Inscripciones (usuario registrado)
El usuario puede inscribirse en una o en las dos actividades:

| Actividad | Datos que debe añadir |
|---|---|
| ⚽ **Torneo de fútbol** | Nombre del equipo, capitán y lista de jugadores |
| 🍳 **Concurso de cocina** | Nombre del plato que va a presentar (y una breve descripción / ingredientes) |

### 4. Flujo general
```
Portada (logo + clasificaciones + cuadro)
   └── Login / Crear cuenta
          └── Área de usuario
                 ├── Inscribirse al torneo de fútbol  → añadir equipo
                 └── Inscribirse al concurso de cocina → indicar plato
```

---

## 🛠️ Tecnología y cómo ejecutarlo

- **ASP.NET Core Razor Pages** sobre **.NET 10**.
- Proyecto: `Web-Ela-del-revrd/Web-Ela-del-revrd.slnx`.

Con Visual Studio: abre el `.slnx` y pulsa ▶️.

Desde terminal:

```
dotnet run --project Web-Ela-del-revrd/Web-Ela-del-revrd
```

> Las carpetas `bin/`, `obj/` y `.vs/` están en el `.gitignore`: no las subas.

---

## 📱 App móvil (para jueces) — proyecto aparte

App pensada para los **jueces / organización**, con dos secciones:

- ⚽ **Partidos**: gestionar los partidos del torneo (horarios, resultados y avance en el cuadro).
- 🍳 **Platos**: puntuar los platos del concurso de cocina.

Los resultados y notas que se registran en la app se reflejan en las **clasificaciones y el cuadro del torneo** del Index de la Web.

---

## 🌿 Ramas

- **DEV**: rama de desarrollo. Crea tu rama **a partir de DEV** y haz la PR **a DEV**.
- **PRO**: rama de producción. Solo se sube desde DEV tras revisar conflictos.

---

## ✍️ Convención de commits y PR

Todo commit o PR debe empezar con uno (o varios) de estos símbolos:

| Símbolo | Significado | Ejemplo |
|---|---|---|
| `+` | Código añadido / nueva funcionalidad | `+ Añadido formulario de registro` |
| `-` | Eliminación de código innecesario | `- Eliminados estilos sin usar del index` |
| `*` | Corrección de errores | `* Corregido error al inscribir equipo` |

Si un commit hace varias cosas, se pueden combinar:

```
+ Añadida tabla de clasificación
* Corregido orden de los equipos
- Eliminado código duplicado del login
```
