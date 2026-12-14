# Taskbar drag-to-desktop actions

Mod de Windhawk para Windows 11: al arrastrar un botón de la barra de tareas hacia el escritorio con el **botón izquierdo**, ejecuta la acción que elijas.

![Arrastrar un botón de la barra al escritorio abre una ventana nueva](demo.gif)

[English](README.md)

- **id:** `taskbar-drag-to-desktop-actions`
- **Archivo:** `taskbar-drag-to-desktop-actions.wh.cpp`
- **Estado:** 1.0.0 — primera versión publicada.

## Versionado (SemVer)

- Desde **1.0.0** (primera publicación): el número mayor sube con cambios que rompen, el medio con funciones nuevas y el último con arreglos.

Histórico:

| Versión | Qué cambió |
|---|---|
| 1.0.0 | Primera publicación. Cambios de la revisión automática de Windhawk sobre 0.14.3: un clic sobre una ventana que tapa la barra (pantalla completa, ventana siempre encima) se ignora; **Terminar proceso** salta las apps de la Tienda (su marco es de `ApplicationFrameHost.exe`, que aloja todas); el hilo del hook crea su cola antes de que `Wh_ModInit` vuelva y `Wh_ModUninit` lo espera sin límite, igual que a los hilos de trabajo; el mensaje al `MSTaskListWClass` es `RegisterWindowMessage` en vez de `WM_APP + 0x2d1`; la jump list solo usa la búsqueda de la vtable (sin el hook de `ShowJumpView` ni el `this` de un clic derecho); ajustes atómicos; hasta 64 ventanas por grupo; sin prefijo `[diag]` en el log |
| 0.1.0 | Versión inicial: arrastre izquierdo = nueva instancia |
| 0.2.0 | Acción configurable por botón (izquierdo, derecho, central) |
| 0.2.1 | Diagnóstico del gesto |
| 0.2.2 | Diagnóstico del hit-test (cliente vs pantalla) |
| 0.3.0 | Solo botón izquierdo; disparador `ShowJumpView` con log |
| 0.4.0 | Diagnóstico con `SetDrag` y prueba del hit-test en un clic derecho |
| 0.5.0 | Hook de ratón + `v_WndProc` + `GetGroups`/`GetTaskbarIconRect` |
| 0.5.1 | Ejecutar al salir de la barra y respaldo por sondeo (Explorer se come el button-up del arrastre) |
| 0.6.0 | Fuera `GetGroups` (STL, crasheaba Explorer); identificación con `_HitTestForTBGroup` (no STL) |
| 0.7.0 | Descubrir la lista de tareas viva (la de `Shell_TrayWnd` está vacía) cacheando `_HandleClick`/`ShowJumpView` |
| 0.7.1 | Distinguir `CTaskListWndMulti` y usar sus métodos virtuales; cachear desde `_HandleClick` |
| 0.7.2 | Detectar la clase por cualquiera de sus 13 vtables |
| 0.7.3 | Botón por `_SetHotItem`/`_SetActiveItem`; la validación por rect vacío mató el disparador |
| 0.7.4 | Validar con `GetLocation` en coordenadas de cliente (no probado) |
| 0.8.0 | Botón capturado por `_SetHotItem`/`_SetActiveItem` sin validación bloqueante. Probado: lanza la app **activa**, no la arrastrada (`_SetHotItem` solo llega con botón nulo; `_SetActiveItem` es la app en primer plano) |
| 0.9.0 | Botón pulsado = el botón conocido cuyo rect contiene el punto. Caché de botones alimentada por `CTaskBtnGroup::SetBounds` y `_SetActiveItem`, vaciada por el destructor; si no hay botón bajo el puntero no se hace nada. Probado: abre la app arrastrada con cualquier ventana en primer plano; la primera pulsación tras cargar no conoce botones |
| 0.9.1 | Antes de ejecutar, el rect del botón se relee en el hilo de la barra; si ya no está bajo el punto pulsado (caché vieja) no se ejecuta. El log dice el título de la app (`button app: ...`). Probado: bien en un escritorio; tras cambiar de escritorio virtual casi todo sale `ambiguous` (los botones del otro escritorio seguían en la caché con su rect viejo) |
| 0.9.2 | Un botón se olvida también cuando sale de la barra (`CTaskBtnGroup::Shutdown`), no solo al destruirse. Probado: portables y segundo escritorio bien, pero `Shutdown` casi nunca llega en un cambio de escritorio (`forgot 0`) y tras lanzar una app anclada sin ventanas su botón anclado sigue en la caché y se solapa con el nuevo |
| 0.9.3 | Los solapes se resuelven en el hilo de la barra: de los botones bajo el punto se usa el que Explorer da como botón actual de su grupo (`CTaskListWnd::_GetTBGroupFromGroup`); los reemplazados se olvidan. Sin botón actual, se usa el candidato si todos son del mismo grupo (misma app, p. ej. su botón anclado y el que se ejecuta); si son de apps distintas no se ejecuta nada. Caché llena: se reemplaza el botón con el `SetBounds` más antiguo. Ajuste nuevo **Tolerancia lateral (px)**, 24 por defecto. Probado: `_GetTBGroupFromGroup` sí responde (`mapped` = el botón actual) y resuelve los solapes; falla con una ventana elevada en primer plano |
| 0.9.4 | Con una ventana elevada en primer plano (terminal de administrador), `GetAsyncKeyState` lee el botón como suelto aunque siga pulsado y el sondeo cortaba el gesto como clic. Ahora el sondeo solo termina el gesto tras 1 s seguido de lecturas «suelto». Probado: no basta, porque el hook de ratón tampoco recibe movimientos mientras el puntero está sobre una ventana elevada (un salto de 1064 a 971 sin eventos en medio) |
| 0.9.5 | Cada sondeo de 50 ms lee `GetCursorPos` (que sí funciona sobre ventanas elevadas) y lo trata como un movimiento: si el puntero ya salió de la barra, se ejecuta la acción. El punto del button-up también se comprueba como movimiento antes de decidir «clic». El log del button-up incluye sus coordenadas. Probado: bien con XYplorer y PowerShell de administrador enfocados. Probado también: **Cambiar a** y **Minimizar** reinician Explorer |
| 0.14.3 | El primer arrastre de verdad: en 0.14.2 la segunda búsqueda llegaba a los 58 ms y `SetBounds` a los 96 ms (`0 known`). Ahora el hilo del hook, con su temporizador de 50 ms, vuelve a buscar el botón hasta 10 veces (0,5 s) y publica la acción cuando lo encuentra. Log: `no button known at ... yet` y `late lookup after N ms` |
| 0.14.2 | Primer intento del primer arrastre tras cargar el mod funciona: si al pulsar aún no se conoce ningún botón en ese punto, el gesto se sigue igual y, al salir de la barra, el hilo de la barra vuelve a buscar el botón (esa primera pulsación hace que Explorer recoloque los botones y los reporte por `SetBounds`). Log: `late lookup at ...` |
| 0.14.1 | Listo para publicar: descripción, readme y ajustes en inglés (con traducción `es-ES` de nombre, descripción y opciones), campo `@github`, sin referencias a otros programas. README principal en inglés; este pasa a `README.es.md`. Sección «Configuración necesaria» |
| 0.14.0 | Se quita **Mostrar la vista previa** a petición: la de Windows no tiene una entrada segura y la ventana propia no aportaba con la barra sin combinar. Fuera también `-lgdi32 -ldwmapi`. Los números de acción no cambian (Alinear sigue siendo 11) |
| 0.13.1 | Jump list sin clic derecho previo. El log de 0.13.0 mostró que el clic derecho pasa a `ShowJumpView` el `this` = pThis + 0x28; ahora el mod busca dentro del objeto la vtable `CTaskListWnd` para `ITaskListUI` y usa esa parte. El log dice el desplazamiento encontrado |
| 0.13.0 | **Mostrar la vista previa** (ventana propia con miniaturas DWM) y **Alinear alfabéticamente** (`ITaskbarList::DeleteTab`/`AddTab`) implementadas. Nueva **Cerrar** de una sola ventana, antes de Terminar proceso. Los hilos de trabajo se esperan al descargar el mod. Nuevas librerías: `-lgdi32 -ldwmapi -lole32 -luuid` |
| 0.12.0 | Opciones en el orden pedido: Jump list, Deshabilitado, Nueva instancia, Mostrar la vista previa, Terminar proceso, Minimizar/Cerrar/Maximizar/Restaurar todos los elementos agrupados, Maximizar, Restaurar, Alinear alfabéticamente. Las claves guardadas no cambian (`minimize` sigue siendo «Minimizar»). Nuevas: **Jump list** (con el `this` capturado de `ShowJumpView` en un clic derecho; el por defecto sigue siendo Nueva instancia), **Maximizar** y **Restaurar** de una sola ventana (la más alta en el orden Z). **Vista previa** y **Alinear alfabéticamente** quedan en la lista pero sin implementar |
| 0.11.0 | Se quitan **Cambiar a** (lo hace el clic izquierdo normal) y **Comportamiento de Windows** (igual que Deshabilitado). **Deshabilitado** queda el primero de la lista; un valor guardado antiguo (`default`, `switchTo`) se lee como Deshabilitado. **Terminar proceso** (en 0.10.0 mataba la app pero reiniciaba Explorer) primero reúne los PID del grupo y los mata en un hilo aparte, cuando el hilo de la barra ya salió del hook; el log dice `process N: terminated` |
| 0.10.0 | Las acciones de ventana ya no llaman a Explorer ni esperan a otro proceso. **Cambiar a** deja de usar `CTaskGroup::GetLastActiveItem` (llamado con el puntero `ITaskGroup`, probable causa del reinicio) y `CTaskListWnd::SwitchToItem`: elige la ventana del grupo más alta en el orden Z, la restaura si está minimizada y la trae al frente con `SetForegroundWindow`. **Minimizar** pasa de `ShowWindow` (síncrono, desde el hilo de la barra) a `SC_MINIMIZE` por `PostMessage`, como Maximizar y Restaurar. El log dice `running action N` antes de ejecutar y una línea por ventana (`posted` o `refused (elevated window?)`) |

