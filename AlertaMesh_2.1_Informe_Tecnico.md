# Alerta Mesh 2.1 — Informe técnico de validación

**Fecha:** 11 de diciembre de 2026  
**Versión:** 2.1.0+3  
**Paquete Android:** `cl.uautonoma.radiomesh.radio_mesh`  
**Alcance:** corrección de entrega, mensajes directos, canales institucionales cifrados, eliminación de simulación, limpieza selectiva y actualización general.

## 1. Resultado

Se generó una APK release de validación para Android arm64, junto con el código fuente completo y una lámina de nueve vistas. La compilación final terminó correctamente, la integridad ZIP/APK y la firma APK v2 fueron verificadas, y las **58 pruebas permanentes** finalizaron sin fallos.

Esta versión es una **APK de validación firmada con certificado debug**, no una release de producción. Las pruebas automatizadas y las capturas no sustituyen la validación con teléfonos y radios físicas.

## 2. Cambios solicitados

| Solicitud | Implementación |
|---|---|
| Corregir «Sin confirmación» en mensajes que sí se envían | Una difusión aceptada se presenta como **«Enviado al canal · sin ACK colectivo»**. Ya no se clasifica como un directo pendiente de confirmación. Los mensajes 2.0 afectados se migran al cargar el historial. |
| Confirmar recepción efectiva | Un directo Meshtastic solo queda **«Confirmado por el destinatario»** cuando llega un ACK del destinatario esperado y dirigido al nodo local. Un NAK queda fallido; un timeout no se convierte en éxito; un ACK tardío puede actualizar el mensaje correcto. |
| Canal directo para todos | Cada nodo conocido permite abrir una conversación directa. Meshtastic usa `wantAck`; MeshCore Companion usa el comando oficial `0x02` y el prefijo de seis bytes de la clave pública del contacto. |
| Canales cifrados entre instituciones | Meshtastic permite crear canales secundarios con PSK aleatoria de 32 bytes, `AdminMessage.setChannel` y rol `SECONDARY`. Se genera una invitación oficial aditiva `?add=true` para incorporar otra institución desde la aplicación oficial Meshtastic. |
| Quitar modo simulación | Se eliminaron el modo y sus accesos de producción. Los dobles BLE permanecen exclusivamente en `test/` y no generan actividad en la aplicación instalada. |
| Limpiar al reconectar | Se añadió una preferencia persistente, desactivada por defecto. Al establecer una nueva conexión puede borrar los mensajes locales y cancelar esperas de ACK pendientes. No elimina canales, claves, protocolo, tema ni emparejamiento. |
| Borrar historial del canal general | El borrado selectivo elimina únicamente `channel:0`. También puede borrarse la conversación activa sin afectar las demás. |

## 3. Semántica de entrega

| Situación | Estado mostrado |
|---|---|
| Difusión Meshtastic aceptada | «Enviado al canal · sin ACK colectivo» |
| Directo Meshtastic con ACK válido | «Confirmado por el destinatario» |
| Directo Meshtastic aceptado, todavía sin ACK | «Aceptado · sin ACK del destinatario» |
| Directo MeshCore aceptado por firmware | «Aceptado por firmware · sin ACK extremo» |
| NAK o escritura rechazada | Fallo |
| Mensaje entrante | «Recibido» |

Una escritura BLE correcta, una difusión aceptada o `MSG_SENT` no demuestran recepción colectiva ni recepción extremo a extremo. No se añadió retransmisión automática desde el teléfono.

## 4. Conversaciones y canales institucionales

Los historiales se separan mediante identificadores estables:

- Canal general: `channel:0`.
- Canal secundario: `channel:<índice>`.
- Directo: `direct:<nodeNum>`.

El índice de canal se conserva en la persistencia y en el envío. La recepción clasifica cada mensaje por canal y destino, evitando mezclar conversaciones.

Para crear un canal institucional:

1. El nodo Meshtastic debe estar conectado y sincronizado.
2. La aplicación busca una ranura libre entre 1 y 7; el canal general no se modifica.
3. El nombre debe ocupar entre 1 y 11 bytes UTF-8.
4. La PSK se genera con `Random.secure()` y contiene 32 bytes.
5. La operación solo se acepta si el nodo local devuelve el ACK administrativo correspondiente. Un ACK ajeno, un NAK o un timeout no confirman éxito.
6. La invitación puede copiarse únicamente por acción expresa. Contiene una credencial y debe compartirse por un medio seguro.

