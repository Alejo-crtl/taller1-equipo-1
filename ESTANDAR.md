# Estándar de codificación - Equipo 1

Lenguaje(s) del proyecto formativo: JavaScript (ES2023) sobre Node.js con Express para el backend, JavaScript + HTML5 + CSS3 para el frontend, y SQL sobre PostgreSQL 16 como gestor de base de datos relacional. La comunicación entre capas se hace por API REST con JSON.

## 1. Nombrado

### General

- Identificadores en español, sin tildes, ñ ni espacios (solo `[A-Za-z0-9_]`): `cantidad`, `productoId`, `movimiento_inventario`. Los términos técnicos sin traducción (`id`, `url`, `json`, `token`) se mantienen tal cual.
- Nombres descriptivos y pronunciables; se descartan abreviaturas propias (`prod`, `mov_inv`) salvo las de uso universal (`id`, `url`, `db`).
- Se nombra por intención, no por tipo ni por posición: `productos`, no `listaProductos2`, `arrayAux` ni `datoTemporal`.
- Sin prefijos húngaros (`strNombre`, `intCantidad`) ni sufijos de versión (`nuevo`, `v2`, `final`, `copia`); el historial lo guarda Git.
- Booleanos con prefijo de pregunta, en singular: `esActivo`, `hayStock`, `puedeEditar`, `estaVencido`.
- Colecciones en plural: `productos`, `movimientos`; los contadores llevan `total` o `cantidad` delante (`totalProductos`).
- Un nombre, un concepto: si la base de datos llama `producto` a la entidad, el código no la llama `articulo` ni `item`.
- Prohibidos los nombres de una sola letra salvo índices de bucle (`i`, `j`) y el parámetro de un callback trivial.

### JavaScript

- camelCase para variables, parámetros y funciones: `productoId`, `listarProductos`, `manejarErrores`.
- PascalCase para clases, errores propios y constructores: `ErrorValidacion`, `ProductoRepositorio`.
- UPPER_SNAKE_CASE para constantes de configuración y valores fijos: `MAX_INTENTOS`, `ESTADOS_VALIDOS`; una constante de un solo uso puede quedarse en camelCase local.
- Las funciones llevan verbo en infinitivo que diga qué hacen y qué devuelven: `listarProductos`, `obtenerProducto`, `crearProducto`, `validarEntrada`; los middlewares y manejadores de Express empiezan por `manejar` (`manejarErrores`).
- Verbos de acceso a datos según el resultado: `listar` (varios), `obtener` (uno), `buscar` (filtrado); no se antepone `get`, `set` ni `fetch`.
- Archivos en kebab-case con sufijo de responsabilidad separado por punto: `productos.rutas.js`, `productos.controlador.js`, `productos.modelo.js`, `productos.validacion.js`.
- Carpetas en minúscula y plural: `rutas/`, `controladores/`, `modelos/`, `validaciones/`; las de infraestructura van en singular (`config/`, `middlewares/`).
- Variables de entorno en UPPER_SNAKE_CASE: `PORT`, `DATABASE_URL`, `JWT_SECRET`; nunca con el prefijo del proyecto dentro del `.env`.
- Rutas de la API: sustantivos en plural, minúscula y guiones si son compuestos, identificadores como `:id`: `/api/productos`, `/api/movimientos-inventario`, `/api/productos/:id`. Sin verbos, sin extensiones y sin guion bajo.
- Claves de objetos y del JSON en camelCase; la respuesta conserva la estructura acordada `{ ok, data, message }` y `data` usa el nombre de la entidad (`producto`, `movimientos`).

### SQL

- Tablas en singular, minúscula y snake_case: `producto`, `movimiento_inventario`; los nombres en plural se reservan a vistas y reportes.
- Columnas en snake_case y en singular: `nombre`, `cantidad`, `precio_unitario`.
- PK siempre `id` con `BIGSERIAL`; FK con la tabla destino en singular + `_id`: `producto_id`, `usuario_id`.
- Booleanos sin prefijo `es_`: `activo`, `anulado`; fechas de auditoría con sufijo `_en` (`creado_en`, `actualizado_en`) y fechas de negocio con `_fecha` (`fecha_movimiento`).
- Restricciones con prefijo por tipo y nombre de la tabla: `pk_producto`, `fk_movimiento_inventario_producto_id`, `ck_movimiento_inventario_cantidad`, `uq_producto_codigo`.
- Índices `idx_<tabla>_<columnas>`, vistas `v_<nombre>`, funciones `fn_<verbo>_<entidad>`, triggers `trg_<tabla>_<evento>` y secuencias `seq_<tabla>`.
- Tablas de relación: los dos nombres en singular unidos por guion bajo y en orden alfabético (`producto_bodega`).
- Los campos llegan a JavaScript en snake_case y se exponen en camelCase (`precio_unitario` → `precioUnitario`); la traducción se hace en el modelo, nunca en las rutas.