---

## Configuración necesaria

- **Windows 11** con la barra de tareas abajo. Probado en 25H2 (compilación 26200).
- Solo reacciona la barra del **monitor principal**; las de otros monitores no se vigilan.
- **Terminar proceso** salta las apps de la Tienda (Configuración, Calculadora…): su marco es de `ApplicationFrameHost.exe`, que aloja todas, y terminarlo las cerraría todas.
- Un clic sobre una ventana que tapa la barra (vídeo o juego en pantalla completa, ventana siempre encima) se ignora.
- Las acciones **«... todos los elementos agrupados»** y **Alinear alfabéticamente** necesitan los botones combinados: Configuración → Personalización → Barra de tareas → Comportamientos de la barra de tareas → **Combinar botones de la barra de tareas y ocultar etiquetas** → **Siempre**. Con **Nunca**, cada ventana tiene su propio botón: esas acciones solo afectan a esa ventana y Alinear no tiene nada que ordenar.
- Las ventanas de apps abiertas **como administrador** no se pueden minimizar, maximizar, restaurar, cerrar ni terminar desde Explorer: el mod lo registra (`refused (elevated window?)`) y las salta.
- En Windhawk, los ajustes salen en español si Windhawk está en español (traducción `es-ES`); si no, en inglés.

## Cómo funciona

