# Trampas

Cosas que costaron horas y que no están en la documentación oficial. En el orden
en que aparecieron.

---

## SharePoint

### La zona horaria que manda es la del perfil del usuario, no la del sitio

El sitio estaba configurado en Lima y las horas igual salían dos horas antes. La
causa: el perfil personal del usuario estaba en una zona de Estados Unidos, y esa
configuración **tiene prioridad** sobre la del sitio.

Se cambia en `_layouts/15/regionalsetng.aspx?Type=1`, y es **por usuario**. Otra
persona que abra la misma lista con su perfil mal configurado va a ver las horas
corridas y va a creer que el sistema está mal.

Al diagnosticar un desfase horario, revisar el perfil antes que el sitio.

### El nombre interno de una columna no es el que se ve

Una columna creada como `Tipo,` — con una coma que no se distingue en la interfaz —
se guardó internamente como `Tipo_x002c_`. Las expresiones que la buscaban por su
nombre visible devolvían vacío **sin dar error**, y el flujo terminaba "Correcto"
con los campos en blanco.

Renombrar la columna **no** arregla el nombre interno: queda así para siempre. Hay
que borrarla y volver a crearla.

La única forma de ver el nombre real es la sección SALIDAS del paso en el historial
de ejecución.

### No se puede filtrar por columnas calculadas

Un `$filter` sobre una columna calculada falla con *"No se puede usar el campo X de
tipo Calculated en la expresión de filtro de consulta"*.

Si se necesita filtrar por fecha, hay que hacerlo sobre la columna de fecha real,
con un literal `datetime'...'`, no sobre una columna de texto calculada a partir de
ella.

### Rechaza texto vacío en columnas de fecha

Mandar `""` a una columna de fecha hace fallar la fila entera. En una carga masiva
dentro de un bucle, el flujo termina en estado "Correcto" con menos filas de las
esperadas y sin aviso.

La solución es mandar `null` explícitamente:

```
if(empty(item()?['Fin']), null, item()?['Fin'])
```

La primera carga de 1 015 filas entró con 976: faltaban exactamente las 39 que no
tenían hora de fin.

---

## Power Automate

### Las píldoras de contenido dinámico anidan bucles

Al construir un bucle de carga, cada vez que se toma una píldora del contenido
dinámico estando ya dentro de un *Aplicar a cada uno*, el diseñador **vuelve a
envolver todo en otro bucle**.

El resultado fueron dos bucles anidados sobre el mismo arreglo de 1 015 elementos:
más de un millón de llamadas de creación si se hubiera ejecutado.

Se evita armando el *Aplicar a cada uno* a mano y mapeando todos los campos con
expresiones `item()?['Columna']`, sin tocar el contenido dinámico.

### Una expresión pegada como texto no da error

Si se pega una expresión directamente en el campo en vez de insertarla con el botón
**fx**, se manda literal. Un filtro queda como `concat('Title eq ''', ...)` y no
encuentra nada, sin ningún mensaje.

Tiene que quedar como píldora. Y la pestaña **Vista de código** de cada acción
muestra el JSON real en dos segundos: es la verificación más rápida que existe, y
evita adivinar por el color de las píldoras.

### Recrear el disparador borra todas las referencias

Borrar y volver a crear el disparador HTTP — por ejemplo para regenerar la firma —
**deja vacías todas las expresiones `triggerOutputs()` del flujo**, sin avisar. El
flujo sigue guardado y aparentemente intacto; los filtros simplemente resuelven a
cadena vacía.

Si hay que hacerlo, dejarlo para el final del desarrollo y revisar una por una.

### Paginación apagada por defecto

*Listar filas de una tabla* de Excel trae **256 filas** salvo que se active la
paginación en la configuración de la acción. Con un archivo de mil filas, carga un
cuarto y no dice nada.

### Simultaneidad y Respuesta no conviven

Un flujo con una acción *Respuesta* no admite control de simultaneidad. Hay que
elegir: o se responde al navegador, o se controla la concurrencia.

---

## Power BI

### Perú usa el punto como separador decimal

Al convertir tipos en Power Query, elegir *Español (Perú)* sobre un valor como
`4,50` lo interpreta como cuatro mil quinientos. El formato peruano es `1,234.56`.

Si el origen viene formateado en español de España, hay que elegir **Español
(España)** en *Cambiar tipo con la configuración regional*. El recuadro de ejemplos
de esa ventana lo confirma antes de aplicar: debe mostrar `2.100,50`.

### Una medida no puede llamarse igual que una columna de su tabla

Obvio en retrospectiva, molesto en el momento: si la columna se llama `HH`, la
medida tiene que llamarse `Total HH`.

### La conversión horaria depende de dónde se actualice

El conector de listas de SharePoint devuelve las fechas convertidas a la zona local
**de la máquina que actualiza**. En el escritorio es la del equipo; en el servicio
en la nube es UTC.

Un informe que se ve bien en Desktop puede mostrar las horas corridas tras una
actualización programada. Si se agrupa por una columna de fecha ya calculada en el
origen, el problema desaparece.

---

## Diseño

### Devolver HTML desde el flujo funciona hasta que deja de funcionar

En la primera versión, la página navegaba hasta el flujo y lo que respondía era una
pantalla HTML completa. Al cambiar a `fetch`, esas mismas respuestas aparecieron en
pantalla como etiquetas literales.

Si la página va a dibujar su propia confirmación, el flujo debe responder **texto
plano**. Y si el código del cliente decide el icono mirando el primer carácter, ese
carácter no puede llevar un espacio delante.

### Un acortador de URL es entregar la llave

La URL del disparador lleva la firma dentro. Pasarla por un acortador público es
dársela a un tercero. Para distribuirla entre gente sin cuenta, un QR impreso
resuelve el problema sin intermediarios.
