# SplitWithMe

Aplicación web para compartir gastos entre amigos. Práctica 3 del curso 25/26 de IPM: desarrollo de interfaces gráficas para aplicaciones web.

<p align="center">
  <img src="docs/screenshots/01-vista-principal.png" alt="Vista principal de SplitWithMe" width="900"/>
  <br/>
  <em>Vista principal — paneles de Gastos y Amigos con balances calculados al instante</em>
</p>

## ¿Qué hace esta aplicación?

**SplitWithMe** es una aplicación web para repartir gastos compartidos entre un grupo de amigos. Permite llevar el control de quién pagó cada gasto, quién participó y cuánto debe o le deben a cada persona.

### Funcionalidades principales

- **Gestión de gastos**: añadir, editar y eliminar gastos con título, importe, pagador y participantes.
- **Gestión de amigos**: añadir, editar y eliminar miembros del grupo.
- **Cálculo de balances**: muestra automáticamente el saldo de cada amigo (positivo si le deben dinero, negativo si debe, neutro si está equilibrado).
- **Pago de saldos**: registrar pagos parciales o totales de deudas pendientes.
- **Interfaz responsive**: diseño adaptado a móvil (navegación por pestañas) y escritorio (paneles simultáneos).
- **Accesibilidad (WAI-ARIA / WCAG 2.1)**: skip link, roles ARIA, focus trap en modales, anuncios para lectores de pantalla, navegación por teclado, etc.

## Capturas de pantalla

### Gestión de gastos

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/05-agregar-gasto.png" alt="Modal para agregar un gasto" width="100%"/>
      <br/>
      <sub><b>Agregar gasto</b> — título, importe, pagador y participantes</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/02-editar-gasto.png" alt="Modal para editar un gasto" width="100%"/>
      <br/>
      <sub><b>Editar gasto</b> — modificar datos de un gasto existente</sub>
    </td>
  </tr>
</table>

### Confirmaciones y validaciones

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/03-confirmar-eliminar-gasto.png" alt="Confirmación al eliminar un gasto" width="100%"/>
      <br/>
      <sub><b>Eliminar gasto</b> — confirmación antes de borrar</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/04-confirmar-eliminar-todos-gastos.png" alt="Confirmación al eliminar todos los gastos" width="100%"/>
      <br/>
      <sub><b>Eliminar todos</b> — aviso al vaciar la lista de gastos</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/06-bloqueo-eliminar-amigo.png" alt="Bloqueo al eliminar amigo con saldo" width="100%"/>
      <br/>
      <sub><b>Protección de saldos</b> — no se elimina un amigo con deuda pendiente</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/08-bloqueo-eliminar-todos-amigos.png" alt="Bloqueo al eliminar todos los amigos" width="100%"/>
      <br/>
      <sub><b>Validación grupal</b> — impide borrar amigos si hay saldos abiertos</sub>
    </td>
  </tr>
</table>

### Pagos de saldos

<p align="center">
  <img src="docs/screenshots/07-pagar-saldos.png" alt="Modal para pagar saldos pendientes" width="700"/>
  <br/>
  <em>Pagar saldos — selección de deudores y cantidad a abonar</em>
</p>

### Estructura del proyecto

```
SplitWithMe/
├── app/
│   ├── index.html   # Interfaz principal
│   ├── styles.css   # Estilos y diseño responsive
│   ├── script.js    # Lógica de la interfaz y gestión de datos
│   └── models.js    # Modelos y cliente HTTP para la API REST 
├── docs/
│   └── screenshots/ # Capturas de la interfaz
├── informe-pruebas-accesibilidad.md
└── README.md
```

La lógica de negocio en el cliente gestiona gastos y amigos en memoria a partir del HTML inicial. El fichero `models.js` incluye las clases `Amigo`, `Gasto` y `Main` para conectar con una API REST en `http://localhost:8000` cuando el backend esté disponible.

## Miembros del equipo

- da Costa Teixeira Veloso e Volta, Tiago : tiagovelosovolta : tiago.velosoevolta : analista
- Mastandrea, Agustin : agusmastanUDC : a.mastandrea : facilitador-administrador
- Valiño Gonzalez, Manuel : manuvalino : manuel.valino : curador-traductor

## Requisitos

- Un navegador web moderno (Chrome, Firefox, Edge, Safari).
- Python 3 (recomendado) o Node.js para servir los ficheros estáticos.
- *(Opcional, Tarea 2)* Servidor API REST en `http://localhost:8000` para persistencia en backend.

## Pasos para ejecutar la aplicación

### 1. Obtener el repositorio

**Clonar con Git:**

```bash
git clone https://github.com/<tu-usuario>/SplitWithMe.git
cd SplitWithMe
```

**O descargar como ZIP** desde GitHub (`Code` → `Download ZIP`), descomprimir la carpeta y entrar en ella:

```bash
cd SplitWithMe
```

### 2. Iniciar un servidor HTTP local

La aplicación debe servirse por HTTP (no abrir `index.html` directamente con `file://`).

**Opción A — Python 3:**

```bash
cd app
python -m http.server 5500
```

En Windows, si `python` no está en el PATH, usa el launcher:

```bash
cd app
py -m http.server 5500
```

**Opción B — Node.js (npx):**

```bash
cd app
npx --yes serve -l 5500
```

> Si el puerto está ocupado o da error de permisos, prueba con otro (por ejemplo `8080`, `3000` o `8888`).

### 3. Abrir la aplicación en el navegador

Visita:

```
http://localhost:5500
```

Deberías ver la pantalla de **SplitWithMe** con los paneles de Gastos y Amigos y datos de ejemplo precargados.

### 4. *(Opcional)* Conectar con la API REST

Si dispones del servidor backend de la práctica (puerto 8000), arráncalo por separado. El fichero `models.js` está preparado para consumir los endpoints `/friends/` y `/expenses/`.

## Uso básico

1. **Gastos**: pulsa `+` para añadir un gasto; indica título, importe, quién pagó y quién participa.
2. **Amigos**: cambia al panel Amigos (pestaña inferior en móvil) y gestiona los miembros del grupo.
3. **Balances**: cada amigo muestra su saldo calculado según los gastos registrados.
4. **Pagar saldo**: en el panel Amigos, usa el botón `$` o **Pagar saldo** para registrar pagos de deudas.

## Documentación adicional

- [Informe de pruebas de accesibilidad](informe-pruebas-accesibilidad.md): pruebas exploratorias WAI-ARIA y WCAG 2.1.

## Problemas conocidos

Al conectar con el backend (API REST en el puerto 8000), algunas operaciones de **gestión de gastos** no funcionan del todo bien: crear, editar o eliminar gastos puede devolver errores o dejar saldos desincronizados. La interfaz y la lógica en cliente (`script.js`) sí operan con normalidad sin backend.
