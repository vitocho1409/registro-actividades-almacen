# Registro de actividades de almacén, sin cuentas corporativas

Sistema de captura de tiempos de trabajo para operarios de almacén que **no tienen
cuenta de Microsoft 365**, con los datos almacenados dentro del tenant de la
empresa.

Implementado en una empresa siderúrgica en Perú, noviembre de 2026. Sustituye un
Google Forms que vivía en la cuenta personal de Gmail del analista.

---

## El problema

Un almacén necesitaba saber en qué se iba el tiempo de su gente: qué actividad,
cuánto duró, sobre qué material. Lo venía registrando en un Google Forms conectado
a una hoja de cálculo, con un Apps Script que emparejaba inicios y cierres.

Dos problemas con eso:

1. **El formulario y la hoja vivían en una cuenta personal de Gmail.** Si esa
   cuenta caía, la empresa perdía el registro completo. Tres meses de datos
   colgando de una cuenta que no era de nadie en particular.
2. **El emparejamiento inicio/fin vivía en una hoja separada.** Un candado que se
   desincronizaba, gente trabada días enteros sin que nadie lo notara.

La empresa ya tenía Microsoft 365. La migración parecía obvia.

## La restricción que lo define todo

**Los operarios no tienen cuenta corporativa.** Registran desde su celular
personal, sin usuario, sin contraseña, sin licencia.

Eso descarta casi todo lo que uno pensaría primero:

| Opción | Por qué no |
|---|---|
| Power Apps | Exige inicio de sesión con cuenta M365 y licencia por usuario. No existe modo anónimo. |
| Microsoft Forms interno | Lo mismo: cuenta corporativa obligatoria. |
| Power Pages | Sí permite usuarios externos, pero es otro producto, otra licencia y bastante más que mantener. |
| Una cuenta compartida entre todos | Incumple los términos de licencia de Microsoft, expone el correo y el OneDrive de esa persona en N celulares, y destruye la trazabilidad por persona — que es justo lo que se quiere medir. |

Lo que sí funciona: **una página web pública servida por un flujo**, que escribe
en SharePoint usando la conexión del administrador.

## Arquitectura

```
Página web (flujo PAGINA, disparador HTTP anónimo)
   ↑ se arma leyendo los maestros de SharePoint
   ↓ fetch, sin recargar
Flujo HTTP     → valida → escribe en la lista
Flujo ESTADO   → devuelve en qué anda la persona y lo que lleva hoy
```

Tres flujos de Power Automate y tres listas de SharePoint. Nada más.

**El operario no necesita cuenta.** El flujo escribe con la conexión del
administrador, así que la lista puede estar **cerrada a solo propietarios** y el
sistema sigue funcionando. Esa separación entre "poder registrar" y "poder ver" no
existe en una hoja de cálculo compartida.

**Coste:** una sola licencia Power Automate Premium, para la cuenta dueña de los
flujos. El disparador HTTP es una función premium; los operarios no consumen nada.

### Las listas

| Lista | Para qué |
|---|---|
| `Registro Actividades` | Una fila por actividad. Inicio, Fin, Colaborador, Actividad, Familia, Sede, Origen. |
| `Maestro Colaboradores` | Quién puede registrar. Título, Activo, Sede. |
| `Maestro Actividades` | Qué se puede registrar. Título, Tipo, Naturaleza, PideFamilia, Activo, Orden. |

Columnas calculadas sobre el Registro: `Horas`, `HH`, `Fecha`.

### El motor

```
manual (HTTP, GET, anónimo)
├ BuscarColaborador    ¿existe y está activo?        no → rechaza
├ BuscarAbierta        ¿tiene algo sin cerrar?
├ EsFin                ¿viene a cerrar?
│   └ sí: cierra, responde, y TERMINA el flujo
├ TieneAbierta         ¿ya tenía una abierta?        sí → rechaza
├ BuscarActividad      ¿la actividad existe?         no → rechaza
├ Crear elemento       con Inicio = utcNow(), Fin vacío
└ Responde
```

Cada salida tiene su pantalla. Cinco caminos, cinco mensajes.

## Decisiones de diseño