### HTML y CSS

- Clases e ids en kebab-case y minúscula: `.login-card`, `#form-producto`.
- Clases por bloque y elemento (BEM ligero): `.login-card`, `.login-card__campo`, `.login-card__campo--error`; los estados llevan prefijo `es-` (`es-oculto`, `es-invalido`).
- Las clases describen el componente o su función, nunca su apariencia: `boton-primario`, no `boton-azul` ni `.grande`.
- Variables CSS en kebab-case con prefijo del grupo: `--color-primario`, `--panel`, `--espacio-md`.
- Archivos en minúscula y kebab-case con el nombre de la pantalla o del componente: `login.html`, `login.css`, `inventario-tabla.css`.
- Formularios con `label for` y `id` coincidentes (`<label for="correo">` + `id="correo"`); el `name` repite en camelCase la clave JSON que espera la API (`precioUnitario`).
- Un solo `id` por página y solo cuando se necesita (`for`, anclas o JS); para estilos se usa clase.

## 2. Formato

### General 

- Codificación UTF-8 y saltos de línea LF; cada archivo termina en una línea vacía.
- Indentación de 2 espacios en JavaScript, HTML y CSS; 4 espacios en SQL (como el DDL actual).
- Longitud máxima de línea: 100 caracteres en JS/CSS, 120 en SQL.
- Sin espacios al final de línea; sin líneas en blanco consecutivas.
- Comentarios solo donde aportan: reglas de negocio, decisiones de diseño o bloques SQL. No se comenta cada línea (lo exige el SRS, ERNF de mantenibilidad).

### JavaScript

- Punto y coma obligatorio al final de sentencia; comillas simples; template literals para interpolación.
- const por defecto, let solo si la variable se reasigna; nunca var.
- Comparación estricta (=== / !==); prohibido ==.
- async/await en lugar de callbacks o promesas encadenadas; todo controlador async con try/catch que delegue en manejarErrores.
- Un archivo por responsabilidad: ruta, controlador, modelo y validación separados. Nada de lógica SQL dentro de las rutas.
- Imports con ES Modules (import/export) y orden: dependencias externas, módulos internos, constantes.
- Variables de entorno en .env (nunca credenciales en el repositorio); acceso centralizado en config/env.js.
- Respuestas de la API con estructura uniforme: { ok, data, message } y códigos HTTP correctos (200, 201, 400, 401, 403, 404, 409, 500).

### SQL

- Palabras reservadas en MAYÚSCULA y un elemento por línea:
CREATE TABLE movimiento_inventario (
    id            BIGSERIAL PRIMARY KEY,
    tipo          VARCHAR(20) NOT NULL
                  CHECK (tipo IN ('ENTRADA','SALIDA','AJUSTE')),
    cantidad      INTEGER NOT NULL CHECK (cantidad <> 0),
    producto_id   INTEGER NOT NULL REFERENCES producto(id)
);
- Nombres de tablas y columnas en minúscula; no se usan comillas dobles ni identificadores con mayúsculas.
- Cada script envuelto en BEGIN; ... COMMIT;, con encabezado de bloque -- ==== y comentario que cite la regla o el requisito de origen (-- Regla ERF4.5).
- Restricciones con nombre explícito en código nuevo (fk_, ck_, uq_) para poder referenciarlas al modificarlas.
- Tipos definidos: SERIAL/BIGSERIAL para PK, NUMERIC(12,2) para dinero, TIMESTAMPTZ para fechas-hora.

### HTML y CSS

