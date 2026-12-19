# Wheel Wise

Prototipo web que recomienda motocicletas según el presupuesto y el estilo que elige el usuario, con un asistente conversacional para resolver dudas. Es la versión más completa del trabajo.

| | |
|---|---|
| Trabajo de grado | Prototipo web de un sistema de recomendación de compras de motocicletas |
| Autor | Robinson López Sanclemente |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2024 |
| Repositorios del trabajo | [C39-wheel-wise--](https://github.com/cardel-trabajos-de-grado/C39-wheel-wise--): prototipo final y versión más completa, con cliente y servidor (este repositorio)<br>[C39-wheel-whise-db-util-master](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise-db-util-master): extracción y carga del catálogo de motocicletas<br>[C39-wheelwiseDemo-backend](https://github.com/cardel-trabajos-de-grado/C39-wheelwiseDemo-backend): demostración inicial del backend<br>[C39-wheelwise](https://github.com/cardel-trabajos-de-grado/C39-wheelwise): primer frontend<br>[C39-wheel-whise](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise): variante del primer frontend, con redirección tras el ingreso<br>[C39-wheel-whise-back](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise-back): plantilla de backend sin desarrollar<br>[C39-wheel-whise-](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise-): interfaz alterna en Remix |
| Repositorio original | https://github.com/RobinsonJr017/wheel-wise-- |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C39-wheelwise-web/ |

## De qué trata

El documento del trabajo (julio de 2024) parte de que muchas personas en Colombia compran una motocicleta que no se ajusta a sus necesidades, en un mercado con gran variedad de marcas y modelos.

Su objetivo general es "desarrollar un prototipo de un sistema de recomendación para la compra de motocicletas de acuerdo con las necesidades del usuario". El trabajo reunió un catálogo de motocicletas, estudió con una encuesta qué valoran los compradores y construyó la aplicación de este repositorio.

## Cómo funciona

1. El usuario se registra o ingresa con Supabase.
2. Responde dos preguntas: el rango de precio, entre 4 y 120 millones de pesos, y el estilo. Los estilos son Adventure, Deportivas, Todo terreno, Urbanas y trabajo, y Auto y semiautomáticas.
3. La aplicación consulta la tabla `motos` de Supabase y muestra hasta seis resultados, del más barato al más caro, con marca, precio, costo de los papeles, modelo, cilindraje y torque.
4. El navegador guarda cada recomendación y la muestra en la página de la cuenta.
5. El usuario conversa con el asistente sobre las motocicletas recomendadas.

El servidor expone dos rutas:

| Ruta | Función |
|---|---|
| `POST /api/recommendations` | Guarda en memoria, durante una hora, las motocicletas recomendadas a cada cliente |
| `POST /api/chat` | Envía la conversación a un modelo GPT-3.5 de OpenAI, que pide esas recomendaciones con la función `getRecommendations` |

## Tecnologías

El cliente usa React 18, TypeScript, Vite y Mantine. El servidor usa Hono sobre Bun, con las bibliotecas de OpenAI y Keyv. Supabase aporta la autenticación y la base de datos.

## Estructura del repositorio

```text
frontend/src/views/      inicio, ingreso, cuenta y salida
frontend/src/components/ encabezado, pie y mensajes del chat
frontend/public/         fotos de las motocicletas, nombradas por identificador
backend/src/index.ts     servidor y conexión con OpenAI
backend/webdist/         cliente compilado que sirve el backend
backend/backend.zip      copia comprimida
```

## Cómo ejecutarlo

Los pasos salen del código y de los manifiestos; no se volvieron a probar. Hacen falta Bun, una clave de OpenAI y un proyecto de Supabase con la tabla `motos` cargada.

Con la variable `OPENAI_API_KEY` en `backend/.env`:

```bash
cd backend
bun install
bun run dev
```

El servidor queda en <http://localhost:3000> y entrega también el cliente compilado. Para trabajar sobre el cliente, en otra terminal:

```bash
cd frontend
bun install
bun run dev
```

La conexión con Supabase se define en `frontend/src/main.tsx`.

El documento registra una versión publicada en <https://wheelwise.relicware.co/>. Su vigencia está sin confirmar.

## Resultados

El documento del trabajo (julio de 2024, capítulo 7) reporta pruebas de usabilidad con 51 usuarios familiarizados con las motocicletas. Estas son las respuestas en los niveles 4 y 5 de una escala de 5:

| Aspecto | Respuestas 4 y 5 |
|---|---|
| Presentación de la aplicación | 84,3 % |
| Información del asistente | 92,1 % |
| Satisfacción general | 92,2 % |

Sobre la relevancia de las recomendaciones, el documento da una valoración "de más del 49 %" entre dos preguntas.

También reporta dos pruebas de carga hechas con Loadster, ambas sin errores:

| Prueba | Usuarios concurrentes | Solicitudes | Respuesta promedio | Percentil 90 |
|---|---|---|---|---|
| Aplicación web, durante 5 minutos | 39 | 35.548 | 0,396 s | 0,628 s |
| API de recomendación | 60 | 14.459 | 0,040 s | 0,060 s |

## Limitaciones

- El documento describe un motor de reglas de asociación. En este código la recomendación es un filtro por estilo y rango de precio.
- Las instrucciones que limitan al asistente a hablar de motocicletas están escritas en el servidor, pero el código no las envía al modelo.
- El cliente llama a `localhost:3000`, una dirección fija que hay que cambiar para publicarlo.
- Las recomendaciones del servidor se pierden al reiniciarlo.
- El repositorio no incluye pruebas automatizadas ni los archivos de las pruebas de carga.

## Licencia

El repositorio no declara licencia.
