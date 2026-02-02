# Estructura de un Backend con express

La siguiente arquitectura sigue el principio de **Separación de Responsabilidades**, facilitando que el código sea escalable, fácil de testear y de mantener.

## 📁 Desglose de Carpetas

### 1. `config/` (Configuración global)

**Función:**
Centraliza la configuración de la aplicación, variables de entorno y conexiones a servicios externos.

**Responsabilidad:**
Configurar bases de datos, servicios de mensajería, almacenamiento en la nube o estrategias de autenticación.

---

### 2. `routes/` (Capa de enrutamiento)

**Función:**  
Define los puntos de entrada (endpoints) de la API y asocia cada ruta con un método HTTP (`GET`, `POST`, `PUT`, `DELETE`).

**Responsabilidad:**  
No contiene lógica de negocio.  
Únicamente delega la petición al controlador correspondiente.

---

### 3. `controllers/` (Capa de control)

**Función:**  
Gestiona el flujo de la petición (`req`) y la respuesta (`res`).

**Responsabilidad:**

- Extrae datos desde `req.params`, `req.query` o `req.body`.
- Llama a los servicios.
- Decide el código de estado HTTP a devolver (`200`, `201`, `400`, `404`, etc.).

---

### 4. `services/` (Capa de lógica de negocio)

**Función:**  
Contiene la lógica principal de la aplicación y las interacciones con la base de datos o APIs externas.

**Responsabilidad:**

- Es el núcleo de la aplicación.
- No depende de Express.
- No debe manejar objetos `req` ni `res`.

---

### 5. `models/` (Capa de datos)

**Función:**  
Define la estructura de los datos  
(esquemas de Mongoose o tablas en SQL).

**Responsabilidad:**

- Definir campos y tipos de datos.
- Aplicar restricciones y validaciones a nivel de base de datos.

---

### 6. `middlewares/` (Capa de intercepción)

**Función:**  
Funciones que se ejecutan antes de que la petición llegue al controlador.

**Responsabilidad:**

- Autenticación y autorización.
- Validación de datos.
- Manejo de errores.
- Registro de logs.

---

### 7. `utils/` o `helpers/` (Herramientas)

**Función:**  
Funciones reutilizables que realizan tareas técnicas específicas.

**Responsabilidad:**

- Encriptación.
- Formateo de fechas.
- Generación de respuestas estándar.
- Cualquier lógica reutilizable que no dependa de Express.

---

## 🛠️ Ejemplo de flujo de código

A continuación, se muestra cómo se conecta cada capa para una petición de "Obtener usuario".

### 1. Configuración (`src/config/db.js`)

```js
const mongoose = require("mongoose")
require("dotenv").config()

const dbConnection = async () => {
  try {
    await mongoose.connect(process.env.MONGO_URI)
    console.log("Conectado a la base de datos")
  } catch (error) {
    console.error("Error en la conexión:", error.message)
    process.exit(1) // Detiene la app si la DB falla
  }
}

module.exports = dbConnection
```

**Uso en el punto de entrada (`src/app.js`)**

```js
const express = require("express")
const dbConnection = require("./config/db.js")
const app = express()

// Conectamos a la base de datos llamando a la configuración
dbConnection()

app.use(express.json())
// ... resto de middlewares, rutas y servidor.
```

### 2. Ruta (`routes/userRoutes.js`)

```js
const express = require("express")
const router = express.Router()
const userController = require("../controllers/userController.js")
const auth = require("../middlewares/auth.js")

// El middleware auth se ejecuta antes del controlador
router.get("/:id", auth, userController.getUser)

module.exports = router
```

### 3. Controlador (`controllers/userController.js`)

```js
const userService = require("../services/userService.js")

const getUser = async (req, res) => {
  try {
    const { id } = req.params
    const user = await userService.getUserById(id)

    if (!user) {
      return res.status(404).json({ message: "Usuario no encontrado" })
    }

    res.status(200).json(user)
  } catch (error) {
    res.status(500).json({ error: error.message })
  }
}

module.exports = { getUser }
```

### 4. Servicio (`services/userService.js`)

```js
const User = require("../models/User.js")

const getUserById = async (id) => {
  return await User.findById(id)
}

module.exports = { getUserById }
```

## 📁 Árbol de directorios

```plaintext
/proyecto
├── src/
│   ├── app.js             # Punto de entrada y servidor
│   ├── config/            # Conexiones a DB, variables de entorno, etc.
│   ├── routes/            # Definición de endpoints
│   ├── controllers/       # Gestión de Req/Res
│   ├── services/          # Lógica de negocio
│   ├── models/            # Esquemas de datos
│   ├── middlewares/       # Validaciones y seguridad
│   └── utils/             # Funciones auxiliares
├── .env                   # Variables secretas (no se sube a GitHub)
├── .gitignore             # Archivos excluidos
└── package.json           # Dependencias
```
