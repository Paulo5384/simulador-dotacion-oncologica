# Simulador de dotación de gestores de casos oncológicos

**¿Cuántos gestores se necesitan?** La respuesta depende de la carga de trabajo de la cartera, no de un número fijo de pacientes.

### 👉 [Abrir el simulador](https://paulo5384.github.io/simulador-dotacion-oncologica/)

No requiere cuenta, registro ni instalación. Funciona en computador y celular.

> «Herramienta de simulación para discusión técnica. No constituye una metodología oficial del Ministerio de Salud. Los parámetros utilizados deben ser validados mediante estudios de carga laboral».

![Vista del simulador con el caso de práctica](docs/vista.png)

## Para qué sirve

Es una propuesta de método de cálculo para el Anexo 11.1 (determinación del requerimiento de dotación) de la Orientación Técnica para la Gestión de Casos Oncológicos, actualmente en revisión. Permite:

- estimar las jornadas necesarias a partir del trabajo mensual;
- compararlas con el equipo disponible hoy;
- ver qué ocurre si aumentan los pacientes, los contactos o la complejidad;
- incorporar el tiempo adicional que exige el difícil acceso.

## Cómo se usa

1. Al abrirlo verá un **caso de práctica ficticio**.
2. Pulse **«Poner mis datos»** para partir en blanco.
3. Indique los gestores que tiene hoy y sus horas efectivas al mes.
4. Toque cada paso del recorrido y responda: cuántos casos, cuántas veces al mes y cuántos minutos cada vez.
5. Lea el resultado: **falta, alcanza o sobra**.

El botón **«¿Cómo se usa?»** contiene la guía detallada.

## Método de cálculo

```
Horas de cada paso   = casos × veces al mes × minutos ÷ 60
Barrera territorial  = contactos del mes × % de casos con barrera × minutos adicionales ÷ 60
Jornadas necesarias  = horas totales del mes ÷ horas efectivas por gestor
Gestores             = jornadas necesarias, redondeadas hacia arriba
```

A las horas de cada paso se suma el trabajo que no corresponde a un caso en particular: gestión del proceso, coordinación, reuniones e informes.

La **barrera territorial o demográfica no modifica el nivel de prioridad**: a igual condición clínica y plazos, solo aumenta el tiempo de gestión.

## Supuestos y límites

- El caso de práctica es inventado. No representa a ningún establecimiento ni constituye una referencia.
- Las 140 horas efectivas por gestor son un punto de partida editable, no una medición.
- Los tiempos y frecuencias deben levantarse en cada establecimiento.
- La proyección a 12 meses supone ingresos y egresos constantes y la misma proporción entre niveles.
- El cálculo es de promedios mensuales: no modela la variabilidad de la demanda, las ausencias ni los turnos.
- Antes de usarlo para decidir dotación se requiere validación mediante un estudio de carga laboral.

## Privacidad y seguridad

Los cálculos se realizan en el navegador de cada persona. La página no tiene base de datos, no envía ni guarda la información ingresada y no solicita credenciales. Al recargar se pierden los datos. **No ingrese datos de pacientes.**

## Autoría

**Klgo. Paulo Muñoz Braüchi**  
Unidad de Gestión Territorial – Navegadores en Red  
Hospital Puerto Montt  
Diciembre de 2026
