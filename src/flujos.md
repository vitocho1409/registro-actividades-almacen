# Los tres flujos

Power Automate. Todos con disparador **Cuando se recibe una solicitud HTTP**,
metodo GET, "Cualquiera" puede desencadenar.

Las URLs de los disparadores llevan una firma dentro y son, en la practica,
credenciales. No se publican, no se acortan, no se pegan en un chat.

---

## 1. PAGINA — sirve la interfaz

```
manual
├ ObtenerGente    Maestro Colaboradores, filtro: Activo eq 1 and Sede eq '<sede>'
│                 orden: Title asc
├ MapGente        Seleccionar, modo texto:  item()?['Title']
├ ObtenerActs     Maestro Actividades, filtro: Activo eq 1, orden: Orden asc
├ MapActs         Seleccionar, clave/valor:
│                   n -> item()?['Title']
│                   f -> item()?['PideFamilia']
└ Respuesta       el HTML, con dos expresiones inyectadas:
                    string(body('MapGente'))
                    string(body('MapActs'))
```

Las acciones *Seleccionar* convierten los elementos de SharePoint en arreglos
simples que el JavaScript de la pagina puede consumir directamente. Por eso dar de
alta a una persona o cambiar el orden de las actividades no toca ni el flujo ni el
HTML: solo la lista.

---

## 2. HTTP — el motor

```
manual
├ BuscarColaborador   concat('Title eq ''', triggerOutputs()?['queries']?['colaborador'], ''' and Activo eq 1')
├ Condicion           length(...) = 0  ->  Respuesta "no te encuentro" + Finalizar
│
├ BuscarAbierta       concat('Colaborador eq ''', ..., ''' and Fin eq null')
│
├ EsFin               triggerOutputs()?['queries']?['accion']  =  'FIN'
│   └ True
│       ├ SinAbierta           0  ->  Respuesta "no tienes nada abierto" + Finalizar
│       ├ Actualizar elemento  Fin = utcNow()
│       ├ Respuesta            texto plano
│       └ Finalizar            Succeeded   <- corta aca
│
├ TieneAbierta        >0  ->  Respuesta "ya tienes una abierta" + Finalizar
│
├ BuscarActividad     concat('Title eq ''', triggerOutputs()?['queries']?['actividad'], ''' and Activo eq 1')
├ ActividadNoExiste   0  ->  Respuesta "esa actividad no existe" + Finalizar
│
├ UltimoRegistro      Registro, orden ID desc, top 1   (solo para numerar la OT)
├ Crear elemento
└ Respuesta           texto plano
```

### Lo que se llena solo

| Campo | De donde sale |
|---|---|
| TipoActividad | `body('BuscarActividad')?['value'][0]?['TipoAct']?['Value']` |
| Programado | derivado: SI si el tipo es Principal |
| Sede | `body('BuscarColaborador')?['value'][0]?['Sede']?['Value']` |
| Inicio | `utcNow()` |
| OT | `concat('OT', string(add(int(coalesce(first(body('UltimoRegistro')?['value'])?['ID'], 0)), 1)))` |

El operario solo elige su nombre, la actividad y el material. Todo lo demas se
deduce de los maestros, que es lo que evita que el dato entre sucio.

### Notas

- El **Finalizar Succeeded** al final de la rama de cierre es obligatorio. Sin el,
  cada cierre seguiria de largo y crearia ademas un inicio fantasma.
- En *Actualizar elemento* hay que **remandar el Titulo**: lo que se deja vacio se
  borra.
- Las seis Respuestas devuelven **texto plano**, empezando por un simbolo de exito
  o de error sin espacio delante. La pagina mira el primer caracter.

---

## 3. ESTADO — devuelve en que anda la persona

```
manual
├ MiAbierta    Registro, concat('Colaborador eq ''', ..., ''' and Fin eq null'), top 1
├ MapAbierta   Seleccionar:  a -> Actividad,  i -> Inicio
├ MisHoy       Registro, Colaborador = X  and  Inicio >= hoy 00:00 local
├ MapHoy       Seleccionar:  a, i, f, h
└ Respuesta    concat('{"abierta":', string(body('MapAbierta')), ',"hoy":', string(body('MapHoy')), '}')
```

El filtro de "hoy" se construye sobre la columna de fecha real, no sobre una
calculada — SharePoint no deja filtrar por esas:

```
concat(
  'Colaborador eq ''', triggerOutputs()?['queries']?['colaborador'],
  ''' and Inicio ge datetime''',
  formatDateTime(convertFromUtc(utcNow(),'<zona Windows>'),'yyyy-MM-dd'),
  'T<offset>:00:00Z'''
)
```

Devolver los dos arreglos tal cual, en vez de armar un objeto con condicionales,
mantiene la expresion legible: la pagina ya sabe que `abierta` puede venir vacio.
