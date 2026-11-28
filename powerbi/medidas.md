# Medidas DAX

El modelo tiene una tabla de hechos (`Registro`), dos maestros y un calendario.

Relaciones:

- `Calendario[Date]` → `Registro[Fecha]` (1:*)
- `Actividades[Titulo]` → `Registro[ActividadGrupo]` (1:*)
- `Colaboradores[Titulo]` → `Registro[Colaborador]` (1:*)

`ActividadGrupo` es una columna calculada en Power Query que mapea los nombres
historicos a la lista vigente. Sin ella la relacion con el maestro no calza, porque
el historico acumulo 23 variantes de 13 actividades.

## Basicas

```dax
Total HH = SUM ( Registro[HH] ) - SUM ( Registro[DescAlmuerzo] )

Total Horas = SUM ( Registro[Horas] )

Registros = COUNTROWS ( Registro )

Dias con registro = DISTINCTCOUNT ( Registro[Fecha] )

Personas distintas = DISTINCTCOUNT ( Registro[Colaborador] )
```

`DescAlmuerzo` es una columna calculada en SharePoint que reproduce el descuento de
refrigerio que aplicaba el sistema anterior, **solo sobre las filas migradas**. Las
filas nuevas no lo necesitan: el refrigerio se registra como una actividad mas.

## Derivadas

```dax
HH por dia = DIVIDE ( [Total HH], [Dias con registro] )

HH por persona = DIVIDE ( [Total HH], [Personas distintas] )

Duracion media = DIVIDE ( [Total Horas], [Registros] )
```

## Mezcla de trabajo

```dax
% Complementaria =
DIVIDE (
    CALCULATE ( [Total HH], Actividades[TipoAct] = "Complementaria" ),
    [Total HH]
)
```

El tipo sale del **maestro**, no de la columna que viajo con los datos migrados. El
sistema anterior clasificaba todo como principal, asi que ese campo venia inservible
en el historico.

## Adopcion

```dax
Personas activas =
CALCULATE (
    COUNTROWS ( Colaboradores ),
    Colaboradores[Activo] = TRUE (),
    Colaboradores[Sede] = "<sede>"
)

Cobertura = [Personas distintas] & " de " & [Personas activas]
```

`Personas distintas` cuenta quien registro; `Personas activas` cuenta el plantel.
La tarjeta muestra "11 de 11" y es el indicador de adopcion mas directo que hay: un
solo numero que dice cuanta gente hay y cuanta esta usando el sistema.

```dax
Sin cerrar = CALCULATE ( COUNTROWS ( Registro ), ISBLANK ( Registro[Fin] ) )

Registros desde el celular = CALCULATE ( [Registros], Registro[Origen] = "Web" )
```

La columna `Origen` distingue lo migrado de lo capturado por la pagina. Durante la
convivencia de los dos sistemas, la diferencia entre ambos totales **es** la medida
de adopcion.
