# English Tutor · Units 1–5

Plataforma personal de estudio de inglés C1, nivel 11. HTML, CSS y JavaScript, con la dirección visual académica moderna: blanco, azul tinta y celeste.

## Unidades disponibles

El selector superior cambia entre Origins (unidad 1), Opinions (unidad 2), Places (unidad 3), Justice (unidad 4) y Secrets (unidad 5). Se puede enlazar directamente con `?unit=2#guide` y `?unit=3#practice`.

- Unidad 2: 6 bloques, 67 preguntas, 25 fichas, ensayo discursivo, speaking y PDF.
- Unidad 3: 6 bloques, 63 preguntas, 30 fichas, guía de viaje, propuesta documental, speaking y PDF.
- Unidad 4: 6 bloques, 64 preguntas, 30 fichas, un ensayo de problema y solución, un artículo corto, speaking y dos PDF.
- Unidad 5: 6 bloques, 68 preguntas, 36 fichas, una narración, una guía de rincones, speaking y dos PDF.
- Cada unidad tiene teoría en inglés, ayudas ES, recursos completos y plan de estudio.
- El progreso y los borradores se guardan por unidad. La unidad 1 conserva la clave original. Las copias exportadas identifican la unidad y la importación comprueba que coincida.
- `dist/courses.js` contiene los materiales nuevos y `qa-units.cjs` verifica sus claves, rutas, recursos y separación del progreso.

Los materiales proceden de `level-11/unit-02/` y `level-11/unit-03/` del proyecto de estudio. Los ejercicios interactivos son originales y adaptados. Las grabaciones y vídeos oficiales no están alojados. La cobertura exacta y los guiones disponibles se documentan en Biblioteca.

## Contenido de Origins

- Guía de Origins: ocho lecciones y 33 secciones en inglés, con definiciones en inglés y ayudas en español bajo botones ES.
- 156 ejercicios: selección de 3/4 opciones, completar palabras y tiempos verbales, frases y conversaciones, arrastrar a huecos, ordenar, corregir errores y clasificar.
- Feedback por espacio y reloj opcional de 45/90/180 segundos, con pausa y opción de quitar el tiempo.
- Alternativa al arrastre con pulsaciones o teclado; fichas de teoría legibles en móvil.
- 70 fichas de vocabulario con significado, ejemplo y síntesis de voz opcional.
- Repaso de errores, taller de escritura y speaking, plan semanal y material PDF.
- Progreso y borradores en localStorage; exportación/importación del progreso.

## Desarrollo local

Requiere Node.js para las comprobaciones y Python 3 para el servidor local. No hay dependencias de npm que instalar.

```sh
npm run dev
```

Abre http://localhost:4173. Para comprobar la app:

```sh
npm test
npm run build
```

El build valida JavaScript y ejecuta las comprobaciones. Los archivos publicables ya están en `dist/`.

## Desplegar en Vercel

1. Importa `DevelTwist/english-tutor` en Vercel.
2. Usa la rama `main` y deja **Root Directory** en la raíz del repositorio (`./`).
3. Elige **Framework Preset: Other** si Vercel pide una selección.
4. `vercel.json` configura **Build Command: npm run build**, omite la instalación de dependencias y establece **Output Directory: dist**.
5. No se necesitan variables de entorno, base de datos ni servicios externos.

La navegación usa fragmentos (`/#home`, `/#guide/continuous`), por lo que no necesita reglas de reescritura. Solo se publica `dist/`; la documentación y los archivos de pruebas quedan fuera de los archivos servidos.

La autenticación de ChatGPT de la versión alojada en Sites pertenece a aquel hosting. Esta versión estática no incluye autenticación propia. El progreso se conserva por origen del navegador; para moverlo al nuevo dominio, exporta el JSON desde Mi repaso e impórtalo allí.

## Estructura

```text
dist/               App y recursos publicables
dist/theory.js      Teoría en inglés y ayudas opcionales en español
qa.cjs              Verificaciones de contenido, ejercicios, tiempo y progreso
vercel.json         Configuración de despliegue
BRIEF-VISUAL.md     Dirección y tokens visuales
QA.md               Registro de comprobaciones
```

## Fuentes y límites

Contenido derivado de las guías y prácticas de la unidad 1 disponibles en el proyecto de estudio. Los audios y vídeos oficiales no están incluidos; las tareas que dependen de ellos están señaladas. La revisión de escritura usa reglas locales y es orientativa, no una evaluación completa por IA.

Manrope se aloja localmente. Su licencia está en `dist/FONT-LICENSE.txt`. La licencia original del repositorio se conserva en `LICENSE`.