En Windows 11 (barra XAML) Explorer **no hace nada** al arrastrar un botón hacia el escritorio (ya no llama a `ShowJumpView`). Por eso el mod hace tres cosas:

1. **Detección del gesto** — un hook de ratón de bajo nivel (`WH_MOUSE_LL`, botón izquierdo) en un hilo propio de `explorer.exe`:
   - Al pulsar sobre la barra de tareas (`Shell_TrayWnd`) empieza a seguir el gesto.
   - Solo se marca como arrastre si el ratón se aleja más de `SM_CXDRAG*4` px (mínimo 12).
   - En cuanto el puntero **sale del rectángulo de la barra de tareas**, publica un mensaje propio en la ventana de la lista de tareas (Explorer se come el button-up de un arrastre de botón, así que no se puede esperar a soltar).
   - Un temporizador de 50 ms en el hilo del hook es el respaldo por si el button-up no llega. Un clic normal o un reordenamiento dentro de la barra no se tocan.

2. **Botón pulsado por posición** — la lista de tareas viva reporta `GetButtonGroupCount = 0` y `GetHWND = null`, así que **no se enumera**: era un callejón sin salida y `GetGroups` (STL de MSVC) crasheaba Explorer. En su lugar se mantiene una caché de botones que Explorer mismo entrega:
   - `CTaskBtnGroup::SetBounds` (la vista XAML lo llama al colocar cada botón) y `CTaskListWnd::_SetActiveItem` añaden o refrescan el botón con su rect (`CTaskBtnGroup::GetLocation`), en el hilo de la barra, donde el objeto está vivo.
   - `CTaskBtnGroup::Shutdown` (el botón sale de la barra: ventana cerrada o en otro escritorio virtual) y el destructor (`~CTaskBtnGroup`, `scalar` y `vector deleting destructor`) lo quitan, así que no quedan punteros colgantes ni rects de botones que ya no se ven. Además, solo se usa un puntero cuya vtable es la de `CTaskBtnGroup` para `ITaskBtnGroup`.
   - Al pulsar (hilo del hook de ratón) se busca el botón cuyo rango **x** contiene el punto; ese hilo solo lee `RECT` guardados y nunca llama a objetos de Explorer. Si no hay ninguno, el gesto no se sigue: **se registra y no se ejecuta nada**.
   - En 0.8.0 se tomaba el último botón de `_SetHotItem`/`_SetActiveItem`; en 25H2 `_SetHotItem` solo llega con botón nulo y `_SetActiveItem` es la app en primer plano, por eso se lanzaba la app activa en vez de la arrastrada.

