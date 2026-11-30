# Flutter: fundamentos, instalación y widgets

**Materia:** Tópicos Selectos de Tecnologías Web y Móvil
**Alumno:** José Antonio Medina Ayala
**Fecha:** 29 de noviembre de 2026

---

## 1. Instalación

Pasos que seguí en Windows:

1. Descargué el SDK de Flutter y agregué `flutter\bin` al `PATH`.
2. Verifiqué que `git` estuviera en el `PATH`.
3. Ejecuté `flutter doctor` para revisar el entorno.
4. Creé el proyecto y lo ejecuté en Chrome:

```bash
flutter create entregas_app
cd entregas_app
flutter run -d chrome
```

Abrí la app de demostración (el contador) y el botón `+` respondió, así que la instalación funciona.

![Contador de demo en Chrome](img/01-contador-demo.png)

### Problemas que encontré con `flutter doctor`

La primera revisión salió así:

```text
[√] Flutter (Channel stable, 3.47.9, on Microsoft Windows 10.0.26200.9974, locale es-MX)
[√] Windows Version (Windows 11 or higher, 25H2)
[!] Android toolchain - develop for Android devices (Android SDK version 36.0.0)
    X cmdline-tools component is missing.
    X Android license status unknown.
[√] Chrome - develop for the web
[X] Visual Studio - develop Windows apps
    X Visual Studio not installed
[√] Connected device (3 available)
[√] Network resources
```

- **Android toolchain (!):** faltaba `cmdline-tools` y las licencias del SDK no estaban aceptadas. Sin esto no se puede ejecutar en emulador o celular ni generar un APK.
- **Visual Studio (X):** no está instalado, así que no puedo compilar apps de escritorio para Windows. Uso VS Code como editor, que no cuenta para este chequeo. No es necesario para esta práctica.

**Solución a lo de Android:** instalé *Android SDK Command-line Tools* desde el SDK Manager de Android Studio y acepté las licencias con `flutter doctor --android-licenses`. Después de eso, Android quedó en verde:

![flutter doctor después de corregir Android](img/02-flutter-doctor.png)

Solo queda pendiente Visual Studio, que solo afecta apps de escritorio para Windows. La práctica corre en Chrome.

---

## 2. StatelessWidget

Un `StatelessWidget` solo muestra los datos que recibe y no guarda cambios propios. Hice un widget que recibe un folio y lo muestra en pantalla.

Primero se veía el folio `D2757CBE`:

![Stateless, antes del cambio](img/03-stateless-antes.png)

Después cambié el valor del folio en el código, guardé y presioné `r` en la terminal (hot reload). La pantalla pasó a mostrar `PRU3BA`:

![Stateless, después del hot reload](img/04-stateless-despues-hot-reload.png)

**Conclusión:** el widget no cambia por sí mismo. Mientras los datos que recibe no cambien, se ve siempre igual, y el valor nuevo solo se refleja al recargar la app.

---

## 3. StatefulWidget

Un `StatefulWidget` guarda un valor que puede cambiar. Hice un contador de "Pedidos en pantalla" con un botón **Sumar** que aumenta de 1 en 1. Cada pulsación actualiza el valor con `setState`, que le avisa a Flutter que debe redibujar la pantalla.

![Contador con StatefulWidget](img/05-stateful-contador.png)

**Diferencia con el anterior:** este widget guarda su propio estado y se redibuja cuando cambia. Si la variable se cambiara sin `setState`, el valor cambiaría internamente pero la pantalla no se actualizaría.

---

## 4. Widgets básicos

### 4.1 Lista de pedidos (`ListView` y `ListTile`)
Una lista con tres folios (`D2757CBE`, `A1B2C3D4`, `F00D1234`). Cada fila es un `ListTile` con icono de camión, el folio y el texto "tocar para ver detalle". Al tocar una fila aparece un `SnackBar` que avisa cuál se eligió ("Elegiste D2757CBE").

![Lista de pedidos](img/06-lista-pedidos.png)

### 4.2 `Row` y `Expanded`
`Row` coloca los elementos en fila. Con `Expanded`, el folio ocupa todo el espacio sobrante y "dron" queda alineado a la derecha.

![Row con Expanded](img/07-row-expanded.png)

Sin `Expanded`, los elementos se pegarían uno junto a otro y, si el texto no cabe, Flutter muestra el error de desbordamiento (franja amarilla y negra).

### 4.3 `Switch`
Interruptor "Envío urgente" que guarda su estado (encendido o apagado) y redibuja la pantalla cada vez que cambia.

![Switch encendido](img/08-switch-encendido.png)
![Switch apagado](img/09-switch-apagado.png)

### 4.4 `Dropdown`
Lista desplegable para elegir el tipo de vehículo: Motocicleta, Dron o Camioneta. Cada opción tiene un valor guardado y un texto visible.

