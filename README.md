# 📞 Sistema de Gestión de Llamadas Comerciales (MongoDB)

## 📌 Descripción

Este proyecto implementa una base de datos NoSQL orientada a documentos utilizando MongoDB para la gestión de llamadas comerciales. El sistema permite registrar interacciones entre agentes, productos y clientes (stakeholders), facilitando el análisis del desempeño comercial.

---

## 🎯 Objetivo

Diseñar e implementar una base de datos que permita almacenar, consultar y analizar llamadas comerciales, integrando en un solo documento la información relevante del proceso de ventas.

---

## 🗄️ Tipo de Base de Datos

* **Modelo:** NoSQL
* **Tecnología:** MongoDB
* **Estructura:** Documentos JSON
* **Enfoque:** Modelo embebido (Embedded Documents)

---

## 🧱 Estructura de la Base de Datos

La colección principal es:

```
llamadas
```

Cada documento contiene:

* Información de la llamada
* Datos del agente
* Información del producto
* Datos del stakeholder (cliente)

### 📄 Ejemplo de documento

```json
{
  "id_llamada": "L1",
  "duracion": 300,
  "estado_final": "exitosa",
  "empresa": "TechCall S.A",
  "agente": {
    "id_agente": "A1",
    "nombre": "Comercial 1",
    "telefono": 111111111,
    "empresa": "TechCall S.A"
  },
  "producto": {
    "id_sku": "P1",
    "nombre": "Software CRM",
    "precio": 500,
    "fabricante": "HubSpot"
  },
  "stakeholder": {
    "id_interesado": "S1",
    "tipo": "Cliente",
    "nombre": "Pedro",
    "telefono": 3101111111,
    "empresa": "Empresa Cliente A"
  }
}
```

---

## 📊 Funcionalidades

* Registro de llamadas comerciales
* Identificación de agentes
* Gestión de productos
* Registro de clientes (stakeholders)
* Seguimiento de estados de llamadas:

  * exitosa
  * rechazada
  * sin_respuesta
* Análisis básico de desempeño

---

## 🔗 Relaciones del Modelo

Aunque es una base NoSQL, se identifican relaciones conceptuales:

* **Agente → Llamadas** (1:N)
* **Producto → Llamadas** (1:N)
* **Stakeholder → Llamadas** (1:N)
* **Agente → Producto** (1:1) *(regla de negocio)*

---

## ⚙️ Inserción de Datos

```js
db.llamadas.insertMany([...])
```

Incluye 5 registros de llamadas comerciales con diferentes estados y actores.

---

## 🔎 Consultas Básicas

```js
// Obtener todas las llamadas
db.llamadas.find()

// Llamadas exitosas
db.llamadas.find({ estado_final: "exitosa" })

// Llamadas por agente
db.llamadas.find({ "agente.id_agente": "A1" })

// Llamadas con duración mayor a 200
db.llamadas.find({ duracion: { $gt: 200 } })
```

---

## ⚖️ Consideraciones del Modelo

### ✔ Ventajas

* Consultas rápidas
* Estructura simple
* Fácil implementación

### ❗ Desventajas

* Redundancia de datos
* Posible dificultad en actualizaciones masivas

---

## 🧠 Enfoque Empresarial

El modelo está diseñado para entornos donde:

* Predominan las consultas sobre actualizaciones
* Se requiere acceso rápido a la información
* Cada llamada representa un evento independiente

---



## 👨‍💻 Autor

Gherson Camilo Acosta
Ingeniería Informática

---

## 📄 Licencia

Este proyecto es de uso académico y demostrativo.