3. **Ejecución de la acción** — al terminar el arrastre fuera de la barra, el hilo del hook guarda el botón en un atómico y publica el mensaje en la ventana `MSTaskListWClass` que cuelga de la propiedad `TaskbandHWND` de `Shell_TrayWnd` (la única que recibe los clics; probada en 25H2). El hook de `CTaskListWnd::v_WndProc` recoge el mensaje, lee el botón del atómico y ejecuta `ExecuteAction` en el hilo de la barra con su propio `pThis`.

La versión 0.5.x usaba `CTaskListWnd::GetGroups`, que devuelve `std::vector<...>` **de la STL de MSVC** mientras el mod se compila con la STL de clang/libstdc++. Leer ese vector a mano (convenio sret) y liberar su memoria con el asignador del mod crasheaba Explorer. Por eso cualquier función que devuelva un tipo STL queda **prohibida**; todas las funciones usadas aquí devuelven punteros planos o tipos POD, no se hace AddRef/Release de objetos ajenos y no se libera memoria que no se haya asignado.

Símbolos comprobados contra el PDB público de Windows 11 25H2 (build 26200):

| Función | Uso |
|---|---|
| `CTaskListWnd::v_WndProc` | recibir el mensaje del gesto y ejecutar la acción en el hilo de la barra |
| `CTaskBtnGroup::SetBounds` | añadir o refrescar un botón en la caché |
| `CTaskListWnd::_SetActiveItem` | añadir o refrescar el botón activo en la caché |
| `CTaskBtnGroup::Shutdown`, `~CTaskBtnGroup`, `scalar` y `vector deleting destructor` | quitar el botón de la caché |
| vtable `CTaskBtnGroup` para `ITaskBtnGroup` | comprobar que el puntero es un botón vivo |
| `CTaskListWnd::_GetTBGroupFromGroup` | desempatar botones solapados: el botón actual de cada grupo |
| `CTaskListWnd::_HandleClick` | lanzar nueva instancia (acción `newInstance`) |
| `CTaskBtnGroup::GetLocation` | rectángulo del botón (caché, búsqueda por posición y punto de lanzamiento) |
| `CTaskBtnGroup::GetGroup / GetNumItems / GetTaskItem` | recorrer el grupo |
| `CWindowTaskItem::GetWindow`, `CImmersiveTaskItem::GetWindow` | ventana de cada elemento |
| `CTaskListWnd::ShowJumpView` (opcional) | abrir la jump list (acción `jumpList`) |