La PSK no se expone en el modelo público de canal. El enlace de invitación no se guarda en preferencias ni se incluye en registros. Después de cerrar el diálogo, Alerta Mesh no puede recuperarlo.

## 5. Mejoras adicionales

- Sincronización estricta antes de habilitar la operación real.
- Escrituras BLE serializadas y con respuesta.
- Cola MeshCore estrictamente secuencial, con una operación pendiente.
- Deduplicación acotada por protocolo, nodo, paquete y canal.
- Cancelación segura de ACK y administraciones pendientes al desconectar o disponer componentes.
- Selección inmediata del canal recién confirmado.
- Panel de opciones desplazable y adaptación a 320 × 800.
- Tipografía e iconos locales, sin descargas en tiempo de ejecución.
- Indicadores de batería, voltaje, RSSI y SNR sin derivar autonomía o frecuencia cuando el firmware no las informa.
- Corrección del fondo `Material` del interruptor de limpieza.
- Corrección del ciclo de vida del diálogo de creación: su `TextEditingController` pertenece ahora al estado del widget y se libera al desmontarlo, evitando uso posterior durante la animación de cierre. El contenido del diálogo también es desplazable.

## 6. Verificación realizada

| Comprobación | Resultado |
|---|---|
| Pruebas permanentes | **58 de 58 superadas** |
| Arnés temporal de documentación visual | 7 pruebas y 9 imágenes generadas sin excepciones |
| Regresiones responsive | Portada, vinculación y tres pestañas a 320 × 800 |
| Análisis estático | Sin errores ni advertencias; 44 avisos informativos de estilo/deprecación |
| Compilación release final | Correcta; compilación incremental final de 51,1 segundos |
| Integridad del contenedor APK | Sin errores |
| Firma APK | Esquema v2 verificado; un firmante |
| Arquitectura | Exclusivamente `arm64-v8a` |
| ZIP fuente | 266 archivos; integridad correcta |
| Bindings Meshtastic | 84 archivos Dart |
| Contenido excluido del ZIP | `.git`, cachés, builds, logs, claves, `local.properties`, `.env` y arnés temporal |

La cobertura incluye difusión, directos, ACK/NAK, ACK tardío, ACK ajeno, administración de canales, PSK e invitación, directos MeshCore `0x02`, índice de canal, respuestas `OK`/`MSG_SENT`, historiales separados, borrado selectivo, limpieza al reconectar y ciclo de vida del diálogo.

## 7. Entregables e integridad

### APK

- **Archivo:** `AlertaMesh_2.1_Validacion_arm64.apk`
- **Tamaño:** 19.974.061 bytes
- **SHA-256:** `ad73683ef79050f2e70ee8abbe06fe583a445c0781e0c622d1903f149bda3c49`
- **Versión:** `2.1.0`
- **Código:** `3`
- **SDK mínimo:** 24
- **SDK objetivo y compilación:** 36
- **Bibliotecas nativas:** solo `lib/arm64-v8a/`
- **Certificado:** `C=US, O=Android, CN=Android Debug`
- **SHA-256 del certificado:** `960fa9a7a4437480cd19fc43d90a017c0f7e605b9e2e8c2bf4cac01bfa93444e`

### Código fuente

- **Archivo:** `AlertaMesh_2.1_Codigo_Fuente.zip`
- **Tamaño:** 1.198.218 bytes
- **SHA-256:** `9896ea295268b2123d54bc7ec5f6d1624bac4a77b0bf65dfb20fa19064d1284f`
- **Carpeta raíz interna:** `AlertaMesh_2.1/`

### Lámina visual

- **Archivo:** `AlertaMesh_2.1_Vistas.png`
- **Dimensiones:** 1500 × 2910 píxeles
- **Tamaño:** 680.677 bytes
- **SHA-256:** `9a77a074818cb55a170996a8c48aca8ca84a119f8cedb8c2226fd675e0333bd3`
- Las imágenes contienen datos ficticios fijos y no acreditan actividad de radio real.

## 8. Instalación y firma

