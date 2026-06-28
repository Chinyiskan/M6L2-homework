# 🛠️ Home Challenge — Tu Primera API Propia

En clase construiste GoalAPI siguiendo una estructura que ya estaba lista.
Esta noche el reto es diferente: **construyes todo tú, desde cero, del tema que quieras.**

No hay scaffold. No hay TODOs. Solo tú, Express y lo que aprendiste hoy.

---

## La misión

Crea una API con **al menos 2 endpoints** sobre el tema que más te guste.
Videojuegos, anime, música, películas, comida, lo que sea — tú decides.

Tu API debe tener:

| Requisito | Descripción |
|-----------|-------------|
| `GET /tuRecurso` | Devuelve todos los elementos del array |
| `POST /tuRecurso` | Recibe un elemento nuevo y lo agrega al array |
| Array con mínimo 3 objetos | Los datos iniciales de tu API |
| `test.http` con ambas pruebas | Una petición GET y una petición POST |

---

## Por dónde empezar

No arranques escribiendo código — primero piensa en papel o en un comentario:

**1. ¿Cuál es mi recurso?**
Un recurso es la cosa que tu API maneja. Personajes, canciones, jugadores, recetas — elige uno.

**2. ¿Cómo se llama cada objeto?**
Define qué propiedades tiene cada elemento de tu array.
Ejemplo si eliges canciones: `{ id, titulo, artista, duracion }`

**3. ¿Cuál es la URL base?**
Si tu recurso es `canciones`, tu URL base es `/canciones`.

Una vez tengas eso claro, el código fluye solo.

---

## Estructura esperada del proyecto

```
mi-api/
├── server.js
├── routes/
│   └── tuRecurso.js
├── data/
│   └── datos.js
├── test.http
└── package.json
```

---

## Checklist antes de entregar

- [ ] El servidor arranca con `pnpm dev` sin errores
- [ ] `GET /tuRecurso` devuelve el array completo en JSON
- [ ] `POST /tuRecurso` agrega el elemento nuevo y responde con `status 201`
- [ ] El POST en `test.http` tiene `Content-Type: application/json` y el cuerpo correcto
- [ ] Probaste ambos endpoints con Rest Client y funcionan

---

## Consejo de Nexus

> 💡 **"Si en algún punto no recuerdas cómo se hace algo, abre `routes/goles.js` de la clase — no para copiar, sino para recordar el patrón. La diferencia entre copiar y consultar es que cuando consultas, entiendes qué estás escribiendo y por qué. Ese entendimiento es exactamente lo que esta tarea mide."** — Nexus