## Acciones configurables

Botón izquierdo:

| Acción | Qué hace |
|---|---|
| Jump list | abre la jump list del botón con `CTaskListWnd::ShowJumpView`. Su `this` es la parte `ITaskListUI` del objeto: se busca su vtable dentro del objeto del `v_WndProc` (en 25H2 está en +0x28); si no se encuentra, no se ejecuta |
| Deshabilitado | no hace nada (el arrastre se comporta como en Windows) |
| Nueva instancia | lanza otra instancia (como clic central) |
| Cerrar | `WM_CLOSE` solo a la ventana del grupo usada más recientemente |
| Terminar proceso | mata los procesos de las ventanas del grupo desde un hilo aparte, 100 ms después de salir del hilo de la barra; salta las apps de la Tienda |
| Minimizar todos los elementos agrupados | `SC_MINIMIZE` a todas las ventanas del grupo |
| Cerrar todos los elementos agrupados | `WM_CLOSE` a todas las ventanas del grupo |
| Maximizar todos los elementos agrupados | `SC_MAXIMIZE` a todas las ventanas del grupo |
| Restaurar todos los elementos agrupados | `SC_RESTORE` a todas las ventanas del grupo |
| Maximizar | `SC_MAXIMIZE` solo a la ventana del grupo usada más recientemente (la más alta en el orden Z) |
| Restaurar | `SC_RESTORE` solo a esa ventana |
| Alinear alfabéticamente los elementos agrupados | ordena por título las ventanas del grupo con la API pública `ITaskbarList`: a cada ventana, en orden, `DeleteTab` y `AddTab` (vuelve al final del grupo), desde un hilo aparte. Las apps de la Tienda se saltan |

El orden no usa funciones internas de Explorer: no hay función para reordenar ventanas dentro de un grupo (`ReorderTaskGroup` mueve grupos enteros), así que usa `ITaskbarList`. No hay acción de vista previa: la miniatura de Windows 11 vive en XAML y solo se abre con una estructura winrt (`TaskbarModel::ShowLegacyExtendedUI*`) que el mod no puede obtener sin tocar referencias ajenas.

Efecto secundario del orden: una ventana quitada y vuelta a añadir pierde, hasta que su app los vuelva a poner, los botones de su miniatura, la barra de progreso y el icono superpuesto (p. ej. en reproductores de música).

Los hilos de Terminar y Ordenar se esperan en `Wh_ModUninit` (hasta 2 s cada uno).

Por defecto: izquierdo = **Nueva instancia**.

**Tolerancia lateral (px)** (por defecto 24): al terminar el arrastre, el botón cuenta como el pulsado aunque se haya desviado hasta esa distancia a izquierda o derecha. Súbela si con un ratón muy sensible el arrastre se cancela.

