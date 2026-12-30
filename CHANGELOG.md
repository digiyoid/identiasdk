# Changelog

Todos los cambios relevantes de **Digiyo / Identia SDK** se documentan en este archivo.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el versionado
sigue [Semantic Versioning](https://semver.org/lang/es/).

Cada versión corresponde a un release de este repositorio: en **iOS** al tag y al binario que
resuelve Swift Package Manager, y en **Android** a los artefactos `com.roshka:digiyo` y
`com.roshka:digiyocore` publicados con el mismo número.

> Las versiones **1.4.1 a 1.4.5** se documentan de forma resumida: se publicaron sin changelog y
> lo que figura acá se reconstruyó a partir del historial del repositorio y de la interfaz
> pública del binario de cada tag. A partir de la **1.5.0** el registro es completo.

---

## [2.11.0] — 2026-12-30

Una forma nueva de integrar: **tu servidor crea el DIA y la app lo continúa**. Además, `createDia`
acepta el número de documento y hay un método para saber cuándo terminó el procesamiento.

Es **MENOR**: ninguna firma existente cambia. **Si ya integrás con `createDia`, actualizá la versión y
no toques nada más**: tu flujo funciona igual que en la 2.10.0. Lo nuevo es optativo.

### Agregado

- **DIA creado por tu servidor.** Tu backend crea el DIA y le pasa el `dia_id` a la app, que lo continúa
  con [`getDia`](README.md#getdia) en lugar de `createDia`. La app usa una key de permisos limitados: no
  puede crear DIAs ni leer resultados. Ver
  [DIA creado por tu servidor](README.md#dia-creado-por-tu-servidor).

- **`createDia` acepta `idNumber`, optativo.** Permite validar el número de documento antes de que la
  persona empiece las capturas. Es una sobrecarga nueva: las llamadas que ya tenés siguen compilando.
  Ver [Enviar el número de documento](README.md#enviar-el-número-de-documento-desde-2110).

- **`waitForCompletion`** — espera a que termine el procesamiento después del commit y avisa una sola vez,
  sin que tengas que consultar en un bucle. Avisa que **terminó**, no que fue aprobado. Ver
  [waitForCompletion](README.md#waitforcompletion).

### Corregido

- **La cámara quedaba encendida después de la captura (solo iOS).** Dentro de una navegación, el
  indicador verde del sistema seguía prendido durante la vista previa y la subida. Ahora la cámara se
  apaga cuando su pantalla deja de verse y vuelve a encenderse si la persona regresa. Vale para
  documento, selfie y video.

- **El desafío en pantalla es siempre el del DIA en curso.** Si el DIA todavía no se terminó de cargar,
  las cámaras de selfie y video muestran un aviso y llaman a `onClose`.

- **Una respuesta de `getDia` que llega tarde ya no reemplaza al DIA actual**, si mientras tanto se creó o
  se pidió otro.

- **`sendImage` con sub-workflow informa el error real.** Antes, si fallaba la consulta del sub-workflow,
  llegaba "Error inesperado" sin código.

- **Menos datos personales en los registros de diagnóstico del SDK.**

### Notas para quien integra

- **No requiere cambios de código** si seguís usando `createDia`.
- La versión mínima de iOS y el `minSdk` de Android no cambian.
- Si adoptás el flujo con tu servidor y tenés un proxy o un WAF que filtra headers, permití `X-device-id`
  en todos los pedidos de la app, no sólo en las capturas.
- La documentación de `verifyTasksAndCommit` nombraba mal su tercer callback. El correcto es
  **`onTaskNotCompleted`**; el SDK no cambió.

---

## [2.10.0] — 2026-11-03

Atestación del dispositivo reescrita, una variante Android para apps que siguen en **Ktor 2**, y
dos agregados en las subidas. **No hay nada que cambiar en tu código**: alcanza con actualizar la
versión.

Es **MENOR**: hay funcionalidad nueva compatible hacia atrás y cambios de comportamiento que
conviene conocer, sobre todo si monitoreás el tráfico de tu app.

### Agregado

- **Variante Android para apps en Ktor 2: `2.10.0-ktor2`.**

  Si tu app todavía depende de Ktor 2 y no puede migrar, ahora hay un artefacto compilado contra
  Ktor 2.3.13. Se declara con el sufijo en el número, en los dos módulos:

  ```groovy
  implementation "com.roshka:digiyocore:2.10.0-ktor2"
  implementation "com.roshka:digiyo:2.10.0-ktor2"
  ```

  Es **sólo Android** —no hay `.xcframework` con Ktor 2— y no hay que mezclar sufijos entre los
  dos módulos. La versión sin sufijo sigue siendo la principal y usa Ktor 3. Ver
  [Si tu app usa Ktor 2](README.md#si-tu-app-usa-ktor-2).

- **Header `X-App-Id` en cada subida de imagen y video**, con el `packageName` en Android o el
  `bundleIdentifier` en iOS. Si tenés un proxy o un WAF que filtra headers, agregalo a la lista
  permitida.

- **Reemisión automática del desafío vencido.** Si el desafío de una captura venció o nunca llegó,
  el SDK pide uno nuevo y sigue, en lugar de subir sin firma. Contra un backend que todavía no
  tenga el endpoint, el comportamiento es el de antes.

- **El token de Play Integrity viaja aunque la captura no se haya podido firmar.** En ese caso la
  evidencia incluye `X-timestamp`, `X-device-id` y `X-Challenge-Id` para que el backend pueda
  recomponer la validación.

### Cambiado

- **El registro de la clave ahora lo dispara el primer `createDia`, no el arranque de la app.**

  Antes el intercambio con el servidor de atestación ocurría al inicializar el SDK. Ahora arranca
  con el primer `createDia` y corre en segundo plano, sin demorarlo. **Si monitoreás el tráfico de
  tu app, vas a ver ese intercambio en otro momento que antes.** Es el único efecto visible.

  Además, el registro pasó a ser uno por proceso: una app que construye dos instancias del SDK
  antes registraba dos veces —en iOS, dos viajes a Apple de casi 4 segundos cada uno—.

- **Los dispositivos registrados por versiones anteriores se registran de nuevo, una vez.**

  Versiones previas daban por registrada la clave ante cualquier respuesta exitosa del backend,
  incluso cuando el backend no había creado el registro. Eso dejó equipos firmando contra una clave
  que el backend no conocía. La 2.10.0 distingue los dos casos y repite el registro una sola vez en
  los equipos afectados. **No hay acción de tu lado**, y mientras tanto el equipo sigue operando.

- **Reintentos más prolijos.** Un fallo de red o un error 5xx se reintenta en el siguiente
  `createDia`. Un rechazo del backend no se reintenta antes de 24 horas, para no gastar el cupo
  diario ni sumar segundos a cada DIA sin cambiar el resultado.

- **`resetAttestation()` borra el estado de forma asincrónica.** Antes, si había un registro en
  curso, ese registro terminaba **después** del borrado y volvía a marcar el dispositivo como
  registrado: el reset no reparaba nada. Ahora primero se cancela el registro en curso y recién
  después se limpia el estado. La firma del método no cambia, pero **retorna antes de que el estado
  esté efectivamente limpio**; si dependís de leerlo inmediatamente después, tenélo en cuenta.

### Notas para quien integra

- **No requiere cambios de código** en ninguna de las dos plataformas.
- La versión mínima de iOS y el `minSdk` de Android no cambian.
- Si tenés un proxy que filtra headers, sumá `X-App-Id` a la lista permitida.
- La habilitación inicial de atestación —application id, digest del certificado y credencial de
  Play Integrity— no cambia. Si ya la hiciste, no hay que repetirla.

> **Sigue pendiente de la 2.9.5.** El arreglo definitivo del congelamiento vive por ahora sólo en la
> cámara de **documentos**. Las cámaras de **video** y de **selfie** siguen con la mitigación que
> cubre el caso más frecuente, y reciben el mismo arreglo en una versión próxima. Si te congela en
> alguna de esas dos, reportálo.

---

## [2.9.5] — 2026-10-30

Corrige un congelamiento de la app **después** de capturar la cédula. **Si tu app se quedaba
clavada al volver de la cámara de documentos, mientras la imagen se subía, es esto.**

Es **PARCHE**: no cambia ninguna API y no hay nada que ajustar en tu código. Alcanza con actualizar
la versión.

### Corregido

- **La app quedaba congelada al terminar la captura del documento (solo iOS).**

  El síntoma: la cámara se cierra normalmente, la captura se dio por buena, y un par de segundos
  después —mientras la imagen se sube— la pantalla deja de responder a cualquier toque. No se
  cierra, no muestra error, y no se recupera sola: hay que matar la app.

  No es un crash, así que **no aparece en los reportes de cierre**. Si usás Sentry, se ve como
  `ANR detected`. Y como el bloqueo alcanza también al hilo de JavaScript, en apps React Native se
  congela la aplicación entera y no solo la pantalla del SDK.

  La causa es un bloqueo entre el recolector de memoria de Kotlin/Native y el manejo de
  referencias débiles de Objective-C, que se dispara cuando la cámara todavía está entregando
  cuadros mientras la subida genera presión de memoria. Se corrigió haciendo que AVFoundation ya
  no resuelva un objeto Kotlin en ese punto.

### Notas para quien integra

- Afecta **solo a iOS**. En Android no se reproduce.
- No requiere cambios de código ni de configuración.
- La versión mínima de iOS no cambia.
- Si tenías algún *workaround* —demorar la navegación tras la captura, o la subida— podés
  revertirlo.

> **Alcance, dicho con todas las letras.** Esta versión lleva el arreglo definitivo en la **cámara
> de documentos**, que es donde se venía reproduciendo. Las cámaras de **video** y de **selfie**
> llevan una mitigación que cubre el caso más frecuente, y recibirán el mismo arreglo en una
> versión próxima. Si te congela en alguna de esas dos, reportalo: sirve para priorizarlo.

---

## [2.9.4] — 2026-10-26

Corrige el formato con el que se guarda `ADDITIONAL_INFO`. **Si leés ese campo desde tu base de
datos o desde la API, revisá esta entrada: cambia la forma del dato.**

Es **PARCHE**: no cambia ninguna API del SDK y no hay que tocar código de integración.

### Corregido

- **`ADDITIONAL_INFO` se guardaba como cadena escapada en lugar de como objeto.**

  Desde la **2.4.1** (01/10/2026) hasta la **2.9.3**, la información del dispositivo —`os`,
  `model`, `digiyo_version`, `rooted`, geolocalización y métricas del video— quedaba guardada así:

  ```json
  "ADDITIONAL_INFO": {
    "value": "{\"os\":\"android\",\"model\":\"Pixel 6a\",\"rooted\":false,...}",
    "content_type": "application/json"
  }
  ```

  Es decir, el JSON entero metido como texto dentro de `value`, lo que obliga a un segundo parseo
  para leer cualquier campo. Desde esta versión vuelve a guardarse como objeto, igual que en la
  2.4.0 y anteriores.

### Notas para quien integra

- **Los DIAs viejos no se migran.** Los creados entre el 01/10/2026 y esta versión siguen con el
  dato como cadena. Si consultás ese campo, por un tiempo vas a tener las dos formas conviviendo y
  conviene contemplarlo. En PostgreSQL, para leer la forma vieja:

  ```sql
  SELECT (in_data -> 'ADDITIONAL_INFO' ->> 'value')::jsonb FROM <tabla>;
  ```

- No requiere cambios en el código de tu app: el SDK arma y envía ese campo por su cuenta.
- Afecta a **ambas plataformas**, Android e iOS.

---

## [2.9.3] — 2026-10-26

Corrige un congelamiento de la pantalla de grabación de video en iOS. **Si la app se te quedaba
clavada a mitad de la grabación del desafío de profundidad, sin cerrarse y sin responder al botón
de cerrar, es esto.**

Es **PARCHE**: no cambia ninguna API y no hay nada que ajustar en tu código. Alcanza con actualizar
la versión.

### Corregido

- **La pantalla de grabación se congelaba durante el desafío de profundidad (solo iOS).**

  A los pocos segundos de empezar a grabar, la interfaz dejaba de responder: el contador de
  duración se detenía, el botón de cerrar no reaccionaba y la app no se recuperaba sola. No era un
  crash —el proceso seguía vivo— así que no aparecía en los reportes de cierre; en apps con Sentry
  se veía como `ANR detected`.

  Era un bloqueo entre el recolector de memoria de Kotlin/Native y el manejo de referencias
  débiles de Objective-C, que se disparaba cuando la detección de rostro seguía corriendo durante
  la grabación. Afectaba a los flujos con desafío de profundidad, que son los que mantienen la
  detección activa mientras se graba, y arrastraba también al hilo de JavaScript en apps React
  Native: por eso la app quedaba enteramente inutilizable y no solo la pantalla del SDK.

### Notas para quien integra

- Afecta **solo a iOS**. En Android no se reproduce.
- No requiere cambios de código ni de configuración: solo actualizar la versión.
- Si tenías algún *workaround* —reducir la duración del video, evitar el desafío de profundidad,
  reiniciar la cámara— podés revertirlo.
- La versión mínima de iOS no cambia.

---

## [2.9.2] — 2026-10-23

Corrige un crash al abrir la cámara de video en iOS. **Si tu app se cerraba al entrar a esa
pantalla en algunas versiones de iOS y en otras no, es esto, y no era tu integración.**

Es **PARCHE**: no cambia ninguna API y no hay nada que ajustar en tu código. Alcanza con actualizar
la versión.

### Corregido

- **Crash al abrir la cámara de video en iOS: `EXC_BAD_ACCESS (code=1, address=0x0)`.**

  El binario del SDK resolvía cinco funciones de CoreMedia contra la librería del runtime de Swift
  (`@rpath/libswiftCoreMedia.dylib`) en lugar de contra `CoreMedia.framework` del sistema. Al ir
  por `@rpath`, esa librería tiene que estar disponible en tiempo de ejecución; donde no lo está,
  el símbolo queda sin resolver y la llamada salta a la dirección 0.

  Las cinco funciones están en el camino de la cámara de video, así que el crash ocurría apenas se
  abría esa pantalla, antes de que la cámara arrancara. Ninguna otra parte del SDK estaba afectada.

  Desde esta versión los cinco símbolos resuelven contra `CoreMedia.framework`, que es una ruta
  absoluta del sistema y existe en todas las versiones de iOS.

- **`dyld: missing symbol called`.** Si viste ese mensaje integrando la 2.8.0 o la 2.9.x, es el
  mismo defecto con otra manifestación. También queda resuelto acá.

### Notas para quien integra

- **Actualizá a 2.9.2.** No hay cambios de código. Si estás en 2.9.1 o anterior y usás la cámara de
  video en iOS, esta actualización es necesaria.

- **Si ya aplicaste una solución temporal de tu lado** —enlazar `CoreMedia.framework` en tu target,
  o poner `Always Embed Swift Standard Libraries` en `Yes`— podés revertirla después de actualizar.
  Dejarla puesta tampoco molesta.

- **El SDK no cambió su versión mínima de iOS.** Sigue siendo la de siempre; el problema no era de
  compatibilidad declarada sino de cómo quedaba enlazado el binario.

## [2.9.1] — 2026-10-21

Se separan los dos textos que hasta ahora estaban mezclados en uno solo, y se actualiza el catálogo
con la redacción definitiva de los mensajes de usuario.

**Hay un cambio de comportamiento:** lo que devuelve `ErrorCodeModel.message` cambió. Si venís de
la 2.9.0 y lo mostrabas directamente, leé *Cambiado* antes de actualizar.

### Agregado

- **`ErrorCodeModel.messageUser`** (*String?*) — el texto para el usuario final, solo, sin ningún
  prefijo. **Es el que corresponde mostrar en un popup.**

### Cambiado

- **`ErrorCodeModel.message` ahora devuelve `(code) + messageUser`.** Antes devolvía un mensaje
  técnico que describía la causa en términos internos.

  | | 2.9.0 | 2.9.1 |
  |---|---|---|
  | `messageUser` | — | el texto para la persona |
  | `message` | el texto técnico de la causa | `(código) ` + el texto para la persona |

  El prefijo con el código es **para soporte**: con una captura de pantalla del error alcanza para
  saber qué validación falló, sin pedirle a la persona que reproduzca el caso. Si no lo querés a la
  vista del usuario, usá `messageUser`.

  **Qué hacer al actualizar:** si mostrabas `message`, cambialo por `messageUser`. El mensaje
  técnico ya no se expone —es jerga interna del SDK— y no tiene reemplazo en la API.

- **Catálogo de mensajes actualizado.** Redacción definitiva, escrita para que la persona sepa qué
  hacer. Varios códigos distintos comparten el mismo texto a propósito: al usuario no le sirve
  saber cuál de las comparaciones falló, le sirve saber si tiene que repetir una captura o
  contactar a soporte. El `code` y el `slug` conservan el detalle para analítica.

**Android**

```kotlin
digiyoSdk.getDia(
    diaId = digiyoSdk.getSavedDia()?.diaId ?: "",
    onSuccess = { dia ->
        mostrarPopup(dia?.primaryError?.messageUser ?: "No se pudo validar tu identidad.")
    },
    onError = { /* ... */ }
)
```

**iOS**

```swift
digiyoSdk.getDia(diaId: digiyoSdk.getSavedDia()?.diaId ?? "") { dia in
    mostrarPopup(dia?.primaryError?.messageUser ?? "No se pudo validar tu identidad.")
} onError: { _ in }
```

---

## [2.9.0] — 2026-10-19

El DIA ahora dice **por qué** fue rechazado, y lo dice en castellano: `DiaModel` expone los códigos
de rechazo ya traducidos al mensaje que corresponde mostrarle al usuario.

Hasta acá, un DIA rechazado solo traía el `status`. La app sabía *que* la validación falló, pero no
*qué* falló: los `validationFlags` daban una pista de grano grueso y no cubrían todas las causas,
así que el único mensaje posible para el usuario era genérico —*"no se pudo validar tu identidad,
intentá de nuevo"*—. Ahora la app puede decirle qué corregir.

Ninguna firma cambia y no hay nada que revisar en Swift.

> Completa lo que empezó la [2.8.0](#280--2026-10-19), que entregaba los códigos sin traducir.
> **Actualizar desde ahí no rompe nada**; ver *Obsoleto*.

### Agregado

- **`DiaModel.primaryError`** (*ErrorCodeModel?*) — la causa del rechazo, ya resuelta. Es lo que se
  usa para armar el mensaje. `null` si el DIA no trae códigos.
- **`DiaModel.errorDetails`** (*List\<ErrorCodeModel\>*) — todos los códigos resueltos. **Conserva
  exactamente el orden en que vinieron de la API**: no se reordena ni se deduplica. Para
  investigar, y para una integración con capa intermedia —el bridge de una app React Native, por
  ejemplo—: se pasan todos hacia arriba y el filtrado queda del otro lado.
- **`ErrorCodeModel`** — el modelo de cada uno.

  | Campo | Qué es |
  |---|---|
  | `code` | El número que mandó el backend. **Siempre tiene valor.** |
  | `message` | El texto para el usuario final. |
  | `slug` | Identificador estable de la causa. Para agrupar en analítica, no para mostrar. |
  | `category` | Etapa del flujo donde se originó el rechazo. |
  | `status` | `FAILURE` o `REJECTED`. **No es el status del DIA.** `FAILURE` es un problema técnico o de calidad de la captura, en general recapturable; `REJECTED` es una validación que se hizo y dio que no. |
  | `isUnknown` | `true` cuando esta versión del SDK no conoce el código. |

**Android**

```kotlin
digiyoSdk.getDia(
    diaId = digiyoSdk.getSavedDia()?.diaId ?: "",
    onSuccess = { dia ->
        mostrarPopup(dia?.primaryError?.message ?: "No se pudo validar tu identidad.")
    },
    onError = { /* ... */ }
)
```

**iOS**

```swift
digiyoSdk.getDia(diaId: digiyoSdk.getSavedDia()?.diaId ?? "") { dia in
    mostrarPopup(dia?.primaryError?.message ?? "No se pudo validar tu identidad.")
} onError: { _ in }
```

El mismo `DiaModel` llega por [`checkEnrollment`](#checkenrollment), dentro de `EnrollmentData.dia`.

### Obsoleto

- **`DiaModel.errorCodes`** queda marcada con `@Deprecated`. Sigue siendo pública y sigue
  funcionando igual: si integraste la 2.8.0, tu código compila con una **advertencia** y corre sin
  cambios.

  La migración directa es `errorDetails.map { it.code }` —el IDE la aplica solo desde el
  `ReplaceWith`—, pero si lo que querías era el mensaje, `primaryError.message` reemplaza a toda tu
  tabla.

  Se mantiene en lugar de quitarse porque quitarla rompería la compilación de quien integró la
  2.8.0. Se retira en la próxima versión MAYOR.

### No hace falta que mantengas tu propia tabla

La tabla de código → mensaje la trae el SDK. Si ya tenías una armada contra el catálogo de Identia,
podés borrarla y leer `primaryError.message`.

El contrapeso es que **cada código nuevo de Identia requiere actualizar el SDK**. Hasta que eso
pase, el código igual te llega, con `isUnknown = true`.

### Por qué solo el primero

El backend los manda del paso más temprano del flujo al más tardío, así que el primero es la causa
raíz y los que siguen suelen ser consecuencia de esa: si falla una verificación temprana, todo lo
que depende de ella cae por arrastre.

Mostrarle al usuario la lista entera es ruido, y mostrarle el último lo deja sin saber qué
corregir. Por eso `primaryError` devuelve uno solo, y `errorDetails` queda disponible para cuando
haga falta ver el cuadro completo.

### Códigos que esta versión no conoce

Si Identia agrega un código después de esta publicación, el código **no se descarta**: llega igual
en `errorDetails` con su `code`, con `message`, `slug`, `category` y `status` en `null`, y
`isUnknown = true`.

Conviene que la app registre ese caso en su herramienta de errores. "El DIA no trajo ningún código"
y "trajo uno que el SDK no conoce" son dos problemas distintos: el primero es una pregunta para
Identia, el segundo avisa que conviene actualizar el SDK.

### Compatibilidad

`primaryError` y `errorDetails` son propiedades calculadas, no parámetros del constructor de
`DiaModel`, así que el inicializador no cambia y ningún código Swift deja de compilar por esto.

Los mensajes están en español.

---

## [2.8.0] — 2026-10-19

Primer paso para poder explicarle al usuario **por qué** se rechazó un DIA: `DiaModel` entrega los
códigos de rechazo que el backend ya venía mandando y el SDK descartaba.

Ninguna firma cambia.

> La **[2.9.0](#290--2026-10-19)** completa el trabajo y resuelve esos códigos a un mensaje listo
> para mostrar. `errorCodes` sigue funcionando ahí, marcado como obsoleto: **actualizar no rompe
> nada** y te ahorra escribir la tabla de mensajes.

### Agregado

- **`DiaModel.errorCodes`** (*List\<Int\>?*) — los códigos de rechazo, en el orden en que los manda
  la API. `null` en un DIA que salió bien. El SDK no los traduce: los entrega y la app decide.

  Llega también por [`checkEnrollment`](#checkenrollment), dentro de `EnrollmentData.dia`.

  **Android**

  ```kotlin
  digiyoSdk.getDia(
      diaId = digiyoSdk.getSavedDia()?.diaId ?: "",
      onSuccess = { dia -> val causa = dia?.errorCodes?.firstOrNull() },
      onError = { /* ... */ }
  )
  ```

  **iOS**

  ```swift
  digiyoSdk.getDia(diaId: digiyoSdk.getSavedDia()?.diaId ?? "") { dia in
      // Kotlin exporta List<Int> como lista de cajas: hay que desempaquetar.
      let causa = (dia?.errorCodes as? [KotlinInt])?.first?.intValue
  } onError: { _ in }
  ```

### Por qué faltaba

Hasta acá, un DIA rechazado solo traía el `status`: la app sabía *que* la validación falló, pero no
*qué* falló. Los `validationFlags` daban una pista de grano grueso y no cubrían todas las causas,
así que el único mensaje posible para el usuario era genérico.

### Acción requerida — solo si construís un `DiaModel` a mano en Swift

`DiaModel` es una `data class` y este release le agrega un campo. Kotlin toma el valor por defecto,
pero **Swift no**: exige enumerar todos los campos del inicializador. Si en algún lado —un test, un
mock, un preview de SwiftUI— armás un `DiaModel` desde Swift, ese código deja de compilar hasta que
agregues `errorCodes: nil`.

En el uso normal no aplica: `DiaModel` es un modelo de respuesta, se recibe, no se arma.

---

## [2.7.1] — 2026-10-16

Las dos plataformas. Se cierra el congelamiento de la app al terminar de grabar el video en iOS
—un ANR que se venía viendo hace tiempo sin diagnosticar— y se termina de cerrar el ciclo
**capturar → descartar → repetir** en las cámaras que todavía lo tenían roto.

Hay **un cambio de comportamiento** al repetir una captura con la ✕; está descrito abajo en
*Cambiado*. Ninguna firma cambia y no hay nada que tocar para actualizar.

### Corregido

- **La app quedaba congelada al terminar de grabar el video (iOS).** Al cortarse la grabación la
  pantalla de cámara se quedaba fija, el botón "Cerrar" no respondía y Sentry reportaba
  `ANR detected`. No había crash: el proceso seguía vivo pero la interfaz no volvía a dibujar
  nunca, y la única salida era matar la app.

  Era un bloqueo mutuo a tres bandas entre la cámara, el recolector de basura de Kotlin/Native y
  el hilo que dibuja la interfaz. Se cerraba solo si entraban cuadros de la cámara mientras había
  trabajo de memoria en curso, y ese trabajo lo provocaba la propia app al arrancar la subida del
  video apenas recibía el resultado. **Es decir que lo disparaba el uso normal**: cuanto más
  rápido subía la app, más probable era.

  Ahora el SDK corta la entrega de cuadros al analizador en cuanto la captura se da por buena, sin
  esperar a que la app desmonte la pantalla. La sesión de cámara sigue viva, así que la
  previsualización no se congela ni parpadea.

  Se reproducía con más frecuencia en redes lentas, porque alargan la ventana de subida. **Afecta
  a cualquier integración de iOS que suba el video mientras la pantalla de cámara sigue montada.**

- **La ✕ del diálogo de éxito no hacía nada en la selfie de iOS.** El diálogo no se cerraba ni con
  la ✕ ni de ninguna otra forma: el único camino era "Continuar". Ahora descarta la captura y
  devuelve la cámara al estado inicial, igual que en la cámara de documentos.

- **La ✕ dejaba el botón de captura inhabilitado en el video de iOS.** Después de descartar una
  grabación con la ✕, la pantalla volvía pero el botón quedaba muerto y no se podía grabar de
  nuevo sin salir y volver a entrar.

- **La ✕ entraba en un bucle con captura automática (selfie y documentos, Android).** Al tocar la
  ✕, el detector volvía a validar el rostro o el documento —que seguían en cuadro— y disparaba una
  captura nueva al instante, que reabría el diálogo. Desde afuera parecía que la ✕ no funcionaba:
  la única manera de cerrarlo era apuntar la cámara lejos del sujeto.

- **La cámara de documentos de Android dejaba de capturar después de la ✕.** Ocurría
  aproximadamente **una de cada cinco veces**: el detector seguía funcionando y el marco cambiaba
  de color al encuadrar la cédula, pero la foto no se sacaba nunca. La única salida era cerrar la
  pantalla y volver a abrirla.

  El reinicio del ciclo de captura dependía de observar una transición de estado que podía perderse
  cuando el documento seguía en cuadro, y en ese caso la pantalla quedaba marcada como "ya capturó"
  para siempre. Ahora el reinicio es explícito al descartar.

### Cambiado

- **Al repetir una captura con la ✕, hay que sacar el sujeto del encuadre antes de que la captura
  automática vuelva a dispararse.** Es decir: descartás con la ✕, alejás la cámara del rostro o del
  documento, volvés a encuadrar, y recién ahí captura.

  Antes de este cambio esa regla no existía y el resultado era el bucle descrito arriba: con el
  sujeto todavía en cuadro, la captura se disparaba sola en el mismo instante en que se cerraba el
  diálogo. Se eligió exigir la re-adquisición en lugar de poner una espera por tiempo porque una
  espera corta deja volver el bucle y una larga hace sentir la cámara trabada.

  **Solo aplica a la captura automática y solo después de la ✕.** El disparador manual no está
  afectado: tocar el botón ya es intención explícita y captura de inmediato. Y si no configurás
  `successAlertConfig`, no hay ✕ y no hay cambio alguno.

### Notas para el integrador

- **No hay acción requerida.** Ninguna firma cambia.

- **Volvé a probar el ciclo de la ✕ en las cuatro cámaras**, y en Android hacelo con captura
  automática, que es donde estaban los dos bugs. La secuencia: capturar, ✕, sacar la cámara del
  sujeto, volver a encuadrar, capturar de nuevo, "Continuar".

- **En iOS, probá el video dejando que la subida corra.** El congelamiento era una carrera: un solo
  pase no prueba nada. Repetilo unas cuantas veces, y si podés con la red limitada a 3G, que
  alarga la ventana donde ocurría.

- **Pendiente, sin cambios respecto de la 2.7.0:** el diálogo de éxito sigue sin cerrarse al tocar
  "Continuar" en la selfie de iOS y en las dos cámaras de Android. Es un hueco distinto del de la
  ✕ y se resuelve en una versión próxima.

---

## [2.7.0] — 2026-10-14

Todo iOS. **El paquete ya trae el slice de simulador arm64**, así que compila en simuladores de
Mac con Apple Silicon. Además el SDK se puede recorrer entero en el simulador sin un equipo físico,
la cámara de documentos arranca más rápido, y se cierra el último agujero del ciclo
capturar → repetir.

Ninguna firma cambia y no hay nada que tocar para actualizar.

### Agregado

- **Slice `ios-arm64_x86_64-simulator`.** Hasta la 2.6.0 el `.xcframework` traía el simulador solo
  en `x86_64`. En una Mac con Apple Silicon el simulador corre en **arm64**, así que al integrar el
  SDK el link fallaba con `Undefined symbol` —un error que no menciona la arquitectura y manda a
  buscar el problema a cualquier otro lado—. Ahora las dos arquitecturas van en un único slice de
  simulador, que es la forma canónica:

  ```
  "LibraryIdentifier" => "ios-arm64_x86_64-simulator"
  "SupportedArchitectures" => [ "arm64", "x86_64" ]
  ```

  Los Mac Intel siguen funcionando igual; el slice de dispositivo no cambia.

- **Cámara simulada en el simulador de iOS.** El simulador no expone ninguna cámara, así que hasta
  ahora cualquier vista de captura del SDK mostraba el diálogo de "sin cámara" y se cerraba:
  probar el flujo exigía un dispositivo real. Desde esta versión, al correr en el simulador el SDK
  dibuja su overlay real sobre un fondo simulado y entrega un archivo generado en el momento. **No
  hay que configurar nada.**

  La detección es en tiempo de ejecución, no por target de compilación: en un equipo físico el
  comportamiento es exactamente el de siempre.

  Con la cámara simulada activa, el inventario de cámaras y el permiso informan una cámara
  utilizable, así que esas dos salvaguardas no se ejercitan. Para recorrer en el simulador el
  camino real de "sin cámara", definí `DIGIYO_DISABLE_CAMERA_MOCK=1` en las variables de entorno
  del scheme.

- **`prewarmDocumentCamera()`.** Adelanta la carga de Vision y CoreImage. El SDK ya lo hace solo al
  inicializarse; el método existe para las apps que prefieren calentar en un momento puntual, como
  la pantalla previa a la cámara. Es idempotente: llamarlo de más no cuesta nada.

### Cambiado

- **La cámara de documentos de iOS arranca antes.** El detector de Vision compila su modelo en la
  primera invocación y el contexto de CoreImage compila su pipeline de Metal; los dos costos se
  pagaban al abrir la cámara, en el hilo que procesa los frames. Ahora el contexto se construye una
  sola vez —antes era uno por captura— y el calentamiento corre en segundo plano al inicializar el
  SDK. Se nota más en equipos con sensores grandes, de iPhone 14 en adelante.

### Corregido

- **La cámara de documentos de iOS entregaba una foto equivocada al repetir la captura.** Después de
  descartar una captura con la ✕ y volver a capturar, "Continuar" podía entregar una imagen tomada
  en otro momento en lugar de la que el usuario acababa de confirmar.

  Se reproducía recién en el segundo ciclo: capturar, cerrar con la ✕, capturar de nuevo, mover el
  teléfono y recién entonces tocar "Continuar". **Afecta a cualquier integración con
  `successAlertConfig` configurado en la cámara de documentos de iOS.**

- **"Continuar" no cerraba el diálogo de éxito (documentos, iOS).** El diálogo quedaba vivo detrás
  de la pantalla a la que navegaba la app, y reaparecía encima al volver para repetir la foto.

### Notas para el integrador

- **No hay acción requerida.** Ninguna firma cambia.

- **Volvé a probar el ciclo completo en iOS:** capturar, descartar con la ✕, capturar de nuevo,
  mover el teléfono y tocar "Continuar". La foto entregada tiene que ser la del momento en que el
  marco se puso verde.

- **Pendiente:** el diálogo de éxito sigue sin cerrarse al tocar "Continuar" en la selfie de iOS y
  en las dos cámaras de Android. Es el mismo hueco; se resuelve en una versión próxima.

---

## [2.6.0] — 2026-10-13

El **timeout del modo automático deja de arruinar una captura ya lograda**. Si configurabas
`captureModeConfig.automaticModeTimeoutMillis` y el plazo vencía justo cuando la foto estaba en
vuelo o el diálogo de éxito ya estaba abierto, el diálogo se cerraba solo y la cámara quedaba
trabada: la captura resuelta, pero sin forma de continuar ni de repetirla.

Además, **la cámara de documentos de iOS ya puede repetir la captura desde la ✕**. Es la
limitación conocida que la 2.5.0 documentó como pendiente del lado de iOS.

Ninguna firma cambia y no hay nada que tocar para actualizar.

### Corregido

- **El timeout del modo automático cerraba el diálogo de éxito y dejaba la cámara trabada**
  (documento y selfie, Android e iOS). Al vencer el plazo, el SDK devolvía el detector a su estado
  inicial sin fijarse en que ya había una captura en curso o terminada. Desde afuera se veía como
  un diálogo que se cerraba solo y una cámara que después no respondía.

  Ahora el timeout no hace nada si al vencer hay una captura en vuelo o resuelta: la captura sigue
  su camino.

  **Afecta a cualquier integración con `automaticModeTimeoutMillis` distinto de `null`.** Cuanto
  más corto el plazo, más fácil de reproducir: alcanza con que el usuario encuadre el documento
  cerca del vencimiento.

- **El timeout también corría en modo manual.** Con `automaticReadingEnabled = false` el
  temporizador vencía igual, aunque no tuviera nada que desactivar —el botón manual ya está
  visible desde el inicio—, y lo único que lograba era el reseteo descrito arriba. Ahora, en modo
  manual, `automaticModeTimeoutMillis` se ignora.

- **La cámara de documentos de iOS devolvía la foto anterior al repetir la captura.** Cerrar el
  diálogo de éxito con la ✕ volvía a la pantalla de captura, pero la foto previa seguía en memoria:
  el siguiente disparo daba por capturada una imagen que nunca se tomó y el diálogo mostraba la
  anterior. Ahora el cierre con la ✕ descarta la captura vieja y sus rutas.

  Con esto, **la limitación conocida que la 2.5.0 dejó abierta en iOS queda resuelta**: ya no hace
  falta desmontar la vista y volver a presentarla para que el usuario repita la foto.

- **La cámara de iOS seguía corriendo después de cerrarse.** Al destruir la vista no se detenía la
  `AVCaptureSession` ni se soltaba su delegado: la sesión quedaba viva hasta que el sistema
  liberase el objeto y podía solaparse con la de la instancia siguiente. Se nota en integraciones
  que abren y cierran la cámara varias veces seguidas —previsualización congelada, primer frame
  demorado, consumo de batería—. Ahora se cierra al desmontar.

### Notas para el integrador

- **No hay acción requerida.** Ninguna firma cambia, en Android ni en iOS.

- **Si configurás `automaticModeTimeoutMillis` en modo manual** y esperabas algún efecto, ya no
  ocurre. Era un comportamiento no documentado.

- **Agregá este caso a tus pruebas:** con un timeout corto configurado, capturar el documento
  justo antes de que venza y confirmar que el diálogo de éxito se queda abierto hasta que el
  usuario decida.

- **En iOS, volvé a probar el camino de repetir la foto con la ✕** si lo habías evitado por la
  limitación de la 2.5.0.

---

## [2.5.1] — 2026-10-09

Versión de mantenimiento. **No hay cambios funcionales en el SDK, ni en Android ni en iOS.**
Lo único que cambia respecto de la 2.5.0 es el número que el SDK reporta en runtime
(`DIGIYO_VERSION`): el código publicado es idéntico, línea por línea.

Se libera para que las dos plataformas vuelvan a quedar en el mismo número y para que el historial
de versiones no tenga huecos.

### Notas para el integrador

- **Si ya estás en 2.5.0, actualizar no te cambia nada.** Podés saltear esta versión sin perderte
  ningún arreglo, o tomarla para quedar alineado con el número que publica Android.

- Ninguna firma cambia, ningún comportamiento cambia y no se agrega ni se quita ninguna
  dependencia transitiva.

- **Todo lo de la 2.5.0 sigue vigente tal cual**, incluida la limitación conocida de la cámara de
  documentos en iOS: si usás `successAlertConfig` ahí, no confíes en la ✕ para que el usuario
  repita la foto; desmontá la vista después de `onResult` y volvé a presentarla.

---

## [2.5.0] — 2026-10-06

La cámara de cédula **vuelve a capturar** después de que el usuario cierra el diálogo de éxito para
repetir la foto. Hasta acá, cerrarlo con la ✕ dejaba la pantalla viva pero muerta: el marco en
verde, el disparador gris y ningún camino salvo cerrar la cámara y volver a entrar.

No cambia ninguna firma y no hay nada que tocar del lado del integrador para actualizar.

### Corregido

- **La cámara de documentos quedaba sin poder capturar tras cerrar el diálogo de éxito (Android).**
  Con `successAlertConfig` configurado y `displayDefaultActivityIndicator` en `false`, el diálogo que
  confirma la captura trae su botón ✕ —la salida pensada para "esta foto no sirve, saco otra"—.
  Cerrarlo devolvía la cámara a la pantalla de captura, pero esa pantalla ya no tomaba otra foto
  nunca más.

  La protección interna contra la doble captura se encendía al tomar la primera foto y no se apagaba
  nunca: era un candado de por vida de la pantalla. Cada pedido posterior se descartaba en silencio.

  **Afecta a cualquier integración que deje la vista montada después de `onResult`**, que es el
  comportamiento por defecto: el SDK no cierra su propia cámara. Quien la desmonta en `onResult`
  nunca lo vio.

- **El disparador manual se apagaba cuando más se lo necesitaba (cámara de documentos).** Con
  `captureModeConfig.buttonBehavior = DisableButtonOnShoot`, el botón se deshabilitaba apenas el
  detector veía algo —incluidos los estados "centrá el documento" y "ajustá la distancia"—, que son
  justo los dos momentos en que el usuario quiere disparar a mano porque el encuadre automático no
  termina de cerrar.

  Ahora se apaga **solo mientras hay una captura en curso**: detección válida con el contador ya
  corriendo, o foto ya tomada. Es lo que el nombre del modo promete y lo que esta documentación ya
  describía. Selfie y video no cambian.

- **Un pedido de captura descartado no dejaba rastro en el log.** Cuando el SDK ignoraba un disparo,
  no escribía ninguna línea: desde afuera se veía una pantalla que simplemente no hacía nada. Ahora
  queda registrado con el `dia_id`, el número de intento y la causa.

### Agregado

- **`POL1` / `video-face-validation` ("Movimiento de cabeza") en `ValidationDiaType`.** Se suma a
  `video-frame-validation` (`POL`) y `video-validation-pol-depth` (`POL2`). Es aditivo: nada de lo
  que ya resolvía cambia.

- **Con el logging del SDK activo, la ruta del archivo queda en la consola antes de cada envío**
  (`sendImage`, `sendVideo` y sus variantes asincrónicas):

  ```
  envio -> sendImageAsynchronously | inData=CI_FRONT | archivo=/data/user/0/…/ci_front_cropped.jpg
  ```

  Sirve sobre todo para un caso mudo: si la ruta no existe o no se puede leer, **el envío no ocurre
  y tampoco llama a `onError`**; en el log se ve el "voy a enviar" sin el "enviado" que debería
  seguirlo. La línea se queda en la consola del dispositivo, no viaja a ningún servidor, y solo
  aparece con `loggingEnabled = true` o en una app anfitriona debuggable.

### Notas para el integrador

- **No hay acción requerida.** Ninguna firma cambia, en Android ni en iOS.

- **Limitación conocida en iOS:** el mismo callejón sin salida sigue abierto en la cámara de
  **documentos de iOS**. Si usás `successAlertConfig` ahí, no confiés en la ✕ para que el usuario
  repita la foto: desmontá la vista después de `onResult` y volvé a presentarla.

- **Agregá este caso a tus pruebas**: capturar la cédula, cerrar el diálogo de éxito con la ✕ y
  volver a capturar. Es lo que ningún recorrido limpio ejercita y lo primero que hace cualquier
  usuario al que le salió movida la foto.

- **Si configuraste `DisableButtonOnShoot` en la cámara de documentos**, vas a ver el disparador
  habilitado en dos estados donde antes estaba gris. Es el arreglo, no una regresión.

---

## [2.4.1] — 2026-10-01

Corrige cinco fallas con un mismo síntoma visible: **capturas que el backend nunca recibe y un
`verifyTasksAndCommit` que las reporta como faltantes**. No cambia ninguna firma y no hay nada que
tocar del lado del integrador para actualizar.

Tres de las cinco solo se manifiestan con subidas **asincrónicas** —`sendImageAsynchronously` /
`sendVideoAsynchronously`—, que es como las usan las apps reales. Si tu integración sube de forma
bloqueante y espera cada `onSuccess`, es muy probable que no las hayas visto.

### Corregido

- **`ADDITIONAL_INFO` nunca se guardó, en ninguna versión.** El SDK manda esa información por su
  cuenta apenas crea el DIA —sistema operativo, modelo, versión del SDK, geolocalización si la
  proveés, métricas del video y la señal de root/jailbreak—, pero la armaba con un formato de cuerpo
  que el backend aceptaba con `200` sin llegar a guardar nada. Como nadie leía el resultado, el dato
  se venía perdiendo desde que el método existe.

  La 2.4.0 no lo rompió: lo destapó, porque su verify nuevo sí consulta el servidor y empezó a
  reportar `ADDITIONAL_INFO` como faltante en todos los DIAs —correctamente: nunca había llegado—.

- **`verifyTasksAndCommit` reclamaba `in_data` que el `dia_type` nunca pidió.** El `in_data` de un
  DIA **crece**: un `PATCH` da de alta la clave si no existía. El propio envío de `ADDITIONAL_INFO`
  creaba esa entrada, vacía por el punto anterior, y después el verify la leía y la reportaba. El
  SDK se estaba leyendo a sí mismo, y como esa clave no sale de ninguna captura, la app se quedaba
  sin ningún paso al que mandar al usuario.

  Ahora el juego de claves a verificar es **el que devolvió `createDia`**, no el que devuelve el
  `GET` de verificación.

- **Con varias subidas en vuelo se perdían entradas del registro interno de tareas.** El verify
  espera a que ninguna subida siga pendiente antes de consultar el DIA, y por una actualización no
  atómica una subida podía desaparecer de ese registro. El verify no la esperaba, consultaba el DIA
  con esa subida todavía viajando y la reportaba como faltante. Desde la app se ve como "se perdió
  la foto", cuando en realidad estaba subiendo.

- **Recapturar una foto hacía fallar su subida.** Si el usuario tocaba "volver a tomar", la segunda
  captura escribía la misma ruta que la primera y durante un instante el registro de procedencia
  todavía correspondía a la anterior. La subida se rechazaba con `CONTENT_MODIFIED` —el error
  reservado para un archivo sustituido— sobre una captura perfectamente legítima. Según el momento,
  el usuario veía un diálogo de contenido modificado o, más adelante, la captura reportada como
  faltante.

- **En iOS, las capturas se escribían de forma no atómica**, así que el cálculo de procedencia podía
  leer un JPEG a medias. Las tres escrituras de iOS —cédula recortada, cédula completa y selfie—
  pasan a escritura atómica.

### Notas para el integrador

- **No reutilices el mismo `documentType` en dos pasos.** `documentType` no elige solo los textos de
  la cámara: **nombra los archivos que el SDK escribe**. Dos pasos con el mismo valor escriben la
  misma ruta, el segundo pisa al primero, y si la subida del primero todavía está en vuelo se
  rechaza. Un paso, un `DocumentType`.

- **Si guardabas la información de dispositivo o la detección de root, tus DIAs históricos la tienen
  vacía.** Nunca llegó. A partir de esta versión sí, sin cambios del lado de la app.

- **`ADDITIONAL_INFO` ya no aparece en `onTaskNotCompleted`.** Si lo agregaste a tu mapeo de
  reintentos a raíz de la 2.4.0, podés sacarlo.

- **Agregá este caso a tus pruebas**: capturar, tocar "volver a tomar", recapturar y continuar. Es lo
  que ningún recorrido limpio ejercita y lo que cualquier usuario hace la primera vez que le sale
  movida la foto.

- **Limitación conocida (sin cambios desde 2.4.0):** la espera previa del verify se da por cumplida
  cuando el registro de tareas está vacío. Si llamás a `verifyTasksAndCommit` antes de registrar la
  primera subida, no espera nada.

---

## [2.4.0] — 2026-09-30

Corrige dos fallas que se manifestaban como **subidas que dejan de funcionar sin ningún error** y
como **commits sobre un DIA equivocado**. La única firma que cambia es la del contenido que devuelve
`onTaskNotCompleted`; el resto de la API queda igual y nada deja de compilar.

### Corregido

- **Un fallo en cualquier operación auxiliar mataba todas las subidas, para siempre.** El scope de
  corrutinas del core se creaba con un `Job` común, y de él cuelgan 18 operaciones independientes
  —subidas, logging remoto, atestación, cancelación de DIAs abandonados—. En un `Job` común el fallo
  de un hijo cancela al padre, y el padre a todos los hermanos: una excepción en un log remoto
  abortaba una subida en curso a mitad de la escritura.

  Y un `Job` cancelado **nunca vuelve a estar activo**. A partir de ese momento toda operación
  posterior terminaba sin ejecutar nada, **sin excepción y sin log**, hasta que el usuario matara la
  app. Desde la app eso se ve como una promesa que no resuelve nunca: una pantalla de "verificando"
  que se queda para siempre con la consola limpia.

  Peor todavía, el logging remoto cuelga del mismo scope, así que lo primero que deja de funcionar es
  justamente lo que tendría que reportar la falla.

  La medición que lo delató: una subida fallando a los 60.079 ms por timeout real y la siguiente
  muriendo a los **246 ms** con `JobCancellationException: Parent job is Cancelling`.

  Ahora el scope usa `SupervisorJob`: el fallo de una operación deja de propagarse a las demás. La
  cancelación hacia abajo no cambia.

- **`ensureRegistered()` de la atestación podía lanzar, contra lo que decía su contrato.** El
  `try/catch` cubría el núcleo del registro, pero la comprobación de soporte, el acceso al keystore y
  el pedido del desafío quedaban afuera. Como corre dentro del scope del core, cualquier excepción
  ahí era exactamente el disparador del punto anterior. El cuerpo entero quedó protegido y el log
  registra ahora la **clase** de la excepción, que es lo que faltaba para identificar la causa.

- **`verifyTasksAndCommit` commiteaba con subidas en vuelo, y podía commitear un DIA anterior.** La
  decisión se tomaba mirando una foto instantánea de un registro local que solo conoce lo que la app
  encoló en ese proceso: no sabe qué `in_data` exige el `dia_type` ni qué falta por llegar. De ahí
  salían cuatro problemas —commit temprano, reintento parcial, contaminación entre DIAs y un colector
  que nunca terminaba— y los cuatro desembocaban en
  `400 "does not have all of the required data for commiting"`.

  El colector que no terminaba era el más grave: después de commitear seguía suscrito con el `diaId`
  viejo atrapado en su closure, así que cuando un DIA **nuevo** terminaba de subir sus capturas,
  volvía a disparar y commiteaba el anterior. El backend respondía `400 "has commited already"`, y en
  iOS ese segundo callback llegaba a una promesa ya resuelta: reanudar dos veces una
  `CheckedContinuation` es `fatalError` en Swift, así que **la app moría**.

  Ahora la decisión se toma contra el DIA: se espera a que no queden subidas encoladas, se pide el
  DIA al backend y se commitea solo si ningún `in_data` quedó sin valor, con reintentos para cubrir la
  consistencia eventual y un tope total para no esperar indefinidamente. La corrutina termina después
  de un único desenlace.

### Cambiado

- **`onTaskNotCompleted` devuelve otra cosa.** La firma de `verifyTasksAndCommit` no cambia, así que
  nada deja de compilar, pero el contenido de la lista sí:

  | | antes | ahora |
  |---|---|---|
  | qué lista | tareas del registro **local** en estado ERROR | `in_data` que el **servidor** reporta sin valor |
  | se subió todo, falló el video | `["POL_VIDEO"]` | `["POL_VIDEO"]` |
  | se llamó a verify antes de encolar el video | `[]` **y commiteaba** | `["POL_VIDEO"]` |
  | nunca se subió el dorso | `[]` **y commiteaba** | `["CI_PY_BACK", "CROPPED_CI_PY_BACK"]` |

### Notas para el integrador

- **Revisá cómo mapeás `onTaskNotCompleted` a pasos de reintento.** Ahora la lista puede traer
  nombres que no son capturas —`ID_NUMBER`, `ADDITIONAL_INFO`—. Un mapeo que descarte lo desconocido
  puede quedarse sin ningún paso al que mandar al usuario, y el usuario sin salida.

- **Si tu app tenía un timeout propio alrededor de `verifyTasksAndCommit` para no colgarse, ya no
  hace falta.** Podés dejarlo como red de seguridad, pero a partir de esta versión el método termina
  siempre.

- **Limitación conocida:** el scope del core **nunca se cancela** —no hay `close()` ni `dispose()`—,
  así que una subida en curso no se puede abortar cuando el usuario abandona el flujo. Cancelarlo es
  irreversible, así que la forma de esa API queda para definir en una versión futura.

---

## [2.3.1] — 2026-09-11

Dos correcciones en la subida de capturas. **No cambia ninguna firma y no hay nada que tocar del lado
del integrador.**

### Corregido

- **El timeout de subida de imágenes se había reducido a la mitad, en contra de lo que decía su propio
  comentario.** El bloque `timeout {}` de `sendImage` existe, según su documentación, para *ampliar* el
  timeout de las subidas respecto del global "pensado para llamadas JSON". Pero fijaba 60 s cuando el
  default del cliente es 120 s, así que para toda app que no definiera
  `DigiYoConfig.requestTimeoutInMillis` lo **reducía** a la mitad.

  Tampoco había forma de compensarlo desde la app: el `timeout {}` por request pisa la configuración
  del cliente, así que pedir más en `requestTimeoutInMillis` no tenía ningún efecto sobre las subidas.

  La constante se introdujo en la **1.5.0**, así que el salto se sintió al actualizar desde cualquier
  versión anterior a esa. El síntoma era `HttpRequestTimeoutException` con `request_timeout=60000 ms`,
  y en las apps que lanzan varias subidas en paralelo aparecía disfrazado, como tareas incompletas en
  `verifyTasksAndCommit`.

  Ahora las constantes son un **piso**: el timeout efectivo es el mayor entre el piso y el que el
  cliente tenga configurado, así que una app que pida más lo obtiene. El piso de imagen sube de 60 s a
  **120 s**, que es el valor con el que estas subidas funcionaban antes de que la constante existiera.
  El de video ya estaba en 120 s y no cambia.

- **El timeout de socket estaba atado al total.** Son cosas distintas: el total mide cuánto puede durar
  una subida que sí avanza, y el de socket cuánta inactividad se tolera antes de dar la conexión por
  muerta. Igualados, una conexión caída tardaba el tiempo total en detectarse; con reintentos encima,
  minutos antes de que el usuario se enterara.

  La inactividad tolerada queda en **60 s** y gobierna la detección de fallos, mientras el total
  gobierna la duración. Gracias a esto, subir el techo de 60 a 120 s no empeoró el tiempo de detección
  de un enlace caído.

- **iOS escribía las capturas en PNG.** Un PNG de una foto de sensor completo pesa decenas de MB, con
  el costo correspondiente en tiempo de subida y en datos del usuario. Las tres capturas de iOS
  —cédula recortada, cédula completa y selfie— pasan a JPEG con calidad 0.9, el equivalente del
  `JPEG, 90` que Android usa desde julio. iOS había quedado sin migrar.

  De paso corrige una incoherencia: los nombres de archivo del SDK siempre fueron `.jpg`, así que iOS
  venía escribiendo bytes PNG en archivos `.jpg`.

  **No afecta la atestación ni la firma de capturas.** El registro de origen hashea los bytes tal como
  se escribieron y la verificación compara contra los bytes que se suben: los dos ven el mismo archivo,
  así que el formato les es indiferente. Tampoco cambia el `content-type` del multipart, que declara
  `image/png` para las dos plataformas — Android ya venía enviando JPEG con esa etiqueta desde julio.

### Notas para el integrador

- **`DigiYoConfig.requestTimeoutInMillis` gobierna los tres timeouts del cliente HTTP** —total,
  conexión y socket—, y de esos el bloque por request de las subidas sobreescribe el total y el de
  socket, pero **nunca el de conexión**. Un valor chico ahí, pensado para que las llamadas JSON fallen
  rápido, deja a las subidas con ese mismo plazo para establecer la conexión.

  Recomendación: **no bajarlo de 30 s**, y sin un motivo puntual, no definirlo — el default de 120 s es
  el valor con el que el SDK se prueba.

- Si tu app definía `requestTimeoutInMillis` **por encima** de 60 s y las subidas no lo respetaban, a
  partir de esta versión lo respetan. Ese es el único cambio de comportamiento observable.

---

## [2.3.0] — 2026-09-08

**Consignas habladas** durante la grabación de video. Un parámetro nuevo y opcional decide si los
textos que ya configura tu app se dibujan, se pronuncian, o las dos cosas.

**Nada de lo que tengas hoy deja de compilar, y sin ese parámetro el comportamiento es idéntico al de
la 2.2.0.** No hay ningún paso de actualización.

### Agregado

- **`VideoCameraConfig.challengeVoiceConfig`**, del tipo `VideoChallengeVoiceConfig`:

  ```kotlin
  VideoCameraConfig(
      // ...
      challengeTexts = VideoChallengeTexts(
          ovalLabelText = "Colocá tu rostro dentro del círculo y presioná Iniciar",
          lookLeftInstructionText = "Ahora girá lentamente hacia la izquierda",
          lookFrontInstructionText = "Mirá al frente",
          lookRightInstructionText = "Ahora girá lentamente hacia la derecha",
          lookSequenceCompletedText = "¡Verificación completada!",
      ),
      challengeVoiceConfig = VideoChallengeVoiceConfig(
          mode = ChallengeDeliveryMode.TEXT_AND_VOICE,
          languageTag = "es-419",
      ),
  )
  ```

  `ChallengeDeliveryMode` tiene tres valores: `TEXT` (el de siempre, y el default), `VOICE` —se
  pronuncia y **no** se dibuja— y `TEXT_AND_VOICE`.

  El caso que justifica la funcionalidad es `live_validations.look_left_right`: **mientras el usuario
  gira la cabeza no puede leer la pantalla**, así que la consigna dibujada en ese momento no la ve
  nadie.

  Qué se pronuncia y cuándo:

  | Texto de `challengeTexts` | Momento |
  |---|---|
  | `lookLeft` / `lookFront` / `lookRight` / `lookSequenceCompleted` | en cada cambio de fase, **solo mientras se graba** |
  | el texto de grabación del desafío (`fingerRecordingText` y compañía) | al arrancar a grabar, **excepto** en la secuencia de giros |
  | `ovalLabelText` | cada vez que la etiqueta de encuadre aparece en pantalla |

  El texto de grabación se excluye en la secuencia de giros porque ahí la consigna es la de cada fase,
  y decir las dos a la vez haría que la primera fase corte a la general en el mismo instante.

  **El SDK no lee la pantalla.** Pronuncia únicamente los textos que tu app definió en
  `challengeTexts`; si un texto no está definido, tampoco se pronuncia nada. **No reemplaza a TalkBack
  ni a VoiceOver.**

- **`languageTag`** (BCP-47) y **`speechRate`**. Sin definir usan el default del sistema, que es lo que
  respeta las preferencias de accesibilidad que el usuario ya tenga configuradas.

  Conviene fijar el idioma: un texto en español leído con la voz por defecto de un equipo configurado
  en inglés sale ininteligible. Si el dispositivo no tiene esa voz instalada, el SDK **avisa en el log
  y usa la del sistema** — no falla ni bloquea la captura. En iOS tené en cuenta que el sistema trae
  `es-ES`, `es-MX`, `es-AR` y `es-419`, pero **no `es-PY`**.

- **`speakOvalLabel`**, `true` por defecto, y solo con efecto cuando el modo ya pide voz. Controla si
  la etiqueta de encuadre se pronuncia. Se pronuncia **cada vez que aparece**, no solo la primera: si
  el usuario se sale del encuadre y la consigna vuelve, vuelve también hablada.

  A diferencia del texto dibujado, la voz lee la etiqueta **completa**: el recorte a 40 caracteres
  existe por el espacio disponible sobre el óvalo y no tiene sentido al hablar, así que con una
  etiqueta larga es normal escuchar más de lo que se ve.

- **Un tipo de onboarding nuevo en `OnboardingDiaType`**, de desafío de movimiento de cabeza.

### Notas de plataforma

- **La voz no queda dentro del archivo de video.** La grabación va sin pista de audio en las dos
  plataformas, así que la consigna hablada no se graba.

- **iOS: el SDK configura la sesión de audio, y solo cuando tu app pide voz.** Sin eso la voz no se
  escucha en absoluto: la categoría por defecto de una app es `soloAmbient`, que el interruptor de
  silencio silencia, y una app que nunca activó una sesión tampoco tiene garantizada la reproducción
  mientras corre una `AVCaptureSession`.

  Se eligió lo menos invasivo que resuelve el problema: categoría `Playback` —la única que se escucha
  con el interruptor de silencio activado, que es el punto de tener consigna hablada— con
  `MixWithOthers` para **no cortar** el audio de tu app ni lo que el usuario esté escuchando, y
  `DuckOthers` para bajarlo mientras hablamos. La sesión se activa en el primer texto pronunciado y se
  libera al cerrar la cámara con `NotifyOthersOnDeactivation`, así que el efecto queda confinado al
  tiempo que la cámara está en pantalla. **Con `challengeVoiceConfig` en `null` el SDK no la toca
  nunca.**

- **Android: no hay nada que agregar de tu lado.** El SDK declara en su propio manifiesto la consulta
  de visibilidad del motor de texto a voz (`android.intent.action.TTS_SERVICE`), que desde Android 11
  es obligatoria para que `TextToSpeech` encuentre un motor. Llega por fusión de manifiestos.

### Compatibilidad

**Nada deja de compilar.** El parámetro es opcional y en iOS se agregó el `init` de compatibilidad con
la firma completa de la 2.2.0 (hasta `lookSequenceConfig`).

En Swift las variantes del enum son `.text`, `.voice` y `.textAndVoice`, y `VideoChallengeVoiceConfig`
expone tres `init`: `init(mode:)`, `init(mode:languageTag:)` y el completo
`init(mode:languageTag:speechRate:speakOvalLabel:)`.

### Corregido en la documentación

- **El README documentaba un `init` de `VideoCameraConfig` que no existe.** La tabla de firmas de iOS
  listaba una variante que terminaba en `challengeImages`; verificado contra el header del binario
  publicado, esa variante nunca existió. Una app Swift que enumerara hasta `challengeImages` y se
  detuviera ahí no compilaba, con el mensaje habitual de *"Missing argument for parameter"*. La tabla
  ahora refleja los nueve `init` reales.

---

## [2.2.0] — 2026-09-02

Dos frentes independientes. **Atestación de capturas**: el SDK ahora acompaña cada imagen y cada video
con evidencia de que el archivo lo produjo una app legítima en un dispositivo real. Y **marcas de agua
en el desafío de movimiento de cabeza**: una silueta sobre la cámara que le indica al usuario hacia
dónde girar.

Nada de lo agregado rompe compilación. La atestación **necesita una habilitación de tu app en el
backend de Digiyo**, una sola vez; el detalle está en "Notas para quien integra".

### Agregado

- **Atestación de capturas.** El SDK registra **una clave por dispositivo** al arrancar la app y firma
  con ella cada archivo que sube. La evidencia viaja junto a la subida, separada de la verificación de
  origen que ya existía desde la 2.0.2: son dos controles distintos y el backend los evalúa por
  separado.

  El registro de la clave ocurre una sola vez, al arrancar la app, y no agrega espera a ninguna
  subida.

  **Requiere una habilitación inicial de tu app**, una sola vez: el backend de Digiyo tiene que tener
  registrada su identidad. Ver "Notas para quien integra".

  **El flujo de tu app no depende de ella.** Podés integrar la 2.2.0 antes de completar la
  habilitación, y en un dispositivo que no pueda atestiguar —por antigüedad o por su configuración—
  capturar y subir también siguen su curso normal. No hace falta ninguna contención para esos casos.

- **Android: `DigiyoIntegrity.configure(context, cloudProjectNumber)`.** Adjunta el token de Play
  Integrity a cada captura. Va junto con la habilitación de tu app: el número tiene que ser el de **tu**
  proyecto de Google Cloud, el mismo del que sale la credencial que nos entregaste.

  ```kotlin
  utils.DigiyoIntegrity.configure(
      context = applicationContext,
      cloudProjectNumber = 123456789012L, // el NÚMERO del proyecto de Google Cloud, no el id
  )
  ```

  No es un campo de `DigiYoConfig` a propósito: necesita un `Context` y el número de proyecto, que son
  propiedades de tu aplicación y no del SDK, y agregarle un parámetro a esa clase rompería la
  compilación de los clientes iOS —que además no usan Play Integrity—.

- **`VideoCameraConfig.challengeImages`** (`VideoChallengeImages`): marca de agua con silueta de cabeza
  sobre la cámara durante el desafío de `look_left_right`. Una imagen por fase, con opacidad, tinte y
  tamaño configurables.

  **Convive con `challengeTexts`, no lo reemplaza.** Se pueden usar uno, el otro o los dos: la consigna
  escrita se dibuja encima del borde superior del marco y la silueta adentro, y las dos cambian juntas
  al avanzar la fase.

  `VideoChallengeImages()` sin argumentos usa las siluetas del propio SDK, así que activar la marca de
  agua no obliga a diseñar nada:

  ```kotlin
  challengeImages = VideoChallengeImages.DEFAULT
  ```

  Si definís **al menos una** imagen propia, el SDK deja de aportar las suyas y las fases sin imagen no
  dibujan nada. Es deliberado: mezclar una silueta del SDK con una ilustración tuya en la misma
  secuencia se lee como un error, no como un respaldo.

- **`VideoCameraConfig.lookSequenceConfig`** (`LookSequenceConfig`): comportamiento y marco del desafío
  de giros.

  - `startSide`: hacia qué lado se pide el **primer** giro. **No es cosmético** — cambia el orden que
    el SDK espera. Con `RIGHT` la secuencia es derecha → frente → izquierda → frente.
  - `frameShape`: óvalo (por defecto) o rectángulo redondeado durante la grabación.
  - `frameStrokeWidth` y `frameColor`: el trazo del marco.
  - `showStepNumber`, `stepNumberColor`, `stepNumberFontSize`: el "1." al "4." dentro del marco.

  **Los textos y las imágenes siguen indexados por LADO, no por orden**, así que invertir `startSide`
  no te obliga a reordenar nada: `lookRightInstructionText` es el texto del giro a la derecha, sea el
  primero o el segundo. Lo único a revisar es el contenido: un texto que numera el paso a mano
  —"Paso 1: girá a la izquierda"— deja de coincidir al invertir el orden. El número lo dibuja el SDK y
  es la posición real en la secuencia —1, 2, 3 y 4, con las dos vueltas al frente en 2 y 4—, así que no
  hace falta repetirlo.

- **`DigiYoIcons.HeadLateralViewLeft`**: el perfil de `HeadLateralView` espejado, disponible como
  cualquier otro ícono del SDK.

### Cambiado

- **El marco del desafío de giros se agranda al arrancar la grabación**, para no quedar pegado al
  contorno de la silueta. **No toca el óvalo de encuadre**: el que se compara contra tu rostro para
  habilitar el botón y hacer desaparecer el "ALÉJESE" conserva su tamaño y su exigencia. Durante la
  grabación lo que se valida es la secuencia de giros y no la contención en el marco, así que
  agrandarlo no afloja ningún criterio.

  Las medidas del marco no son configurables: están atadas entre sí y a la silueta, y elegirlas desde
  afuera rompe esa relación en silencio. Lo que sí se configura es el trazo.

- **iOS: el identificador de dispositivo ahora persiste en el Keychain.** El `identifierForVendor` de
  Apple se reinicia al desinstalar la última app del mismo vendor, que con una sola app es simplemente
  reinstalar. Guardándolo la primera vez, el identificador sobrevive la reinstalación.

### Corregido

- **iOS: el video podía grabarse acostado.** La orientación se fijaba en la salida que alimenta al
  detector pero no en la que escribe el archivo, así que el detector veía vertical y el video salía
  horizontal si el usuario acostaba el equipo. Ahora se fija en las tres salidas, en las tres cámaras.

- **Android: después de un desafío rechazado, el botón de grabar no se volvía a habilitar.** Al tocar
  el botón del diálogo de rechazo, la etiqueta del óvalo no desaparecía y el disparador quedaba
  deshabilitado, sin más salida que cerrar la cámara.

  La causa era una fuga de detectores faciales: se construía uno nuevo en cada redibujado de la vista y
  ninguno se cerraba. Con este desafío es grave, porque la detección corre **dentro** de la grabación y
  cada muestra de rostro redibuja. En el camino feliz no se notaba —la pantalla se cierra enseguida—,
  pero después de un rechazo hay que seguir detectando y ahí aparecía.

  Además, el reintento ahora descarta el rostro detectado para reevaluar el encuadre con una muestra
  nueva, y la secuencia vuelve al primer giro.

### Notas para quien integra

- **Habilitación de tu app (una sola vez).** Para que la atestación reúna evidencia, necesitamos de tu
  lado el **application id**, el **digest del certificado de firma** con el que publicás la app, y la
  **credencial de Play Integrity** de tu proyecto de Google Cloud (solo Android). Coordinalo con el
  equipo de Digiyo por el canal que ya usás para tu integración; **la credencial no va por correo ni en
  un issue**.

- **Android, Play Integrity**: el `cloudProjectNumber` es el número —no el id— de **tu** proyecto de
  Google Cloud, el mismo del que sale la credencial que nos entregaste. Si no coinciden, el token no se
  puede validar.

  Llamá a `DigiyoIntegrity.configure(...)` **antes** de inicializar el SDK: la preparación del API es
  costosa y se hace una sola vez, así que cuanto antes arranque, más chance de que el token esté listo
  en la primera captura.

- **iOS, App Attest**: tu app necesita estos dos entitlements. Sin ellos funciona igual, pero no se
  adjunta la evidencia de iOS.

  ```xml
  <key>com.apple.developer.devicecheck.app-attest-opt-in</key>
  <array>
      <string>CDhash</string>
  </array>
  <key>com.apple.developer.devicecheck.appattest-environment</key>
  <string>production</string>
  ```

- **Android, dependencia transitiva nueva**: el SDK ahora usa `io.github.roshkamobile:signet`, que se
  publica en **Maven Central**. No hay que declarar ningún repositorio adicional: el `mavenCentral()`
  que tu proyecto ya tiene alcanza, y no pide credenciales. Vas a verla aparecer en el árbol de
  dependencias.

---

## [2.1.3] — 2026-08-28

Apaga el certificate pinning por defecto, corrige un rechazo de subida que afectaba capturas **hechas
con el SDK**, y arregla dos defectos visuales y de comportamiento que sólo aparecían con ciertos temas o
en iOS.

Un solo punto a mirar al actualizar, y está en la primera entrada.

### Cambiado

- **⚠️ Si no pasás `enforceSslPinning`, ahora el pinning queda APAGADO.** Hasta la 2.1.2 el valor por
  defecto era `true`: una app que no conocía el parámetro heredaba validación estricta de certificados
  sin haberla pedido, y en cualquier entorno que no presente exactamente el certificado esperado —un
  proxy corporativo, un backend intermedio, un entorno de prueba— los envíos fallaban con lo que
  parecía un error de red genérico.

  **Si tu app depende de que el SDK valide certificados, tenés que pedirlo explícitamente:**

  ```kotlin
  DigiYoConfig(baseUrl = url, apiKey = key, enforceSslPinning = true)
  ```

  Es lo recomendado en producción contra el backend de Digiyo. El valor se guarda con el resto de la
  configuración, así que cuando el SDK arranca desde su caché se respeta lo que pediste antes —eso
  también se corrigió en esta versión—.

### Agregado

- **iOS: tres `init` de `DigiYoConfig` que te permiten no pasar `enforceSslPinning`.** En Kotlin el
  parámetro siempre se pudo omitir, pero en Swift no: la interfaz Objective-C no admite valores por
  defecto, así que cada `init` obliga a pasar todos sus parámetros. Sin estas variantes, "no pasar
  `enforceSslPinning`" era imposible y había que escribir `enforceSslPinning: false` a mano.

  ```swift
  DigiyocoreDigiYoConfig(baseUrl:apiKey:requestTimeoutInMillis:loggingEnabled:)
  DigiyocoreDigiYoConfig(baseUrl:apiKey:requestTimeoutInMillis:)
  DigiyocoreDigiYoConfig(baseUrl:apiKey:)
  ```

  Los `init` anteriores siguen existiendo: nada de lo que tengas hoy deja de compilar.

  Para cualquier otra combinación, sin depender de que exista el selector exacto, los cinco campos son
  propiedades asignables:

  ```swift
  let config = DigiyocoreDigiYoConfig(baseUrl: url, apiKey: key)
  config.requestTimeoutInMillis = 20000
  config.loggingEnabled = false
  ```

### Corregido

- **Un envío rápido podía ser rechazado como si el archivo no lo hubiera capturado el SDK.** Si tu app
  dispara `sendImage` o `sendVideo` inmediatamente después de recibir la ruta —lo natural si el envío
  sale del callback de la cámara—, el SDK podía abortar la subida diciendo que el archivo no lo produjo
  una de sus cámaras. **Era un falso positivo**, y el archivo sí era del SDK.

  La verificación de origen compara el archivo contra un registro que la cámara crea al escribirlo, y
  ese registro se calcula en segundo plano para no congelar la pantalla al terminar de grabar. Cuando la
  subida llegaba primero, no encontraba el registro y concluía lo peor. Ahora espera a que termine antes
  de decidir.

  No hay nada que cambiar en tu código. Si querés confirmarlo en los logs, cuando la espera hace falta
  queda registrada: *"el registro estaba EN CURSO; se esperó Nms y apareció"*.

- **iOS: la cámara de video podía avisar el resultado más de una vez, y con la ruta vacía.** Cuando tu
  app no configura `successAlertConfig`, el aviso se emitía desde el cuerpo del render, así que se
  repetía en cada redibujado y podía llegar antes de que el archivo tuviera ruta. Es la otra mitad del
  rechazo descrito arriba. Ahora llega **una sola vez y con la captura ya en disco**. Android no estaba
  afectado.

- **El texto del botón de los diálogos podía quedar invisible.** Si tu tema define `primaryTextColor` y
  no define `secondaryTextColor`, el SDK pintaba la etiqueta del botón con tu color de texto sobre un
  botón de tu color primario. Con dos colores parecidos —que es lo habitual— el texto desaparecía: se
  veían el título y el mensaje, y el botón sin label. Ahora el color de la etiqueta se calcula para
  contrastar con el fondo real del botón. Si definís `secondaryTextColor`, se sigue respetando.

### Compatibilidad

**Nada deja de compilar**: los `init` nuevos son aditivos y los existentes no cambiaron.

Lo único a revisar es de comportamiento, y es el pinning: si tu app no lo pasaba explícitamente y
confiaba en el default, **dejá `enforceSslPinning = true` antes de subir a producción**.

---

## [2.1.2] — 2026-08-27

Cierra los cuatro lugares donde una pantalla del SDK podía **crashear o quedarse sin salida**: el montaje
de las vistas de cámara en Android, la confirmación de la captura de documento en iOS, un video rechazado
y el permiso de cámara denegado. Y devuelve a Swift el `init` de `DigiYoError` que la 2.1.1 había cambiado.

El criterio detrás de todo esto: **un estado esperable del dispositivo o del flujo no puede terminar en un
crash ni en una pantalla muda.** Un permiso denegado, un desafío que no valida o un equipo sin cámara
trasera tienen que llegar a tu app como un mensaje y un `onClose`, no como una app cerrada o un usuario
atrapado.

Sin cambios rompientes: **una app integrada en la 2.1.1 compila y funciona sin tocar código** — y con la
2.1.2 vuelve a compilar el `init` de `DigiYoError` que la 2.1.1 le había roto a Swift.

### Agregado

- **`getCameraAccess(facing)`: preguntá si la cámara se puede abrir, antes de mostrar la pantalla.**
  Ya existía `getCameraAvailability()`, que mira el **hardware**; esta agrega el **permiso**, y hace falta
  porque el hardware solo te engaña —en direcciones opuestas según la plataforma—: en Android el sistema
  te informa las cámaras igual aunque el permiso esté denegado, y en iOS te las esconde cuando lo está,
  así que "no hay cámara" y "me lo negaron" se ven idénticos.

  ```kotlin
  when (val acceso = digiyo.getCameraAccess(CameraFacing.BACK)) {
      CameraAccess.DENIED -> mandarAAjustes()      // sólo el usuario lo resuelve
      CameraAccess.NO_CAMERA -> saltearElPaso()
      else -> abrirCamaraDeDocumento()
  }
  ```

  Si sólo querés decidir si abrir la pantalla, `acceso.canOpenCamera` alcanza.

  **El SDK sigue sin pedir el permiso**, y es a propósito: el momento en que se pide, el texto que lo
  acompaña y la declaración en tu manifiesto o tu `Info.plist` son decisiones de tu app, no del SDK.

### Corregido

- **Las vistas de cámara podían crashear al abrirse, en Android.** Si tu app monta una vista del SDK en
  una pantalla que el sistema mide **antes** de adjuntarla a una ventana, la app se caía con:

  ```
  IllegalStateException: Cannot locate windowRecomposer;
  View androidx.compose.ui.platform.ComposeView{...} is not attached to a window
  ```

  No era un caso raro: pasa con React Native cuando la app usa `react-native-screens` (que es lo que usan
  react-navigation y casi cualquier app con navegación), y también con Fragments en transición,
  `ViewPager2` o `BottomSheetDialog` en apps nativas. Es una **condición de carrera**: el mismo código
  funciona o falla según el frame en que caiga el montaje, y aparece con más frecuencia justo después de
  que el usuario responde el diálogo de permisos, porque ahí la pantalla se reactiva.

  Las cinco vistas —documento, selfie, video, ayuda y previsualización— ahora se entregan dentro de un
  contenedor que inserta la UI en el árbol recién cuando hay ventana. **No cambia nada de cómo se usan
  desde tu código**: el tipo devuelto sigue siendo el mismo y no hay props ni parámetros nuevos.

- **Sin permiso de cámara, la pantalla de captura no avisaba nada.** Un caso frecuente —el usuario negó el
  permiso, o tu app todavía no lo pidió— y el resultado era distinto en cada plataforma pero igual de
  terminal para el usuario final:

  - En **iOS** la app se **caía** al abrir la pantalla, con un `NullPointerException` desde dentro del SDK.
  - En **Android** no se caía, y era peor: la pantalla de captura se abría completa, con su overlay y sus
    instrucciones, pero el preview quedaba **negro**. Ningún mensaje, ninguna salida más que cerrar.

  Ahora las seis pantallas de cámara —documento, selfie y video, en las dos plataformas— avisan con un
  diálogo y su botón cierra la cámara, devolviéndote el control por `onClose`. Si tu configuración de
  cámara trae `errorAlertConfig` se usan tus textos; si no, los del SDK, distinguiendo "habilitá el
  permiso en los ajustes" de "este dispositivo no tiene esa cámara". No hay nada que cambiar en tu código
  para obtenerlo.

  Dos cosas que conviene saber, porque afectan lo que vas a ver al probarlo:

  - En **Android**, si el usuario concede el permiso con la pantalla abierta —respondiendo el pedido del
    sistema, o volviendo de los ajustes— la cámara **abre sola**, sin que tengas que remontar la vista. Y
    el diálogo espera medio segundo antes de aparecer: si tu app monta la vista y pide el permiso al mismo
    tiempo —patrón habitual en React Native—, no vas a ver el aviso del SDK parpadear detrás del pedido
    del sistema.
  - En **iOS**, si el usuario **nunca respondió** el permiso, no cambia nada: el diálogo del sistema lo
    sigue disparando la propia pantalla del SDK y ese primer uso funciona como siempre.

  Lo que sigue siendo tuyo es pedir el permiso en el momento adecuado —y con `getCameraAccess` podés
  evitar la pantalla del todo—. Lo que cambia es que el SDK ya no se queda callado cuando no puede.

- **Un video rechazado ya no deja la pantalla sin salida.** Si el desafío de liveness no validaba, la
  pantalla de video se quedaba como estaba: el video grabado, ningún mensaje, ningún callback hacia tu
  app, y para el usuario sólo el botón de cerrar —perdiendo la captura y teniendo que reiniciar el flujo—.
  El diálogo que explica el motivo existía, pero sólo si tu app pasaba `errorAlertConfig`.

  Ahora **el SDK siempre avisa**: si configuraste `errorAlertConfig` se usan tus textos, y si no, los del
  SDK. En los dos casos el motivo concreto lo escribe el validador del desafío ("No se detectó el giro
  hacia la izquierda…", "No se logró capturar su rostro en el óvalo reducido…") y el botón permite
  reintentar sin salir de la pantalla. No hay nada que cambiar en tu código para obtenerlo.

- **iOS: la captura de documento podía romper la app al confirmarla.** La cámara de documentos avisaba el
  resultado antes de terminar de escribir los archivos, así que tu app recibía un primer aviso con las
  rutas vacías y —si navegás en ese callback, que es lo natural— desmontaba la cámara a mitad de la
  captura. En React Native con la nueva arquitectura eso terminaba en un crash de render; en una
  integración nativa, en un view controller a medio destruir. Ahora el aviso llega una sola vez y con la
  captura ya en disco. La cámara de selfie no estaba afectada.

- **El SDK podía informar en tus DIA una versión que no era la instalada.** El número que el SDK reporta
  en `ADDITIONAL_INFO.digiyo_version` se congelaba al subir de versión: podías ver un caso soportado
  diciendo `1.4.4-patch` cuando la app tenía otra versión. Era un problema de nuestro build, no de tu
  integración, pero afectaba directamente el diagnóstico —el dato que usamos para saber qué versión
  reprodujo un problema—. Ya está corregido: a partir de esta versión el número que viaja es el publicado.

### Compatibilidad

- **iOS / Swift: se restituye `DigiYoError(code:detail:userVisible:)`.** Al agregar `retryable`, la 2.1.1
  cambió el `init` a `DigiYoError(code:detail:userVisible:retryable:)` y una app Swift que **construyera**
  el error dejaba de compilar. La 2.1.2 mantiene el `init` de tres parámetros además del nuevo, igual que
  la 2.1.0 hizo con `CaptureModeConfig`, `VideoChallengeTexts` y `DigiYoRGB`. Si venías de la 2.1.1 y
  tuviste que agregar el parámetro, tu código sigue compilando: los dos `init` conviven.
- **Android / Kotlin.** Nada que hacer: alcanza con recompilar contra la versión nueva.

---

## [2.1.1] — 2026-08-25

Hace que los envíos al backend sobrevivan los cortes de red, y que un fallo de conexión llegue a tu app
como un error identificable y reintentable en lugar de uno genérico. Acorta además el plazo de la
secuencia de giros de cabeza.

Un solo punto a mirar: si tu app **construye** un `DigiYoError` en Swift, la firma cambió. Leerlo en los
`onError` sigue igual que antes.

### Corregido

- **En iOS los envíos no se reintentaban nunca.** El SDK ya traía reintentos automáticos para cortes de
  red, pero la detección no reconocía las excepciones del motor HTTP de iOS: en la práctica, cualquier
  fallo de transporte terminaba el envío en el primer intento. Ahora iOS reintenta ante conexión perdida,
  timeout, host inalcanzable y falta de red, y **no** reintenta lo que el usuario canceló ni los fallos de
  TLS o de certificate pinning, donde repetir sólo repite el rechazo. En Android la detección tampoco
  cubría toda la familia de errores de E/S —quedaban afuera los fallos de TLS, los resets de HTTP/2 y los
  de resolución de nombres—; ahora sí.

  El caso concreto: grabar el video, tocar enviar y pasar la app a segundo plano. iOS corta la conexión
  del envío ("The network connection was lost") y hasta esta versión eso terminaba el intento. Ahora el
  reintento queda programado y, si el sistema no terminó el proceso, el envío se completa al volver a la
  app sin que el usuario tenga que hacer nada.

- **Un corte de red llegaba a tu app como "Error inesperado".** Sólo los rechazos HTTP traían código; los
  problemas de red y las respuestas ilegibles caían todos en el mismo error genérico, sin código y con
  `userVisible = false`. No había forma de saber que el fallo era transitorio ni qué mostrarle al usuario.
  Ahora:

  | Qué pasó | `code` | `userVisible` | `retryable` |
  |---|---|---|---|
  | el servidor rechazó (4xx/5xx) | el código de estado | `false` | `false` |
  | se cortó la red, timeout, sin conexión | `NETWORK_ERROR` | `true` | `true` |
  | la respuesta no se pudo interpretar | `SERIALIZATION_ERROR` | `false` | `false` |

  `DigiYoError` gana el campo **`retryable`**. Cuando viene en `true`, la captura sigue en disco
  —`sendImage` y `sendVideo` reciben una ruta, no bytes—, así que reintentar es volver a llamar la misma
  función con los mismos argumentos: es el momento de ofrecer un botón "reintentar" en lugar de cortar el
  flujo.

  **Si tu app muestra el error tal como viene** (el objeto serializado, `{"detail":"…"}`), ahora conviene
  leer `detail` y decidir con `userVisible` y `retryable`: el `toString()` incluye más campos que antes.

- **Un fallo interno de `sendVideo` se reportaba como si el envío hubiera salido.** Cuando el cliente HTTP
  no estaba disponible, el PATCH no se emitía pero el error viajaba con el mismo mensaje genérico que un
  rechazo del servidor. Ahora entrega `code = "SDK_SERVICE_UNAVAILABLE"` y se registra como previo al
  envío.

### Cambiado

- **Los reintentos bajan de 5 a 3, con espera creciente entre intentos.** Con los reintentos recién
  funcionando en iOS, cinco intentos ponían en juego seis subidas completas del video —decenas de MB cada
  una, sin reanudación— sobre los datos móviles del usuario. Y un corte de conexión no se resuelve en los
  250 ms de la espera anterior.

- **La secuencia de giros baja su piso de 20 s a 7 s.** Como la grabación se corta sola al completarse la
  secuencia, ese número nunca fue el largo del video: es el **plazo** que tiene el usuario para completar
  los cuatro giros. `videoRecordDurationMs` sigue funcionando como piso: si tu app pide más de 7000 se
  respeta; si pide menos, se aplican 7000 (antes, cualquier valor por debajo de 20000 quedaba en 20 s).

  **Medí antes de actualizar si tus usuarios recorren el flujo por primera vez.** De los 7 s, el
  sostenimiento de las cuatro poses y el acuse de recibo ya consumen ~2,4 s: quedan ~4,6 s para leer las
  consignas y mover la cabeza. Si tu tasa de reintentos sube, pasá un `videoRecordDurationMs` mayor.

### Diagnóstico

- **Los logs que el SDK envía al backend ahora dicen de dónde vino el fallo.** El mensaje lleva un prefijo
  estable, `origin=<backend|transport|sdk> op=<operación>`. Al reportar un problema de envío, ese prefijo
  separa tres cosas que antes eran indistinguibles en el log: el servidor rechazó, la red se cortó, o el
  SDK no llegó a emitir el request. `transport` es un origen propio a propósito: en un corte de conexión
  el request pudo haber llegado igual, así que un envío marcado `origin=transport` que **sí** aparece en
  el log del servidor indica que la subida llegó y la respuesta se perdió.

### Compatibilidad

`DigiYoError` ganó el campo `retryable`, y el efecto depende de la plataforma:

- **Android / Kotlin.** El campo tiene valor por defecto: tu código compila sin cambios, alcanza con
  actualizar la dependencia.
- **iOS / Swift.** La interfaz Objective-C no admite valores por defecto, así que el `init` pasa a ser
  `DigiYoError(code:detail:userVisible:retryable:)`. Si tu app **construye** un `DigiYoError` —poco
  habitual: normalmente sólo se lee el que llega en los `onError`—, hay que agregar el parámetro. A
  diferencia de la 2.1.0, esta versión no conserva un `init` con la firma anterior para esta clase.

Si integrás a través de un bridge propio, revisá que reenvíe el campo nuevo: por ejemplo el bridge de
React Native expone hoy `code`, `detail` y `userVisible`, y necesita una línea más por plataforma.

### Lo que esta versión no resuelve

El envío sigue siendo una petición en primer plano. Los reintentos cubren el corte y la reconexión, pero
si el sistema **suspende** la app —segundo plano el tiempo suficiente— el envío muere y el video se sube
de nuevo desde cero al reintentar. Resolverlo requiere subida en segundo plano gestionada por el sistema
(`URLSession` background con el archivo en disco en iOS), lo que además obliga a que la app host declare
el handler correspondiente. Queda para una versión propia.

---

## [2.1.0] — 2026-08-21

Convierte el desafío `look_left_right` en una verificación real del movimiento de cabeza, y abre a
personalización el estilo de los textos sobre el óvalo y la forma del botón obturador.

Sin cambios rompientes: **una app integrada en la 2.0.2 compila y funciona sin tocar código.**

### Agregado

#### Secuencia de giros de cabeza (`look_left_right`)

Cuando `createDia` devuelve `in_data.POL_VIDEO.config.live_validations.look_left_right = true`, la
pantalla de video ahora pide cuatro poses **en orden** y las verifica contra el ángulo del rostro:

`girar a la izquierda` → `volver al frente` → `girar a la derecha` → `volver al frente` → completada

Antes, ese desafío mostraba una animación de una cabeza girando y **no comprobaba nada**: se cumplía
dejando el teléfono apoyado. El video que llegaba al backend podía no tener un solo giro.

- Al completarse, la grabación **se corta sola** —sin esperar el límite de duración—, el marco del óvalo
  pasa al `successColor` del `colorScheme` y el mensaje de completado se dibuja en ese mismo color.
- En este desafío el marco **no** se pone del color de éxito al encuadrar el rostro, como sí hace en los
  demás: se mantiene neutro hasta completar los cuatro giros, así ese color señala una sola cosa.
- **El óvalo no desaparece al encuadrar el rostro**, a diferencia del resto de los desafíos: se mantiene
  desde ese momento y durante toda la grabación, porque es la referencia contra la que el usuario acomoda
  la cabeza mientras gira. Lo que sí se oculta al quedar encuadrado es `ovalLabelText`, junto con la caja
  de ayuda de debajo del óvalo. El botón de disparo no cambia.
- Un giro brusco no alcanza: cada pose hay que sostenerla un instante. Es lo que hace que el video sirva
  para la verificación del backend.
- Si el usuario no completa la secuencia, aparece un mensaje que indica **en qué giro se quedó**.

> ⚠️ **La duración de la grabación tiene un piso de 20 segundos con este desafío.** Si tu app pasa un
> `VideoCameraConfig.videoRecordDurationMs` menor, se ignora y se usan 20 s. Son cuatro poses que el
> usuario tiene que leer, ejecutar y sostener: con los 5 s por defecto no se llegaba ni a la mitad y el
> intento terminaba siempre en el mensaje de fallo. **No alarga el caso exitoso**, porque al completarse
> la secuencia la grabación se corta antes del límite. Un valor **mayor** que el piso sí se respeta. Es
> el mismo criterio que ya tenía `pol_depth`, con un piso de 12 s.

#### `VideoChallengeTexts`: estilo de los textos sobre el óvalo

| Campo nuevo | Para qué | Sin definir |
|---|---|---|
| `ovalLabelBackgroundColor` | Fondo de los textos sobre el óvalo | el `successColor` del `colorScheme`, como estaba fijo antes |
| `ovalLabelFontSize` | Tamaño en sp | `34.0`, el valor de siempre |

Sirve para el caso en que el color de éxito del esquema no da suficiente contraste con letras blancas, o
simplemente no es el que la marca quiere ahí. Con `DigiYoRGB.TRANSPARENT` se ve solo el texto.

#### `VideoChallengeTexts`: instrucciones de la secuencia

Cuatro campos nuevos —`lookLeftInstructionText`, `lookFrontInstructionText`,
`lookRightInstructionText`, `lookSequenceCompletedText`— para la consigna de cada fase.

- **No tienen texto por defecto.** Sin definir, esa fase no muestra nada. Se pueden definir de a una.
- **Que no haya texto no afecta la validación.** Los cuatro giros se verifican igual: sin textos el
  desafío se cumple exactamente igual, el usuario solo no ve la consigna.
- Se truncan a 40 caracteres. Sin `look_left_right` activo no tienen ningún efecto.

`ovalLabelText` no cambia: sigue cayendo en `"ALÉJESE"` cuando no se define.

#### `DigiYoRGB.alpha` y `DigiYoRGB.TRANSPARENT`

`DigiYoRGB` gana un cuarto canal opcional, `alpha`, de `0` a `255` y por defecto `255`. Hasta ahora no
había forma de pedir un color transparente o semitransparente.

```kotlin
DigiYoRGB(61, 169, 224)            // opaco, como siempre
DigiYoRGB(0, 0, 0, alpha = 120)    // semitransparente
DigiYoRGB.TRANSPARENT              // invisible
```

El constructor de tres componentes sigue existiendo, así que el código ya escrito no cambia.

#### `ShutterButtonConfig`: apariencia de los obturadores circulares

Nuevo campo `CaptureModeConfig.shutterButtonConfig`, para configurar **diámetro, relleno y aro** de los
botones `ShutterButtonType1` y `ShutterButtonType2`. Con `DefaultButton` no tiene efecto.

| Campo | Qué controla | Sin definir |
|---|---|---|
| `diameter` | Lado total en dp (piso de 40 dp) | `64.0` |
| `backgroundColor` | Relleno interior: la superficie más visible | celeste claro / blanco según el tipo |
| `borderColor` | Color del aro | blanco |
| `borderWidth` | Grosor del aro en dp | proporcional al diámetro |
| `outerColor` | Círculo exterior, apenas perceptible | el del preset del SDK |

Cada campo es opcional por separado. El aro y el disco se escalan con el `diameter`, así que el botón
crece proporcionado sin tocar los otros campos.

Va aparte de `cameraButtonConfig` porque describen cosas distintas: `ButtonConfig` es un botón
rectangular con texto —`label`, `shape`, `buttonStyle`— y ninguno de esos campos significa algo en un
círculo.

### Corregido

- **`CaptureModeConfig.buttonType` se ignoraba en la cámara de documentos.** `DocumentCameraView`
  dibujaba siempre el botón rectangular: aceptaba `ShutterButtonType1` y `ShutterButtonType2` sin hacer
  nada con ellos y sin ningún aviso. En `SelfieCameraView` y `VideoCameraView` venía funcionando. Si tu
  app ya pasaba un `buttonType` de obturador para capturar cédulas, **el botón va a cambiar de aspecto**
  al actualizar: ahora se respeta lo que pediste.

- **El contador y el indicador REC se apoyaban sobre el borde inferior del óvalo** durante la grabación.
  Ahora quedan por debajo, con separación.

- **Al disparar, el obturador circular mostraba un círculo gris por detrás del disco**, pisando el
  `outerColor` configurado incluso si se había pedido transparente. Ahora, cuando la app pasa
  `shutterButtonConfig`, el círculo exterior conserva su color y la señal de deshabilitado la da el aro,
  que se apaga hacia el gris. **Sin `shutterButtonConfig` el botón queda exactamente igual que antes.**

### Compatibilidad

Tres clases ganaron campos, y las tres conservan un `init` con la firma de la 2.0.2 para que las apps
**Swift** no tengan que tocar código —la interfaz Objective-C no admite valores por defecto, así que cada
campo nuevo cambiaría el selector—:

| Clase | Firma preservada |
|---|---|
| `CaptureModeConfig` | los 7 parámetros anteriores a `shutterButtonConfig` |
| `VideoChallengeTexts` | los 9 parámetros anteriores a los de estilo y secuencia |
| `DigiYoRGB` | `DigiYoRGB(red, green, blue)` |

---

## [2.0.2] — 2026-08-19

Refuerza la firma de capturas, agrega la limpieza automática de capturas abandonadas y permite consultar
las cámaras del dispositivo antes de abrir una vista.

> ⚠️ **Cambio de comportamiento que puede requerir cambios de código.** El SDK ahora solo sube archivos
> capturados con **sus propias vistas de cámara**. Si tu app captura por otro medio y usa `sendImage` o
> `sendVideo` para subir ese archivo, deja de funcionar. Ver
> [Origen de las capturas](#origen-de-las-capturas).

### Agregado

#### Origen de las capturas

`sendImage` y `sendVideo` ahora **verifican que el archivo provenga de las vistas de cámara del SDK** y
que no se haya modificado desde que se capturó. Si la verificación falla, la subida se rechaza por
`onError` y no se envía nada.

Es la contraparte necesaria de la firma de capturas que introdujo la 2.0.0: la firma garantiza que la
subida salió del SDK y que el archivo llegó íntegro, pero no podía garantizar que el archivo viniera de
la cámara. Ahora sí.

**Qué hacer según tu integración:**

| Tu app… | Acción |
|---|---|
| Usa `DocumentCameraView`, `SelfieCameraView` y `VideoCameraView` del SDK | Nada. Sigue funcionando igual. |
| Captura con su propia cámara o toma archivos de la galería | **Hay que migrar a las vistas del SDK.** Contactanos si tu flujo lo impide. |

Los mensajes de `onError` distinguen los dos motivos: que el archivo no lo capturó el SDK, o que cambió
después de capturarse.

#### Limpieza automática — `cancelDia` pasa a ser opcional

Hasta ahora, si el usuario abandonaba el flujo, las capturas quedaban en el dispositivo y el DIA abierto
en el backend hasta que la app llamara a `cancelDia`. La mayoría de las apps no lo hacen, porque no hay
ningún evento del sistema que avise que el usuario se fue.

El SDK ahora se encarga solo:

- Al crear un DIA nuevo, cierra el anterior si quedó sin comitear y borra sus capturas del dispositivo.
- Y descarta las capturas de más de **2 horas** que nunca se subieron.

Seguís pudiendo llamar a `cancelDia` cuando tenga sentido en tu flujo —al tocar "cancelar", por
ejemplo—; simplemente ya no es obligatorio para que el dispositivo quede limpio.

#### `getCameraAvailability()`

Informa qué cámaras tiene el dispositivo, para poder decidir **antes** de abrir una vista:

```kotlin
val camaras = digiyo.getCameraAvailability()
if (!camaras.canCaptureSelfie) { /* saltear el paso, o avisar al usuario */ }
```

Un equipo sin cámara delantera no puede hacer selfie ni prueba de vida; hasta ahora eso se descubría
cuando la cámara fallaba al abrir, con un error genérico. Ver
[CameraAvailability](README.md#cameraavailability).

### Corregido

- **iOS: las capturas legítimas se rechazaban al subir desde el puente de React Native.** El SDK
  comparaba la ruta del archivo tal como la recibía, y en iOS la ruta que entrega la cámara y la que
  necesita el core para leer el archivo se escriben distinto. Ahora la comparación es indiferente al
  formato de la ruta, así que un integrador puede transformarla sin que la subida se rechace.
- **El arranque del onboarding podía demorar más de un minuto** cuando la limpieza del DIA anterior no
  obtenía respuesta del servidor. Esa limpieza ya no bloquea el `createDia`.

---

## [2.0.0] — 2026-08-17

Segunda beta de la 2.0.0. Lo central es la **firma de capturas**: cada subida de imagen o video
viaja acompañada de headers que le permiten al backend verificar que la captura salió del SDK y que
el archivo no cambió en el camino. Trae además el control del logging y la personalización del botón
de cerrar.

> **No requiere cambios de código.** La firma es automática: no hay ningún método nuevo que llamar
> ni ningún parámetro que configurar. Los dos parámetros que se agregan son opcionales y en `null`
> dejan el comportamiento anterior. En Swift se agregaron los inicializadores de compatibilidad
> correspondientes, así que las apps ya integradas compilan sin tocar nada. Basta con actualizar la
> dependencia (Android) o el paquete (iOS).

### Agregado

- **Firma de capturas.** El `createDia` ahora devuelve un objeto `challenge` por cada requisito que
  recibe un archivo (`in_data`), y el SDK lo usa para firmar la subida. Los headers que agrega:

  | Header | Contenido |
  |---|---|
  | `X-Challenge-Id` | identificador del desafío |
  | `X-challenge-type` | le indica al backend con qué esquema verificar |
  | `X-signature` | la firma |
  | `X-timestamp` | momento de la firma, ISO-8601 en UTC con milisegundos |
  | `X-device-id` | identificador del dispositivo |
  | `X-sdk-version` | versión del SDK |
  | `X-platform` | `android` / `ios` |

  - **Nada que hacer del lado de la app.** El SDK lee el desafío del DIA y firma solo, en cada
    `sendImage` y `sendVideo`.
  - La firma incorpora una huella de **los bytes exactos que se suben**, así que un archivo sustituido
    entre la captura y el envío deja de verificar.
  - **El esquema de firma no se documenta**: es contrato interno entre el SDK y el backend de Digiyo, y
    una app que integra el SDK no necesita reproducirlo ni conocerlo. Lo único relevante del lado del
    cliente son los headers de la tabla, por si hay un gateway o un WAF en el camino que pueda
    descartarlos.
  - **La firma nunca bloquea una captura.** Si no se puede firmar, la subida sale igual y es el
    backend el que decide si la acepta.
  - **Los desafíos vencen.** Se emiten todos al crear el DIA, así que el tiempo se consume a lo largo
    del flujo y el último paso —normalmente el video— es el que menos margen tiene. Si vence, hay que
    **crear un DIA nuevo**: no existe un endpoint para renovarlo. Conviene tenerlo en cuenta en flujos
    donde el usuario pueda demorarse entre pasos.
  - Se agrega el modelo `ChallengeModel`, accesible en `DataRequireModel.challenge`. Es informativo:
    la app no necesita usarlo.

- **`DigiYoConfig.loggingEnabled`** — controla si el SDK escribe en la consola de la plataforma
  (Logcat en Android, consola de Xcode en iOS). `null` por defecto: autodetecta según si la app que
  integra el SDK es un build de desarrollo. Ver
  [Logging del SDK](README.md#logging-del-sdk-loggingenabled).
  - Poner `true` es lo que hay que hacer para depurar en **TestFlight** o en el **simulador de iOS**,
    donde la autodetección da `false`.
  - **Cambio de comportamiento respecto de versiones anteriores:** hasta la 2.0.0-beta.1 el SDK
    escribía en el log **también en builds de distribución**. Ahora, por defecto, solo lo hace en
    builds de desarrollo. Si una app dependía de ver esos mensajes en producción, tiene que pasar
    `loggingEnabled = true` explícitamente.

- **`closeButtonConfig`** en `DocumentCameraConfig`, `SelfieCameraConfig` y `VideoCameraConfig` —
  texto, ícono y ubicación del botón de cerrar, todo en un solo parámetro. Ver
  [Botón de cerrar](README.md#botón-de-cerrar-closebuttonconfig).
  - Texto personalizable. `"CERRAR"` es un **respaldo** para que el botón no quede vacío y aparece
    solo si no se configuró ni texto ni ícono; pasar únicamente un ícono **no** agrega "CERRAR" al
    lado.
  - Ícono opcional, a la izquierda o a la derecha del texto.
  - Sin texto queda **solo el ícono** y el botón se dibuja cuadrado. La altura no cambia nunca; el
    ancho se ajusta al contenido.
  - `position` elige de qué lado de la pantalla va el botón: `END` (derecha, el valor por defecto y
    la ubicación de siempre) o `START` (izquierda).
  - En `null` el botón se ve exactamente como antes.

### Corregido

- **`X-timestamp` y las marcas de tiempo del SDK ahora son UTC.** La utilidad de fecha ISO-8601 del
  SDK devolvía la **hora local** con el sufijo `Z` de UTC en Android, y un formato distinto —con
  offset local y sin milisegundos— en iOS. Con la firma esa cadena pasó a ser parte del protocolo, así
  que ahora las dos plataformas producen el mismo formato en UTC.
- **Los mensajes del SDK ya no se duplican en el log.** Crear más de una instancia del SDK en el
  mismo proceso hacía que cada línea se imprimiera una vez por instancia. Si la app anfitriona usaba
  la misma librería de logging, también se le duplicaban sus propias líneas.

### Seguridad

- **Qué aporta la firma.** Impide tres cosas: subir un archivo por la API sin pasar por el SDK,
  reusar una captura de otro DIA o de un intento anterior, y sustituir el archivo después de
  capturarlo.
- **Qué no cubre.** No prueba que el archivo provenga de la cámara del dispositivo. Esa capa
  —atestación de plataforma— está prevista para una versión posterior mediante el header
  `X-integrity-token`, que hoy se reserva y no se envía.

---

## [2.0.0-beta.1] — 2026-08-07

Primera **beta de la 2.0.0**. Sube a mayor por las dos capacidades nuevas que agrega al producto:
el **desafío de profundidad** (`pol_depth`) para la prueba de vida y el **NFC** de la cédula (OCR
del MRZ en el SDK, lectura del chip con una librería por plataforma). Trae además el **loader de
subida** del SDK.

> **Incluye todo lo publicado hasta la 1.5.6**: los parámetros `requireFaceFraming` y
> `lowLightBoostEnabled`, la normalización del encuadre por campo visual (iPhone XR), el watchdog
> del obturador en Android y el diagnóstico remoto. Las entradas de la 1.5.x siguen abajo, sin
> cambios.

> **No requiere cambios de código, aunque sea una mayor.** El salto a 2.0.0 es por alcance
> funcional, **no** por ruptura: ninguna firma pública se quitó y los constructores de
> compatibilidad de las tres configuraciones —y el alias `sendImageAysnchronously`— **siguen
> vigentes**. Cuando se retiren se avisará en una mayor posterior. Basta con actualizar la
> dependencia (Android) o el paquete (iOS): todo lo nuevo es opcional. Sí conviene leer los
> [cambios de comportamiento](#cambiado) y, en iOS, el punto sobre
> [remontar la cámara al volver del preview](#guía-de-migración-a-200-beta1).

### Agregado

- **Desafío de profundidad (`in_data.POL_VIDEO.config.pol_depth`).** Cuando `createDia`
  devuelve esa configuración, la pantalla de grabación cambia por completo: fondo opaco con un
  recorte ovalado, un óvalo grande (fase NEAR) que se pone del color de éxito al capturar el
  rostro y luego se reduce (fase FAR), las etiquetas **ACÉRQUESE** y **ALÉJESE** sobre el borde
  del óvalo y los mensajes de ayuda, captura y reintento debajo. La grabación se corta en
  cuanto se capturan las dos fases, sin esperar el límite de duración, y se fuerza una duración
  mínima de 12 s porque hay que reubicar el teléfono entre fases.
  - **Sin parámetros nuevos.** Las dos variantes del flujo se derivan de
    `captureModeConfig.automaticReadingEnabled`, que la app ya configuraba: en `true` no hay
    botón y la captura del rostro en el óvalo grande dispara la grabación; en `false` el botón
    funciona como un "Estoy listo", habilitado cuando el rostro entra en el óvalo grande.
  - En modo automático, un ciclo que vence sin capturar **no muestra popup de error**: vuelve
    al óvalo grande con el mensaje de reintento debajo.
  - Los desafíos de `versus_array` y `live_validations` mantienen el diseño de la 1.5.0 (óvalo
    guía fijo con su etiqueta), sin cambios.
- **Loader de subida del SDK** (`UploadLoaderScreen`), para no tener que armar uno en cada app:
  - Android: `digiyo.getUploadLoaderView(state, uploadingText, completedText, colorScheme, onCompletedTimeout)`.
  - iOS: `sdk.getUploadLoaderViewController(...)`, pensado para envolverlo en un
    `UIViewControllerRepresentable` (el sample incluye `Components/UploadLoaderView.swift`).
  - Dos estados: `UPLOADING` (círculo que late) y `COMPLETED` (círculo con check blanco, que a
    los 5 s invoca `onCompletedTimeout`).
  - Los textos son **opcionales**: en `null` / `nil` se ve solo la animación o solo el check. El
    color del círculo de éxito sale de `colorScheme.successColor`, el mismo con el que se pinta
    el óvalo; el check es siempre blanco.
- **OCR del MRZ del dorso, en el SDK** (`nfc.MrzReader`), que es el insumo para leer el chip NFC
  de la cédula: `extractMrz(imagePath) { info -> … }` devuelve número de documento, fecha de
  nacimiento y de vencimiento —los tres datos de la clave de acceso BAC—, más el número de
  cédula visible. Corre **on-device y sin conexión** (ML Kit en Android, Vision en iOS) y valida
  los dígitos verificadores del MRZ, así que una lectura dudosa devuelve `null` en lugar de
  llegar al chip. Incluye `nfc.MrzInfo`, `nfc.MrzKey`, `nfc.MrzParser` y `models.ParsedMrzData`.
  - **El SDK no lee el chip**: eso lo hace una librería externa por plataforma (AAR
    `NfcDocReader` en Android, paquete Swift `NFCIdentiaReader` en iOS). El README documenta
    cómo agregarlas y el sample tiene la implementación completa.
- **`models.OnboardingDiaType` y `models.ValidationDiaType`**: catálogos de `dia_type` de prueba
  con su sigla (`POL1`, `POL2`, `POL3`), para elegir el onboarding o la validación a probar sin
  escribir el nombre completo.
- **`live_validations.look_to_the_side`**: nueva validación reconocida en
  `LiveValidationOptions` y con su texto en `LiveValidationsText`.

### Cambiado

- **`requireFaceFraming` y la etiqueta `ALÉJESE` no aplican al desafío de profundidad.** Son parte
  del diseño del **óvalo guía fijo**, o sea de los DIA donde `createDia` responde
  `in_data.POL_VIDEO.config` con `versus_array` o con `live_validations`. Ahí el gate condiciona el
  disparo y la etiqueta indica qué hacer para lograr el encuadre.
  - En `pol_depth` el condicionamiento es **propio de las fases**: el botón "Estoy listo" se
    habilita cuando el rostro entra en el óvalo grande, y las etiquetas las manda la fase
    (**ACÉRQUESE** en NEAR, **ALÉJESE** en FAR), no la app. Pasar `requireFaceFraming = false` no
    tiene efecto en ese desafío, y `challengeTexts.ovalLabelText` tampoco se usa.
  - Es la primera versión en que las dos cosas conviven: el gate salió en la 1.5.3 y el desafío de
    profundidad, acá.
- **`VideoCameraConfig.cameraTitle` ahora aparece recién cuando el rostro queda encuadrado**, y
  se mantiene durante la grabación. Antes se dibujaba desde que abría la cámara. El título es la
  consigna del desafío ("Levantá 2 dedos", "Sonría"), así que ahora se intercambia con la
  etiqueta del óvalo en lugar de competir con ella: mientras se busca el encuadre se ve el óvalo
  con **ALÉJESE**, y al validarse aparece el título. En el desafío de profundidad **no se dibuja
  nunca**, porque ACÉRQUESE / ALÉJESE ya cumplen esa función.
  - No cambia ninguna firma. Si tu app usaba el título como encabezado de la pantalla (por
    ejemplo "Video"), conviene un encabezado propio por encima de la vista del SDK.
  - **Nada quedó obsoleto.** `challengeTexts.fingerRecordingText` y familia siguen funcionando
    igual: se dibujan **abajo** del óvalo y solo **durante** la grabación, mientras el título va
    arriba y desde el encuadre. Lo único a evitar es poner el mismo texto en los dos, porque
    durante la grabación se vería duplicado. El README compara los dos casos.
- El desafío de profundidad ignora `overlayDimAlpha`: su fondo es opaco a propósito, para que
  solo se vea la cámara dentro del óvalo.

### Corregido

- **El desafío de profundidad no se activaba nunca.** El backend envía `"pol_depth": {}` —un
  mapa vacío— en los `dia_type` de profundidad, y el SDK exigía que tuviera contenido. El
  resultado era que esos DIA caían en el diseño del óvalo guía fijo. Ahora alcanza con que la
  clave esté **presente**.
- **iOS: crash intermitente al leer el DIA guardado**
  (`RLM_ERR_FILE_OPERATION_FAILED`, *"thread constructor failed: Resource temporarily
  unavailable"*). Cada llamada del SDK abría una instancia nueva de Realm sin cerrarla, y cada
  instancia crea sus propios hilos internos: el proceso terminaba agotando los hilos
  disponibles. Ahora la instancia se abre una vez y se comparte.
- **Compatibilidad de `LiveValidationOptions` y `LiveValidationsText` con Swift.** Al agregar
  `look_to_the_side` se sumaron constructores con las firmas previas, porque la interfaz
  Objective-C no admite valores por defecto y un campo nuevo cambia el selector. Las apps ya
  integradas compilan sin tocar código.
- **iOS: al volver a la pantalla de grabación no se podía grabar de nuevo.** No es un defecto
  del SDK sino del ciclo de vida de SwiftUI: empujar el preview encima no destruye la pantalla
  de abajo, así que el estado interno de la cámara sobrevivía —el video ya guardado y, en
  profundidad, la fase completada— y al regresar se veía el óvalo chico con ALÉJESE y el botón
  no se habilitaba. La app tiene que **remontar** la vista al regresar; el README explica cómo y
  el sample lo implementa. Android no está afectado.

## Guía de migración a 2.0.0-beta.1

**No hay que tocar código.** Solo actualizar la versión de la dependencia (Android) o del
paquete (iOS).

### Puntos a revisar, aunque no rompan la compilación

- **iOS — remontar la cámara al volver del preview.** Si tu app vuelve a la pantalla de
  grabación (el típico "Volver a grabar video"), tiene que **recrear** la vista del SDK. En iOS
  `makeUIViewController` se llama una sola vez por identidad, así que el estado interno de la
  cámara sobrevive y no se puede grabar de nuevo. La solución es cambiar la identidad al
  regresar:

  ```swift
  @Published var cameraSessionId = UUID()   // en el ViewModel

  Step5ViewControllerRepresentable(viewModel: viewModel)
      .id(viewModel.cameraSessionId)
  .onChange(of: viewModel.navigateToNextScreen) { isActive in
      if !isActive { viewModel.cameraSessionId = UUID() }
  }
  ```

  En Android no hace falta: Navigation Compose descarta la composición del destino que no está
  visible.

- **Visibilidad de `cameraTitle`.** Ahora aparece con el rostro encuadrado y no antes. Conviene
  una pasada visual, y mover a un encabezado propio cualquier texto que sirviera de título de
  pantalla.

- **Desafío de profundidad.** Si tus `dia_type` incluyen `pol_depth`, la pantalla de grabación
  se ve distinta a partir de esta versión. Vale la pena probar los dos modos:
  `automaticReadingEnabled = true` (sin botón, arranca al capturar el rostro) y `false` (botón
  tipo "Estoy listo"); conviene también cambiar la etiqueta del botón en ese caso.

- **`in_data` sin `POL_VIDEO`.** Si tu app asume que siempre hay video, revisá el paso posterior
  a la selfie: cuando el DIA no pide `POL_VIDEO`, el commit va ahí.

---

## [1.5.6] — 2026-08-07

> **No requiere cambios de código.** Correcciones de comportamiento en la captura de documento de
> **Android**, ninguna con firmas nuevas y ninguna que endurezca un criterio de validación. Las tres
> salieron de los datos que dejó el diagnóstico de la 1.5.5, no de poder reproducir el problema: el
> caso del obturador trabado nunca se reprodujo a pedido.

### Corregido

- **Android: si el HAL de la cámara no respondía al obturador, la pantalla de captura quedaba
  trabada para siempre.** Hay equipos donde `takePicture` **no invoca ninguno de sus dos
  callbacks**: ni `onCaptureSuccess` ni `onError`. Confirmado en un **Samsung S24** con el log de
  diagnóstico —la solicitud salió y la línea del callback nunca llegó— y es el mismo síntoma que se
  reportó en un Vivo X200 Pro. Como el respaldo del screenshot vivía dentro de `onError`, tampoco se
  activaba: no había ninguna salida y el usuario tenía que cerrar la pantalla.
  - Ahora hay un **watchdog de 4 s** por intento: si no llega respuesta, se reintenta una vez y,
    agotados los intentos, se cae al screenshot del preview. Es de menor calidad —por eso se dejó de
    usar como camino principal en la 1.5.0— pero es preferible a una pantalla trabada, y cada paso
    de la escalada queda en el log.
  - Los 4 s son holgados a propósito: en el S24 una captura sana responde en **340 ms** con
    `lowLightBoostEnabled = false` y en **457-463 ms** con `true`, así que el watchdog no se dispara
    en el camino feliz ni en equipos lentos.
  - **`reinicios=0` en el caso que falló**, o sea que la detección se mantuvo válida sin una sola
    interrupción y el problema no estaba ni en el criterio de validación ni en el autofoco
    (`foco=OK`). El diagnóstico remoto es lo que permitió descartarlos.

  El formato de las líneas de captura queda así:

  ```
  doc captura: dia=<diaId> solicitada intento=N/2 framesValidosSeguidos=… reinicios=… foco=… modoCaptura=…
  doc captura: dia=<diaId> SIN RESPUESTA del HAL en 4000ms intento=N/2
  doc captura: dia=<diaId> callback=+NNNNms via=takePicture|respaldo|respaldo-timeout intento=N foco=…
  ```
- **Android: se podían disparar dos capturas para el mismo documento.** El disparo vive en un
  `LaunchedEffect` keyed por el estado de la detección, así que la secuencia
  válido → no válido → válido lo relanzaba y volvía a llamar `takePicture` con una captura todavía
  en vuelo: dos fotos escribían los mismos dos archivos y `onResult` se invocaba dos veces. Ahora la
  primera foto que se procesa gana y las demás se descartan con una línea en el log.
- **El SDK imprimía cada línea de log duplicada.** `Napier.base(DebugAntilog())` se llamaba en el
  `init` de `DigiYoCore` **y** en el de `DigiYo`, que hereda del primero: quedaban dos `Antilog`
  registrados. Afectaba a todas las apps integradas.

### Diagnóstico

- **`doc resumen` agrega `intentosCaptura`, `timeoutCaptura` y `modoCaptura`**, para poder separar
  en el campo una captura sana de una recuperada por el watchdog sin tener que reproducir nada.
- **El resultado del autofoco periódico también se registra.** Antes solo se instrumentaba el foco
  por detección, que no se dispara cuando el encuadre ya es válido: en las sesiones donde la cédula
  entra en válido de inmediato el diagnóstico reportaba `foco=SIN_DATO`, que se confunde con "no
  enfocó".

---

## [1.5.5] — 2026-08-07

> **No requiere cambios de código.** No hay firmas nuevas: son tres correcciones de equipos
> puntuales más diagnóstico. En iOS, el arreglo del encuadre **solo puede aflojar el criterio,
> nunca endurecerlo**, así que ningún equipo que hoy valida bien cambia de comportamiento; en
> Android, el arreglo del autofoco no toca la validación, solo deja de reiniciar el enfoque en cada
> frame.
>
> Los parámetros `requireFaceFraming` y `lowLightBoostEnabled` siguen siendo los de la 1.5.3: esta
> versión no toca la interfaz pública.

### Corregido

- **Android: la captura automática del documento demoraba o no llegaba a ocurrir en algunos
  equipos** (reportado en un Vivo X200 Pro). El autofoco sobre el objeto detectado se disparaba
  **dentro del callback del analizador**, sin throttle: 15 a 30 acciones de foco por segundo. Y en
  CameraX cada `startFocusAndMetering` cancela la anterior y reinicia el barrido de AF desde cero,
  así que el foco quedaba "cazando" de forma permanente. Los tres efectos se realimentaban: preview
  borroso → el detector parpadea más → se reinicia la ventana de estabilidad del disparo; y
  `takePicture` en `CAPTURE_MODE_MAXIMIZE_QUALITY`, que espera la convergencia de 3A antes de
  obturar, agotaba su timeout interno.
  - Ahora el enfoque por detección respeta un intervalo mínimo de 2 s y **las mismas dos guardas
    que el ciclo de autofoco periódico ya usaba**: no se re-enfoca cuando el encuadre ya es válido
    —re-disparar el AF justo antes de obturar era lo que trababa la convergencia— ni cuando el
    usuario acaba de enfocar con un toque.
  - Es el mismo criterio que documenta `CENTER_FOCUS_CANCEL_MS` desde la 1.5.0 para el A04
    ("re-disparar el foco sin pausa lo mantiene cazando foco"), aplicado también al analizador.
  - **En iOS no aplica**: el ciclo de foco es distinto.
- **iOS: en equipos con cámara frontal de campo visual angosto el encuadre era inalcanzable.** El
  criterio de tamaño compara el ancho del rostro contra el del óvalo, que es una fracción fija de
  la pantalla. Pero el ancho de escena que abarca una cámara a una distancia `d` es
  `2·d·tan(fov/2)`, así que un equipo con FOV más angosto muestra el mismo rostro **más grande** a
  la misma distancia física, y el usuario tenía que alejarse más de lo que llega el brazo.
  - Medido: un **iPhone XR reporta 61.16°** contra los **73.7° de un iPhone 14**. El factor
    geométrico da 1.27 y el cociente entre los anchos de rostro medidos en los dos equipos fue
    1.23 — la predicción se cumple con un 3 % de diferencia.
  - Ahora el umbral se **normaliza por el campo visual** del formato activo:
    `umbral = 0.90 × tan(73.7°/2) / tan(fov/2)`. En el XR queda en 1.14 y el encuadre se logra a
    la misma distancia física que en un equipo de referencia.
  - **Solo puede aflojar, nunca endurecer** (el factor tiene mínimo 1.0), así que ningún equipo
    que hoy valida bien cambia de comportamiento. Tiene tope en 1.35 (≈57° de FOV) y se ignora si
    el FOV informado está fuera de 40–100°.
  - En **Android no aplica**: el campo visual no está disponible por la misma API y el criterio ya
    está calibrado con ML Kit. `utils.evaluateFaceOvalFraming` recibe el factor como parámetro
    opcional (`maxWidthFactor`, por defecto `1f`), así que el comportamiento en Android es
    idéntico al de la 1.5.x.
- **iOS: el rect del rostro se construía invertido.** `getFaceBounds` mapeaba las coordenadas
  normalizadas de Vision con una función que invierte los dos ejes (para espejar la cámara
  frontal), así que la esquina que se tomaba como superior izquierda era en realidad la inferior
  derecha: el rect salía con `left > right` y `top > bottom`, y su ancho y alto eran **negativos**.
  La validación del encuadre no se veía afectada porque normaliza el rect antes de usarlo, pero
  cualquier otro consumidor de `getFaceBounds` —y el log de diagnóstico— recibía valores
  inservibles.

### Diagnóstico

- **Android, captura de documento:** tres líneas nuevas con tag `digiyo`, pensadas para
  diagnosticar a distancia los equipos que no tenemos —igual que se hizo con el `camara iOS` del
  campo visual—. No cambian ningún comportamiento.

  ```
  doc camara [dia=<diaId>]: equipo=<fabricante> <modelo> (Android NN) camara=<id> minFoco=<cm|FOCO_FIJO>
              focal=<mm> sensor=<mm> modosAF=[…] zoom=… | modoCaptura=QUALITY|LATENCY
              resAnalisis=1280x720 resCaptura=2048x1536 marco=[l,t,r,b] anchoMarco=…
              tolerancia=… umbralArea=0.5 vista=WxH

  doc encuadre: dia=<diaId> estado=… dentro=… areaRel=… umbralArea=0.5 marco=[…] anchoMarco=…
                box=[…] anchoBox=… framesValidosSeguidos=… reinicios=… foco=OK|FALLO|CANCELADO

  doc captura: dia=<diaId> solicitada framesValidosSeguidos=… reinicios=… foco=… modoCaptura=…
  doc captura: dia=<diaId> callback=+NNNNms via=takePicture|respaldo foco=…
  ```

  - **`minFoco`** es la distancia mínima de foco de la cámara que eligió CameraX, convertida a cm
    desde las dioptrías que informa Camera2 (`FOCO_FIJO` = lente sin autofoco). Los equipos con
    sensor grande no enfocan de cerca, y el criterio de área obliga a acercar la cédula: si la
    distancia necesaria queda por debajo de `minFoco`, ese equipo **no puede** enfocar el
    documento por más intentos que haga.
  - **`reinicios`** cuenta cuántas veces se cortó una racha de frames válidos. El marco se pinta
    del color de validado con **un** frame válido, mientras que la captura exige que el estado se
    mantenga válido durante toda la ventana de espera —cualquier frame que salga lo reinicia desde
    cero—. Si un cliente reporta que el marco cambia de color y no captura, y este contador sube
    mientras `framesValidosSeguidos` se queda bajo, la causa es el parpadeo de la detección.
  - **`foco`** registra el resultado real del autofoco (`OK` / `FALLO` / `CANCELADO`). Hoy **no
    condiciona la captura**: es el dato previo necesario para poder condicionarla. Mientras el
    foco se re-disparaba en cada frame el resultado era siempre `CANCELADO` y el foco era
    inobservable.
  - **`callback=+NNNNms`** mide cuánto tarda el HAL en responder al obturador, que es lo que
    separa una demora de convergencia de 3A de un problema del criterio de validación.
  - Todas las líneas locales llevan `dia=<diaId>` (o `dia=sin-dia` si la pantalla se abrió antes de
    que existiera un DIA), para poder cruzar un logcat con lo que quedó registrado del lado del
    servidor. El `LogData` remoto ya traía el `diaId` como campo propio. Se resuelve **una vez por
    pantalla**: leerlo cuesta un acceso a Realm y el log de encuadre corre por frame.
  - El log de encuadre se emite en los cambios de estado y cada 15 frames, para no inundar el
    logcat.
- **Los dos eventos clave se envían también al backend**, por el endpoint de logs que el SDK ya
  tenía (`DigiYoCore.log` → `POST /idb-logging/log`), así que un caso soportado se puede
  reconstruir **sin pedirle un logcat al usuario final**. Llegan con el `diaId`, el `partnerId`, el
  `deviceId` y los timestamps que resuelve el core.
  - `type=doc-camara`, `location=DocumentCameraView`, `subLocation=<tipo de documento>`: al abrir
    la pantalla, con las características de la cámara.
  - `type=doc-resumen`: **al cerrar la pantalla, haya capturado o no**. Es el que importa: el caso
    que no se podía diagnosticar de ninguna otra forma es el del usuario que abandona sin lograr la
    captura, porque ahí no llegaba ningún evento al servidor.

    ```
    doc resumen: dia=<diaId> capturo=false estadoFinal=VALID duracionMs=24310 framesAnalizados=486 fps=20.0
                 framesValidosSeguidos=3 reinicios=17 foco=OK callbackCapturaMs=-1
                 modoAutomatico=true | ultimoEncuadre: estado=VALID dentro=true areaRel=0.55 …
    ```

    `fps` está para poder leer el resto: la ventana de estabilidad del disparo se mide en
    milisegundos pero se consume en frames, así que sin los fps no se sabe cuántos frames seguidos
    hacían falta. `callbackCapturaMs=-1` significa que el HAL nunca respondió al obturador.
  - Son **dos requests por pantalla de documento**, no uno por frame: el log de encuadre por frame
    queda solo en el logcat. El envío es fire-and-forget en el scope del core, así que sobrevive al
    cierre de la pantalla.

- El log del SDK (tag `digiyo`) ahora incluye el **cociente** entre el ancho del rostro y el del
  óvalo, junto con el umbral, en las dos plataformas:

  ```
  encuadre: dentro=false tamañoOK=false ratio=1.12 umbral=1.14 (base=0.9 factorFov=1.27) | ovalo=[…] ancho=579 | rostro=[…] ancho=650
  ```

- En **iOS** se agregó además una línea por pantalla con los datos de la cámara, que son los que
  explican por qué en algunos modelos el rostro nunca "entra" en el óvalo: campo visual del
  formato activo, resolución del buffer que analiza Vision, y tamaños del preview y de la vista.

  ```
  camara iOS: fov=…° formato=WxH (aspecto=…) | preview=WxH | vista=WxH | umbralBase=0.9 factorFov=… umbralEfectivo=… fovReferencia=73.7 infladoRostro=1.3
  ```

---

---

## [1.5.3] — 2026-08-04

> **No requiere cambios de código.** Los dos cambios son **aditivos y no rompen
> compatibilidad**: las configuraciones conservan sus constructores anteriores, así que las apps
> ya integradas actualizan sin tocar código y **sin cambios de comportamiento**.

### Agregado

- **`VideoCameraConfig.requireFaceFraming`** (`Boolean`): permite desactivar el gate de encuadre
  de la grabación de video. **`true` por defecto**, es decir el comportamiento de la 1.5.x: en
  modo manual el botón se habilita recién con el rostro encuadrado en el óvalo, y en automático
  la grabación arranca ahí. Con `false` el encuadre deja de condicionar el disparo —en manual el
  botón está habilitado desde el arranque, y en automático se graba en cuanto se detecta un
  rostro a cualquier distancia—.
  - **La etiqueta del óvalo depende de este parámetro.** Con `true` se dibuja siempre: el texto
    que pase la app en `challengeTexts.ovalLabelText` o, si no lo definió, el `"ALÉJESE"` del SDK.
    Con `false` **no se dibuja**, porque si el encuadre no condiciona el disparo pedirle al
    usuario que se aleje no sirve de nada. El óvalo sí se sigue mostrando como guía.
  - **Ojo si tu app pasaba `ovalLabelText = null` para ocultar la etiqueta**: ahora eso muestra
    el texto por defecto. La forma de ocultarla es `requireFaceFraming = false`.
  - Resuelve el caso de los equipos con cámara frontal de campo visual angosto (un iPhone XR es
    el de referencia), donde el rostro ocupa más del encuadre a la misma distancia física y el
    usuario no llega a alejarse lo suficiente: el gate lo dejaba trabado sin poder grabar.
- **`lowLightBoostEnabled`** (`Boolean`) en `DocumentCameraConfig`, `SelfieCameraConfig` y
  `VideoCameraConfig`: permite apagar la mejora de captura para poca luz de **Android**, que
  desde la 1.5.0 era fija. **`true` por defecto**, es decir el mismo comportamiento con el que se
  publicó la 1.5.x: exposición aclarada (AE bias) y, en las fotos, captura de máxima calidad. Con
  `false` la captura se hace con latencia mínima y sin corrección de exposición, algo útil para
  comparar capturas en un dispositivo puntual.
  - En **iOS se ignora**: la implementación es específica de CameraX.

> **Nota de compatibilidad iOS:** las tres configuraciones mantienen sus constructores **sin**
> los parámetros nuevos, porque la interfaz Objective-C que consume Swift no admite valores por
> defecto y un campo nuevo cambiaría el selector. Las apps iOS no tienen que tocar nada, y los
> constructores de compatibilidad conservan los valores que replican el comportamiento actual.
> Al retirarlos (2.0.0) se avisará acá.
>
> `VideoCameraConfig` expone un `init` por cada **prefijo** de la firma: hasta `challengeTexts`,
> hasta `lowLightBoostEnabled`, o completa. Es decir que en Swift se puede omitir un **sufijo** de
> parámetros, pero **no** uno del medio: para pasar `requireFaceFraming` hay que enumerar también
> `lowLightBoostEnabled`, aunque en iOS ese parámetro se ignore. No hay forma de evitarlo: un
> constructor que termine en `requireFaceFraming: Boolean` choca en Kotlin con el que termina en
> `lowLightBoostEnabled: Boolean`, porque tienen la misma cantidad de parámetros y los mismos
> tipos. Ver "iOS: cómo omitir los parámetros nuevos" en el README.

---

## [1.5.1] — 2026-07-30

Versión de **compatibilidad**: recupera las firmas públicas que la 1.5.0 había cambiado sin
avisar y corrige tres defectos de esa misma versión.

> **Si venís de la 1.5.0 y tu app dejó de compilar, esta versión lo resuelve sin que toques
> código.**

### Agregado

- **`sendImageAysnchronously` vuelve a existir**, como alias `@Deprecated` de
  `sendImageAsynchronously`. La 1.5.0 corrigió el error de tipeo del nombre, pero en Swift el
  nombre viejo forma parte del selector exportado, así que renombrarlo rompía la compilación de
  las apps ya integradas. Usá `sendImageAsynchronously` en código nuevo; el alias se retirará en
  la 2.0.0.
- **`InDataConfigModel` recupera su constructor sin `polDepth`**, además del que lo incluye.
- **`VideoCameraConfig` expone cuatro constructores**, uno por cada firma publicada: la previa a
  la 1.4.5, la que agrega `showDetectedFaceOval`, la que agrega `overlayDimAlpha` y la que
  agrega `challengeTexts`. Así ninguna app tiene que enumerar parámetros nuevos para actualizar.

  > **Por qué hay varios constructores en lugar de valores por defecto:** Swift consume el
  > framework a través de su interfaz Objective-C, que **no admite valores por defecto**. Cada
  > parámetro agregado a una data class cambia el selector y rompe la compilación del cliente.
  > Cuando estos constructores se retiren (2.0.0) se avisará en este archivo.

### Corregido

- **La mejora de iluminación de Android no siempre se aplicaba.** `bindToLifecycle` es
  asíncrono: si la cámara todavía no estaba abierta, la corrección de exposición se descartaba
  en silencio y la captura salía sin ella. El resultado dependía del *timing* y no del equipo, y
  el síntoma era que **dos apps con el mismo dispositivo y la misma versión del SDK capturaban
  con iluminación distinta**. Ahora se espera a que la cámara esté lista.
- **El botón de grabar no respondía con `CaptureButtonBehavior.DisplayLoadingOnShoot`.** Al
  quedar el rostro encuadrado el botón se convertía en spinner: se veía habilitado, pero en modo
  *loading* no tiene acción y el toque no hacía nada.
- **El SDK reportaba al backend una versión incorrecta** en `ADDITIONAL_INFO.digiyo_version`. La
  tarea que genera la constante de versión no declaraba la versión como entrada, así que al
  subirla se reportaba UP-TO-DATE y quedaba la anterior.

---

## [1.5.0] — 2026-07-29

Release centrada en la estabilidad y el rendimiento de las cámaras en iOS, la personalización de
la pantalla de grabación de video y el soporte de flujos que dependen del `dia_type`.

> **Atención:** esta versión **sí cambió firmas públicas** (ver [Cambios
> incompatibles](#cambios-incompatibles)). La **1.5.1** repone todas esas firmas, así que si vas
> a actualizar conviene ir directo a la 1.5.1.

### Agregado

- **`VideoCameraConfig.challengeTexts`** (`VideoChallengeTexts`): personaliza los dos textos que
  el SDK dibuja sobre la cámara durante la grabación.
  - `ovalLabelText`: etiqueta encima del óvalo, **`"ALÉJESE"` por defecto**. Se muestra mientras
    el rostro no está encuadrado y desaparece junto con el óvalo.
  - Texto de grabación, elegido automáticamente según el desafío que devolvió `createDia` en
    `in_data.POL_VIDEO.config`: `fingerRecordingText` para `versus_array` (el `%d` se reemplaza
    por la cantidad de dedos del array), `depthRecordingText` para `pol_depth`, y un campo por
    cada `live_validations`. **Todos vacíos por defecto**: si la app no define un texto, el SDK
    no dibuja ningún mensaje durante la grabación.
- **`VideoCameraConfig.showDetectedFaceOval`** (`Boolean?`): dibuja u oculta el óvalo del rostro
  detectado, además del óvalo guía.
- **`VideoCameraConfig.overlayDimAlpha`** (`Float?`): opacidad del fondo translúcido que rodea
  al óvalo guía.
- **`SuccessAlertConfig.imageBase64`** (`String?`): imagen personalizada para el modal de éxito,
  codificada en Base64.
- **Desafío de prueba de vida 3D / profundidad**, activado por `pol_depth` en
  `in_data.POL_VIDEO.config`. `InDataConfigModel` incorpora el campo `polDepth` y
  `LiveValidationsText` el texto `depthCheck`.
- **Enfoque por toque (tap-to-focus)** en la captura de documentos en Android. No requiere
  configuración.
- **Utilidades públicas**, por si hace falta replicar el criterio del SDK en una interfaz
  propia: `utils.guideOvalRect` (geometría del óvalo guía), `utils.evaluateFaceOvalFraming`
  (criterio de encuadre del rostro, con el modelo `FaceOvalFraming`) y
  `utils.resolveVideoHelpText` (resolución del texto de ayuda).

### Cambiado

- **Android: mejora de captura con poca luz, siempre activa.** El SDK sube la compensación de
  exposición de la cámara (+1.5 EV en la trasera, +3.0 EV en la delantera) y usa el modo de
  máxima calidad al tomar fotos. Apunta a ambientes con poca luz y a equipos de gama baja, donde
  la cédula salía oscura o borrosa. **No es configurable y no requiere ninguna acción.** Solo
  afecta el brillo: no cambia la geometría del rostro, así que la detección y el liveness del
  óvalo se comportan igual. En iOS no aplica.

  > En esta versión la mejora no siempre llegaba a aplicarse; se corrigió en la 1.5.1.
- **`CaptureModeConfig.overwriteDefaultTextWith` en `null` ahora equivale a `""`.** Si no se
  define un texto (y tampoco `customLiveValidationsText`), la caja de ayuda debajo del óvalo
  **no se muestra**. Antes el SDK imponía el texto
  `"Mantén tu cara dentro del óvalo y levante %d dedo(s)"`. Si dependías de ese texto, pasalo
  explícitamente.
- **Se vaciaron dos mensajes por defecto del overlay de video.** En
  `VideoStatusMapper.DEFAULT_MESSAGE_MAP`, `NO_CENTER` (era `"Centre su rostro"`) y `RECORDING`
  (era `"Grabando..."`) pasaron a `""`, así que ya no se dibujan. Va en línea con el rediseño:
  cuando el rostro no está centrado la guía es el propio óvalo, y durante la grabación el
  indicador es el REC con el contador. Si tu app los necesita, se pasan explícitamente por
  `customLiveValidationsText` / `overwriteDefaultTextWith`. Los mapas de documento y selfie no
  cambiaron.
- **Rediseño del overlay de grabación de video.** Se eliminó el recuadro que rodeaba al óvalo:
  queda solo el óvalo sobre el fondo translúcido, con el mismo tratamiento visual que la cámara
  de selfie. La guía (óvalo, fondo y texto de ayuda) desaparece cuando el rostro queda encuadrado
  y reaparece si se sale.
- **Botón de grabación según el modo de captura.** Con
  `captureModeConfig.automaticReadingEnabled = false` el botón se muestra siempre, deshabilitado
  hasta que el rostro queda encuadrado. Con `true` no se muestra nunca y la grabación arranca
  sola. Durante la grabación ya no se ejecuta ninguna validación de encuadre.
- **Colores de la pantalla de grabación.** El marco del óvalo usa `colorScheme.accentColor`
  mientras se busca el rostro y `colorScheme.successColor` al quedar encuadrado. El fondo de la
  etiqueta sobre el óvalo usa `colorScheme.successColor`, con letras blancas.
- Se quitó el marco interno que intentaba detectar la cédula dentro del marco fijo, en ambas
  plataformas: parpadeaba y no aportaba información al usuario.
- **Las fotos en Android se guardan como JPEG (calidad 90) en lugar de PNG.** Los archivos ya se
  llamaban `.jpg`, pero se escribía PNG: una foto de sensor completo pesaba decenas de MB, su
  compresión tardaba segundos en equipos de gama baja e inflaba la subida al backend. Si tu app
  post-procesa esos archivos asumiendo PNG, hay que ajustarlo.
- El marco del preview de la imagen capturada ya no depende de la resolución en píxeles de la
  foto: para imágenes horizontales ocupa todo el ancho disponible y la imagen se escala hasta
  llenarlo. iOS y Android muestran el mismo resultado.
- El envío no cambió: la imagen de la cédula se sube completa tal como se capturó, y la versión
  recortada se envía únicamente como `CROPPED_CI_PY_FRONT` / `CROPPED_CI_PY_BACK` cuando el DIA
  la requiere en su `in_data`.

### Cambios incompatibles

Ninguno de estos se anunció en su momento; todos se revirtieron o repusieron en la **1.5.1**,
salvo donde se indica.

- **`sendImageAysnchronously` se renombró a `sendImageAsynchronously`.** En Swift el nombre viejo
  forma parte del selector, así que la compilación de las apps integradas fallaba. Repuesto como
  alias en la 1.5.1.
- **`InDataConfigModel` cambió de constructor** al agregar `polDepth`. Repuesto en la 1.5.1.
- **`VideoCameraConfig` cambió de constructor** al agregar `showDetectedFaceOval`,
  `overlayDimAlpha` y `challengeTexts`. Repuesto en la 1.5.1.
- **Se quitaron `LiveValidationOptions.lookToTheSide` y `LiveValidationsText.lookToTheSideText`**,
  agregados en la 1.4.5. El desafío "mirar hacia un lado" se dio de baja y `LiveValidationsText`
  pasó a exponer `depthCheck` en su lugar. **Esto no se repuso**: si tu app los usaba, hay que
  quitar esas referencias.
- **`VideoCameraConfig.addValidationsTextIfNeeded` agregó el parámetro `customChallenge`.**
- **`cropImage` (iOS) agregó los parámetros `viewCropRect` y `viewSize`.**

### Corregido

- **iOS: el rostro nunca se detectaba dentro del óvalo en la grabación de video** cuando la
  lectura era manual y el desafío no era de profundidad (por ejemplo `versus_array`). La salida
  de análisis de la cámara no se agregaba a la sesión en ese caso, así que el detector no
  recibía un solo frame y el botón de grabar no se habilitaba a ninguna distancia.
- **iOS: el marco detector de la cédula parpadeaba** y la línea superior saltaba, a diferencia de
  Android. Se estabilizó con reuso del handler de secuencia, tolerancia a frames perdidos,
  filtros de confianza y suavizado de esquinas.
- **iOS: el preview de la cédula no aplicaba el recorte** y quedaban espacios alrededor. Se
  corrigió el mapeo de coordenadas de la vista a la imagen y el recorte de la foto.
- **Android: el preview de la cédula podía verse rotado 90°** en algunos equipos. La orientación
  se resuelve por EXIF, con respaldo en la rotación reportada por la cámara y forzado a retrato.
- **Android: la captura de cédulas era poco efectiva y salía borrosa en equipos de gama baja.**
  Se ajustaron la resolución y el enfoque para equilibrar las distintas gamas (verificado en
  Pixel 9, Samsung S24 y Samsung A04).
- **Error `"InData no encontrado"` al iniciar el flujo** con `dia_type` que no incluyen todos los
  pasos. Se agregaron logs de diagnóstico en `getInData` con la clave solicitada y las
  disponibles.
- **Time-out en la subida de imágenes y videos.** Ahora hay un time-out por request —60 s para
  imágenes, 120 s para videos— en lugar del valor global del cliente HTTP, que cortaba subidas de
  video legítimas en conexiones lentas. También se mejoró el mensaje de time-out de `getDia`.
- **`OutOfMemoryError` al enviar fotos.** El plugin de logging de red buffereaba el cuerpo
  completo de cada request en memoria.

### Rendimiento

- **iOS: la cámara tardaba en abrir** en las pantallas de grabación de video y de selfie,
  mientras que al volver desde el preview aparecía al instante. La sesión de captura se
  configuraba en el hilo principal y en dos etapas, y al empezar a grabar se reconstruía en vivo.
  Ahora se configura una sola vez, completa, en un hilo de fondo. La apertura pasó a ser
  inmediata.
- **iOS: freeze en el instante de la captura de la selfie.** La detección de parpadeo, la
  codificación de la imagen y el guardado a disco corrían en el hilo principal; ahora corren en
  una cola de fondo dedicada.
- **iOS: la captura de selfie reconstruía la cámara en cada recomposición** (dispositivo, entrada,
  salida y sesión), lo que encarecía la apertura de la pantalla.
- iOS: se redujo el tiempo de cierre de la cámara al terminar de grabar, detectando el fin por
  duración máxima en lugar de esperar el time-out.
- iOS: se descartan los frames que llegan mientras el anterior aún se procesa, evitando
  acumulación y lag en la detección.
- El formato y el campo visual del sensor se mantienen constantes en iOS antes, durante y después
  de grabar. Antes cambiaban al iniciar la grabación, lo que desplazaba la calibración de la
  detección del rostro entre el primer intento y los reintentos.

### Seguridad

- **La API key ya no se escribe en el log del dispositivo.** El encabezado se sanitiza y el nivel
  de log de red pasó de `ALL` a `HEADERS`, con lo que tampoco se vuelcan las imágenes enviadas.

---

## [1.4.5] — 2026-07-07

### Agregado

- Desafío de prueba de vida **"mirar hacia un lado"**: `LiveValidationOptions.lookToTheSide`
  (`look_to_the_side` en el JSON) y `LiveValidationsText.lookToTheSideText`.

### Cambios incompatibles

- Los constructores de `LiveValidationOptions` y de `LiveValidationsText` pasaron de 7 a 8
  parámetros. En Swift eso cambia el selector, así que **las apps que instanciaban esas clases
  dejaban de compilar**.
- El desafío se dio de baja en la **1.5.0**, que volvió a quitar los dos campos.

---

## [1.4.4] — 2026-06-02

### Cambiado

- Se agregó el **identificador de dispositivo** a la información que el SDK recolecta y envía al
  backend. Sin cambios en la API pública.

---

## [1.4.3] — 2026-05-18

### Corregido

- **El texto por defecto de las cámaras no se tomaba** en algunos casos.

### Cambiado

- Se limpió el artefacto de iOS: se quitaron del paquete los símbolos de depuración (dSYM) que
  se habían incluido por error en la 1.4.2. Sin cambios en la API pública.

---

## [1.4.2] — 2026-04-22

Release de **documentación**. Sin cambios en la API pública ni en el comportamiento.

### Documentación

- Se documentaron en el README los modelos y configuraciones que faltaban:
  `DocumentCameraConfig`, `SelfieCameraConfig`, `VideoCameraConfig`, `ChallengeOverlayConfig`,
  `HelpConfig`, `HelpBulletpoint`, `MediaPreviewConfig`, `SuccessAlertConfig`,
  `ErrorAlertConfig`, `LiveValidationsText` y `DigiYoRGB`, cada uno con todos sus campos.
- Se completó la tabla de contenido y se corrigieron anclas y erratas.

---

## [1.4.1] — 2026-04-13

### Agregado

- **`getSubWorkflow`**: consulta los sub-flujos disponibles para el DIA.
- **`sendImage` con SubWorkflow automático**: nuevo parámetro `shouldRequestWorkflow`; cuando es
  `true`, el `onSuccess` devuelve además la lista de `SubWorkflow`.
- Documentación de los **modelos de datos** en el README: `DigiYoConfig`, `DiaModel`,
  `InDataEntryModel`, `DataRequireModel`, `InDataConfigModel`, `EnrollmentData`, `TaskModel`,
  `ResultModel`, `PolDetails` y `DigiYoError`.

---

## Versiones anteriores

Las versiones **1.4.0 y anteriores** se publicaron sin registro de cambios. El historial de
releases está disponible en la
[página de releases del repositorio](https://github.com/digiyoid/identiasdk/releases).