La APK 2.0 tenía certificado SHA-256 `134cd4d8170265e59d9e7c79839348aadc4ea2a351c846352d4c51c4d190b03d`, distinto del certificado de esta compilación. Por tanto, **Android puede rechazar la actualización directa desde 2.0** por incompatibilidad de firma.

Si el dispositivo todavía tiene instalada 2.0 y Android rechaza la actualización:

1. Considere que desinstalar la versión anterior eliminará sus datos locales, incluido el historial almacenado por la aplicación.
2. Desinstale 2.0 únicamente después de aceptar esa pérdida o preservar externamente la información que necesite.
3. Instale la APK 2.1 y conceda los permisos Bluetooth/ubicación que solicite Android.
4. Vuelva a emparejar y sincronizar el nodo.

No debe reutilizarse el certificado debug como identidad de distribución. Para producción se requiere una clave propia, protegida y estable entre versiones.

## 9. Validación física pendiente

Antes de declarar compatibilidad operativa plena se recomienda ejecutar este banco de pruebas:

1. Teléfono Android físico arm64 y nodos WisBlock compatibles.
2. Meshtastic: emparejamiento, handshake, reconexión, canal general, directo con ACK/NAK, ACK tardío y pérdida de cobertura.
3. Creación de canal institucional, timeout/NAK administrativo e invitación aceptada por otra institución mediante la aplicación oficial Meshtastic.
4. Separación de historiales y persistencia del índice de canal tras reiniciar la aplicación.
5. Borrado del general, borrado de una conversación y limpieza opcional al reconectar, verificando que canales y preferencias sobreviven.
6. MeshCore Companion: sincronización, contactos, directos, canal, batería y mensajes pendientes.
7. Mensajes UTF-8 y largos, ráfagas, MTU, suspensión del teléfono, reinicio de radio y pérdida de enlace.
8. Región, frecuencia, potencia, antena, alcance y tiempo de aire conforme a la configuración y normativa local.

## 10. Límites conocidos

- La captura aportada de la versión anterior demuestra envío/recepción básica real con Meshtastic, pero no valida las nuevas funciones ni MeshCore.
- La creación de canales cifrados descrita en este informe es específica de Meshtastic. Esta revisión de MeshCore Companion no ofrece esa administración.
- `MSG_SENT` en MeshCore significa aceptación por firmware, no confirmación extremo a extremo.
- Los historiales se separan por conversación, pero todavía no por identidad del nodo local o instalación de firmware.
- El cifrado del payload no garantiza por sí solo cobertura, identidad, ocultamiento de metadatos o protección contra replay; esas propiedades dependen del firmware y deben ensayarse.
- El selector de protocolo no convierte firmware Meshtastic en MeshCore ni viceversa.
- La APK no es universal: no incluye `armeabi-v7a`, `x86` ni `x86_64`.

## 11. Entorno y procedencia

Entorno de compilación: Flutter 3.50.2, Dart 3.14.2, JDK 17.0.21.1, Android Gradle Plugin 9.1.1, Kotlin 2.4.10 informado por Flutter durante la build, Gradle 9.5.0, NDK 28.2.13676358 y Android SDK 36. Flutter emitió avisos preventivos sobre soporte futuro de AGP y Kotlin; no fueron errores de compilación y no se omitieron mediante flags de bypass.

Fuentes de referencia:

- Proyecto original `abrilp0/app_ALERTA_MESH`, revisión `b9b6d63408d0e4b9e79a0f1498bac155cb555605`.
- APK original SHA-256 `920bb331e5caa2f61d3047ecdac20d23c287770a65bac7bb85a24846ea5f56eb`.
- Meshtastic Protobufs, revisión `baf8ce972e8d13d7ff39aa0549e2b7c86b1b4f48`.
- Meshtastic Android, revisión `ed3d5a9743ae0d7596043c2a3ebe0f3d2c1a662e`, como referencia de administración e invitaciones.
- MeshCore, revisión `b407b58fab036da28ef822ba14d3f1436a3d6361`.
- MeshCore Python, revisión `8c77d63b06dda08886430f7859ac0fa26b4a5b11`.

El repositorio original se mantuvo intacto. Las licencias de componentes y de Plus Jakarta Sans se incluyen en el paquete fuente.