---

## Probar

1. Abrir Windhawk.
2. *Create new mod* → pegar el contenido de `taskbar-drag-to-desktop-actions.wh.cpp` → *Compile*.
3. Activar como **Testing mod** y abrir *Details → Show debug log*.
4. Abrir 3 ventanas de Chrome (Ctrl+N) en sitios con títulos distintos (p. ej. Wikipedia, GitHub, YouTube). Notepad y el Explorador abren pestañas, no ventanas: no sirven para probar grupos. Los pasos 5 a 7 necesitan la barra con «Combinar botones de la barra de tareas» en «Siempre»: con «Nunca», cada ventana tiene su propio botón y las acciones de grupo actúan solo sobre esa ventana.

En cada arrastre el log debe decir `press at ...: N candidates`, `pointer left the taskbar`, `button ... app: <la app arrastrada>`, `running action N` y `action N executed`.

| # | Acción (ajuste) | Esperado |
|---|---|---|
| 1 | Clic izquierdo normal sobre un botón | `release without drag (plain click)`; sin efecto del mod |
| 2 | Arrastrar el botón dentro de la barra | `drag ended inside the taskbar (reorder)`; reordena normal |
| 3 | **Nueva instancia**, arrastrar Chrome | se abre otra ventana de Chrome |
| 4 | **Jump list**, arrastrar Chrome (sin clic derecho previo) | `jump list: this=... (pThis+0x28) ... hr=00000000`; la jump list sigue abierta al soltar |
| 5 | **Cerrar** con 2 Chrome en el mismo botón | solo se cierra la usada por último |
| 6 | **Minimizar / Cerrar / Maximizar / Restaurar todos** con 2 o más Chrome en el mismo botón | una línea `posted` por cada ventana del botón |
| 7 | **Alinear alfabéticamente**: mirar el orden al pasar el ratón sobre Chrome, arrastrar, volver a mirar | una línea `sort N: <título> DeleteTab hr=00000000 AddTab hr=00000000` por ventana; las miniaturas quedan por título |
| 8 | Cambiar de escritorio virtual, arrastrar allí y volver | en los dos escritorios `button app:` con la app arrastrada, nunca `ambiguous` |

Si sale `btnGroup ... has vtable ..., expected ...: ignored`, el puntero no es el que se esperaba y la caché queda vacía: no se ejecuta nada (es el peor caso aceptado, no reinicia Explorer).

Si al arrastrar sale `no task list window to post to`, es que no se encontró la ventana `MSTaskListWClass` bajo `TaskbandHWND`; el mensaje y la acción no se entregarán.

## Pendiente de verificar en pruebas

- Que en el primer arrastre tras cargar el mod los botones se reporten antes de salir de la barra (si tardan más de 0,5 s, `late lookup after 500 ms: 0 candidates` y no se ejecuta nada).
- Que el `this` de `SetBounds` sea el mismo puntero `ITaskBtnGroup` que entrega `_SetActiveItem` (el log de vtable lo delataría).
- Que el rango x de `GetLocation` siga en píxeles de pantalla con otro escalado o con la barra en otro monitor (probado solo en el monitor principal).

## Riesgos

- Hooks a funciones internas de Explorer: una actualización mayor de Windows puede romperlo; Windhawk avisa si un símbolo desaparece.
- Nunca se vuelve a llamar a una función que devuelva un tipo de la STL de MSVC (`GetGroups` y similares) ni se libera memoria asignada por Explorer con el asignador del mod: eso crashea Explorer. Todas las funciones usadas devuelven punteros planos o tipos POD.
- El peor caso es "no hay botón conocido bajo el puntero" o "dos botones se solapan" (`ambiguous, ignored`) y solo se registra; nunca se adivina el botón.
- Solo Windows 11 y barra horizontal (la búsqueda usa solo x).