- HTML5 semántico (header, nav, main, section, table), etiquetas y atributos en minúscula, atributos entre comillas dobles y lang="es".
- Formularios con label asociado y required; toda imagen con alt; botones con type explícito.
- CSS con una declaración por línea y llave de apertura en la misma línea:
.login-card {
  width: 360px;
  background: var(--panel);
}
- Se usan las variables de :root en lugar de valores repetidos; hexadecimal en mayúscula (#E3A22E).
- Nada de estilos en línea en el HTML; el JS no escribe CSS.
- Diseño responsivo con media queries al final del bloque correspondiente, manteniendo el enfoque de escritorio a móvil ya usado en el prototipo.

### Verificación antes de cada entrega

- npm run lint sin errores (ESLint + Prettier con: singleQuote: true, semi: true, printWidth: 100, tabWidth: 2).
- El backend arranca y responde en /api/health; las rutas nuevas se prueban con al menos un caso exitoso y uno de error.
- El SQL se ejecuta completo sobre una base limpia sin errores.
- README.md actualizado con propósito, tecnologías, instalación, estructura de carpetas y variables de entorno.

## 3. Comentarios y documentación
## Idea clave

> Comenta el **porqué**, no el **qué**.  
> El código debe explicarse solo; los comentarios aclaran decisiones.

## Cuándo comentar

**Sí comenta:**
- Decisiones raras o no obvias.
- Soluciones temporales (`// HACK: ...`).
- Restricciones importantes.
- Reglas de negocio complejas.

**No comentes:**
- Código obvio: `i++ // suma 1`.
- Código comentado: mejor bórralo, queda en Git.
- Comentarios desactualizados.
- Código mal nombrado: primero refactoriza.

## Documentar funciones

Documenta funciones públicas con:
- Qué hace.
- Parámetros.
- Qué devuelve.
- Errores que lanza.
- Un ejemplo.

Ejemplo JavaScript:

```javascript
/**
 * Calcula el precio total con impuestos y descuento.
 * @param {number} precio - Precio base.
 * @param {number} impuesto - Impuesto en decimal (0.08 = 8%).
 * @returns {number} Precio final.
 */
function calcularTotal(precio, impuesto) {
  return precio * (1 + impuesto);
}
```

Ejemplo Python:

```python
def calcular_total(precio, impuesto):
    """Calcula el precio total con impuestos.

    Args:
        precio (float): Precio base.
        impuesto (float): Impuesto en decimal.

    Returns:
        float: Precio final.
    """
    return precio * (1 + impuesto)
```

## README mínimo

Todo proyecto debe tener un `README.md` con:

1. **Qué es:** nombre y descripción breve.
2. **Para qué sirve:** problema que resuelve.
3. **Cómo se instala:** comandos.
4. **Cómo se usa:** ejemplo básico.
5. **Cómo contribuir:** pasos para fork y Pull Request.

Plantilla corta:

```markdown
# Nombre del Proyecto

Descripción breve del proyecto.

## Instalación

```bash
git clone https://github.com/usuario/proyecto.git
cd proyecto
npm install
```

## Uso

```bash
npm start
```

## Pruebas

```bash
npm test
```

## Licencia

MIT

## 4. Estructura de carpetas
(pendiente)

## 5. Git: ramas, commits y pull requests

### Nombres de ramas
Se usa formato `tipo/descripcion-corta` en minúsculas y separado por guiones:
 `main`: rama principal estable (protegida, no se hacen commits directos).
 `feat/nombre-funcionalidad`: nuevas funcionalidades.
 `fix/nombre-error`: corrección de errores.
 `docs/nombre-cambio`: cambios en documentación.
 `chore/nombre-tarea`: configuraciones y mantenimiento.

### Formato de commits
Se sigue el estándar **Conventional Commits** en español, en tiempo presente y sin punto final:
 `feat:` nueva funcionalidad ej. `feat: agrega login de usuarios`
 `fix:` corrección de un error ej. `fix: corrige validación de correo`
 `docs:` documentación ej. `docs: actualiza sección de Git en estándar`
 `style:` formato o indentación sin cambiar lógica
 `refactor:` mejora de código sin cambiar comportamiento
 `chore:` tareas de configuración ej. `chore: agrega archivo .editorconfig`

### Reglas de Pull Requests (PR)
 Todo cambio hacia `main` debe realizarse mediante un Pull Request desde una rama dedicada.
 El título debe ser claro y seguir el formato de commits.
 Si el PR resuelve un issue, debe incluir `Closes #N` en la descripción.
 Requiere al menos 1 revisión y aprobación de otro integrante del equipo antes de hacer merge.
 No se aceptan PR con conflictos pendientes.