**No hay tabla de estado.** Tener una actividad abierta es *tener una fila con Fin
vacío*. En el sistema anterior el candado vivía en una hoja aparte, y de ahí salían
casi todos los problemas: candados que no se soltaban, gente trabada dos días.
Con un solo lugar no hay dos cosas que puedan desincronizarse.

**Los maestros mandan, no el código.** Dar de alta a alguien, sacar una actividad o
cambiar el orden en que aparecen es editar una fila en SharePoint. La página los
lee en cada carga. En el Apps Script anterior, un alta de personal era editar
código.

**Una fila por persona, no por cuadrilla.** El sistema anterior pedía "¿cuántos
ejecutaron?" y multiplicaba. Tres problemas: el número declarado no cuadraba con
planilla y se corregía a mano; la cuadrilla cambia a media actividad ("se sumó
desde las 11:30") y una fila no puede representar eso; y la conciliación con RR.HH.
no tenía dueño. Con registro individual, las horas-hombre son la suma de las filas.

**Las horas se guardan en UTC** con `utcNow()`, sin convertir. SharePoint guarda en
UTC y muestra en la zona del sitio.

**Validar contra el maestro en vez de confiar en el texto.** El sistema anterior
aceptaba cualquier cosa escrita; acumuló 23 variantes del mismo trabajo y una vez
guardó un número como nombre de actividad. Ahora el flujo rechaza lo que no existe.

## La interfaz

Cuatro pantallas, pensadas para un celular con guantes puestos:

1. **¿Quién eres?** — solo la primera vez; el nombre se guarda en ese dispositivo
2. **En curso** — "Inventario, desde las 08:04, llevas 1h 51m", con el botón que
   corresponde: TERMINAR si hay algo abierto, INICIAR si no
3. **¿Qué actividad?** — leídas del maestro, en el orden que define la lista
4. **¿Con qué material?** — solo en las actividades marcadas como que lo piden

Abajo, lo registrado hoy con el total de horas.

La página se distribuye con un QR pegado en varios puntos del almacén y una tarjeta
tamaño credencial. El primer uso la guarda en la pantalla de inicio del celular.

## Resultados

- **Tres meses de histórico migrados** desde la hoja anterior, 1 110 registros,
  con las horas cuadrando contra el origen dentro del 0,1% en el mes de referencia
- **Adopción completa el primer día**: las once personas del almacén registraron
  en la jornada de apertura
- **Un indicador recuperado**: el porcentaje de actividades no planificadas, que el
  sistema anterior reportaba como 0% por un defecto de clasificación. Ahora se mide
  contra el maestro, de modo que reclasificar una actividad es editar una fila y
  todo el histórico se recalcula solo — sin tocar un solo registro

## El tablero

![Tablero de gestión](img/tablero.png)

Una página de gestión sin datos personales, y un archivo interno aparte con las
páginas por persona. La separación es deliberada: los nombres de los trabajadores
son datos personales, y un solo archivo hace demasiado fácil publicar más de lo que
se quería.

## Lo que no resuelve

- **Depende de una licencia premium.** Si no se renueva, el disparador HTTP deja de
  funcionar. Existe una ruta alternativa sin coste (Microsoft Forms anónimo con
  conectores estándar) que conserva las listas y el modelo, a cambio de perder la
  pantalla de un solo botón.
- **El QR es una llave en la pared.** Cualquiera que le tome foto puede registrar.
  El daño está acotado — solo acepta nombres y actividades del maestro — pero es una
  decisión consciente, no un descuido.
- **Mide lo que la gente registra.** Si nadie marca el refrigerio, esa hora cuenta
  como trabajada. No hay forma de que el sistema lo adivine; se resuelve con hábito
  y con un visual que muestra quién no lo marcó.

## Contenido del repositorio

```
src/pagina.html        La página, con URLs como marcadores
src/flujos.md          Los tres flujos, acción por acción, con las expresiones
powerbi/medidas.md     Las medidas DAX del tablero
powerbi/tema.json      Tema oscuro para Power BI
docs/trampas.md        Lo que costó horas descubrir
img/                   Capturas del tablero
```

`docs/trampas.md` es probablemente lo más útil para alguien que vaya a construir
algo parecido. Nada de eso está en la documentación oficial.