![Dropdown abierto](img/10-dropdown-abierto.png)
![Dropdown cerrado con "Dron" elegido](img/11-dropdown-cerrado.png)

### 4.5 `AlertDialog` y `SnackBar`
Al pulsar **Crear pedido** se abre un diálogo de confirmación: "¿Mandar el POST al gateway?", con los botones **Cancelar** y **Sí**. Solo al elegir **Sí** aparece el `SnackBar` con el mensaje "Aquí iría el HTTP", que marca el lugar donde irá la llamada real al servidor.

![Pantalla Confirmar](img/12-confirmar.png)
![Diálogo de confirmación](img/13-alertdialog.png)

### 4.6 `Navigator`
Hay una pantalla de lista y una de detalle. Al elegir un pedido, la pantalla de detalle se apila encima de la lista con `Navigator.push`, y al volver se saca de la pila con `Navigator.pop`. Las pantallas funcionan como una pila.

![Pantalla Lista del Navigator](img/14-navigator-lista.png)

### 4.7 `CircularProgressIndicator`
Al pulsar **Crear (simulado)** aparece un indicador de carga y el botón se deshabilita para evitar doble envío:

![Cargando](img/16-carga-cargando.png)

Después de 2 segundos (`Future.delayed`, que simula la espera del servidor) se muestra el folio y el botón se reactiva:

![Resultado](img/15-carga-resultado.png)

El widget guarda dos cosas: si está cargando y el resultado.

### 4.8 Campos de texto (`TextField`)
Pantalla "Alta" con dos campos, **Distancia (km)** y **Peso (kg)**, y un botón **Crear**. Al pulsarlo, un `SnackBar` muestra los valores capturados ("distancia=12 peso=12"), lo que confirma que la app lee lo que el usuario escribió en cada campo.

![Pantalla Alta con dos campos](img/17-alta-campos.png)

### 4.9 Validación del formulario
Pantalla "Validación" con el campo **Distancia (km)** y un botón **Validar**. Al pulsarlo con un valor correcto (12), aparece el aviso "Formulario OK". La validación sirve para revisar los datos antes de aceptarlos y evitar mandar información vacía o incorrecta al servidor.

![Pantalla Validación](img/18-validacion.png)

---

## 5. Preguntas cortas

1. **¿Qué ventaja tiene mantener una sola app en Flutter frente a una versión por plataforma?**
   Un cambio se hace una sola vez y llega a web, Android e iOS, en lugar de repetirlo en cada proyecto.

2. **¿Qué implica que Flutter dibuje sus propios controles?**
   La apariencia es la misma en todas las plataformas y el diseño se controla por completo, sin depender de los componentes nativos.

3. **¿Diferencia entre `StatelessWidget` y `StatefulWidget`?**
   El primero solo muestra datos; el segundo guarda estado y, al llamar `setState`, se redibuja con el valor nuevo.

4. **Si `flutter doctor` marca error en Android, ¿qué puedo y qué no puedo hacer?**
   Puedo seguir trabajando en Chrome. No puedo ejecutar en emulador o celular ni generar un APK hasta terminar la configuración de Android. Me pasó con `cmdline-tools` y las licencias, y lo resolví instalando las herramientas y aceptando las licencias.

5. **¿Qué pasa cuando los hijos de un `Column` no caben en la pantalla?**
   Se apilan con su tamaño natural y, si superan el alto disponible, se salen de la pantalla (error de desbordamiento) sin encimarse.

6. **¿Qué widgets usarías para muchos folios y para avisar "pedido creado"?**
   `ListView` con `ListTile` para la lista con scroll, y `SnackBar` para avisar sin cambiar de pantalla.

7. **¿Cómo se relaciona la práctica con un gateway real?**
   El `CircularProgressIndicator` con `Future.delayed` simula la espera. En un caso real esa espera se reemplaza por la llamada HTTP al gateway, manteniendo el mismo flujo: mostrar carga, recibir la respuesta y mostrar el resultado. El `SnackBar` "Aquí iría el HTTP" marca ese punto.

---

## 6. Qué se hizo y conclusiones

- Instalé Flutter y lo verifiqué con el contador de demo en Chrome.
- Encontré y corregí un problema de Android en `flutter doctor` (`cmdline-tools` y licencias).
- Construí una app de práctica por etapas: widgets sin y con estado, listas, `Row` con `Expanded`, controles de entrada (`TextField`, `Switch` y `Dropdown`), validación de formulario, diálogo de confirmación, navegación y carga asíncrona simulada.
- Documenté cada etapa con capturas de pantalla.

Flutter permite una sola base de código para web y móvil. Los widgets con estado y el control del diseño son las piezas centrales para construir interfaces que responden a los datos, y la simulación con `Future.delayed` prepara la conexión posterior con el gateway.
