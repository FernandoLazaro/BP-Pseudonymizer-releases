<img src="logo.png" alt="Logo de BP-Pseudonymizer" width="96" align="right">

# BP-Pseudonymizer

Aplicación de escritorio para **macOS** y **Windows 11** que **anonimiza y desanonimiza** documentos Word (`.docx`) y Markdown (`.md`).

Los datos sensibles (nombres, direcciones, NIF/CIF, correos, teléfonos, referencias catastrales, códigos de proyecto…) se sustituyen por códigos como `[CLI-NOM-001]`. Un **diccionario privado** guardado en tu equipo permite después devolver el documento a su estado original.

Uso típico: preparar memorias, informes o contratos para compartirlos (o pasarlos por una IA) sin exponer datos personales, y recuperar los datos reales al final. **Todo se hace en tu equipo:** la app no envía nada a internet.

![Ventana principal](capturas/1-ventana-principal.png)

---

## ⬇️ Descarga

### **[Descargar la última versión](../../releases/latest)**

En la página de la versión, abajo, en **Assets**, elige el archivo de tu sistema:

| Sistema | Archivo |
|---|---|
| 🪟 Windows 11 | `BP-Pseudonymizer-<versión>-Windows.zip` |
| 🍎 macOS 11 o posterior | `BP-Pseudonymizer-<versión>-macOS.zip` |

---

## Instalación en Windows 11

No necesitas instalar nada más.

1. Descomprime el `.zip` en la carpeta donde vayas a trabajar, por ejemplo `Documentos\BP-Pseudonymizer`.
2. Doble clic en **`BP-Pseudonymizer.exe`**.
3. Si aparece «Windows protegió su PC» (SmartScreen): **Más información → Ejecutar de todas formas**. Solo pasa la primera vez, porque la app no tiene firma digital.

## Instalación en Mac

1. Instala **Python 3** desde [python.org/downloads/macos](https://www.python.org/downloads/macos/). Solo hace falta una vez.
2. Descomprime el `.zip` y mueve **BP-Pseudonymizer.app** a una carpeta de trabajo, por ejemplo `Documentos/BP-Pseudonymizer/`. Si la pones en **Aplicaciones**, los datos se guardan en `~/Library/Application Support/BP-Pseudonymizer`.
3. La primera vez macOS la bloqueará, porque la app no está firmada por Apple:
   - Haz **clic derecho → Abrir → Abrir**.
   - En macOS 15 o posterior: intenta abrirla una vez, ve a **Ajustes del Sistema → Privacidad y seguridad**, baja hasta el aviso de BP-Pseudonymizer y pulsa **«Abrir igualmente»**.

## Actualizar

Descarga la versión nueva y sustituye solo la app (`BP-Pseudonymizer.exe` o `BP-Pseudonymizer.app`). Las carpetas `Datos` y `Privado` no se tocan.

---

## Cómo se usa

### 1. Elegir documento y sentido

En la ventana principal elige:
- **Anonimizar**: original → códigos.
- **Desanonimizar**: códigos → original (usa el diccionario privado).

Elige el documento, el formato de salida en **Guardar como** y pulsa **Analizar documento**.

### 2. Revisar lo detectado

![Revisión de datos detectados](capturas/2-revision.png)

Cada fila es un posible dato sensible, con su tipo, la confianza de la detección y el contexto donde aparece:

- ✓ se anonimiza · ? pendiente de decidir · — se deja igual. Doble clic alterna entre estados.
- Al seleccionar una fila puedes:
  - **Cambiar texto**: recortar o corregir lo detectado.
  - Elegir el **código**: escribe para filtrar, por ejemplo «NOM» o «CLI».
  - Elegir el **valor**: un número nuevo, o vincularlo a un valor ya codificado. Por ejemplo, «J. Pérez» puede ser la misma persona que `[CLI-NOM-001]`.
- **Añadir término manual…** añade algo que no se haya detectado.

### 3. Generar

**Generar documento anonimizado…** crea `NOMBRE_ANON.docx` (o `.md`) y muestra un informe. Si algún valor sigue apareciendo en el documento, el informe lo avisa en rojo.

Para volver al original, abre el `_ANON` con **Desanonimizar**. Se genera `NOMBRE_DESANON`.

### Catálogo de códigos

![Catálogo de códigos](capturas/3-catalogo.png)

Los códigos se organizan en grupos (PROYECTO, SOLAR, EDIFICIO, CONTACTO, CLIENTE, EMPRESA…). Puedes añadir grupos y códigos desde **Catálogo de códigos…** o desde la propia revisión.

- Forma: **3 letras + guion + tramo(s)**, por ejemplo `CLI-NOM` o `SOL-REF_CAT`.
- En el documento cada valor lleva un número: `[CLI-NOM-001]`, `[CLI-NOM-002]`…
- Los sufijos `:M` (MAYÚSCULAS), `:m` (minúsculas) y `:C` (inicial mayúscula) permiten recuperar el texto exactamente igual.

### Formato de salida

| Conversión | Qué se conserva |
|---|---|
| Mismo formato que el original | Todo: el resultado es exacto |
| Word → Markdown | Títulos, párrafos, listas, tablas, negrita, cursiva y enlaces |
| Markdown → Word | Documento A4 con estilos básicos |

En Word se tratan el cuerpo, las tablas, los encabezados, los pies, las notas, los comentarios, los cuadros de texto, el control de cambios, los hipervínculos y las propiedades del documento. **No** se anonimiza el contenido de imágenes ni de objetos incrustados (la app avisa).

---

## Dónde se guardan los datos

| Carpeta (junto a la app) | Contenido | ¿Se comparte? |
|---|---|---|
| `Datos/catalogo.json` | Grupos y códigos | Sí, si quieres |
| `Privado/diccionario.json` | Valor real ↔ código | **NUNCA** |
| `Privado/copias/` | Últimas 30 copias del diccionario | No |

Mac y Windows usan el mismo formato: para tener el mismo diccionario en los dos, copia las carpetas `Datos` y `Privado` de uno a otro con la app cerrada.

---

Autor: Fernando Lázaro · Historial de cambios en [Releases](../../releases).
