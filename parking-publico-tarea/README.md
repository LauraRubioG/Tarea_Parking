# Tarea · Parking público · Semáforos, synchronized y monitores

PSP · Tema 6 · 2.º A DAM · 2026/2027 · Nombre y apellidos: Laura Rubio

## Estado de la tarea

| Nivel | Clase | Qué hay que hacer | Hecho |
|---|---|---|---|
| 1 | `Nivel1SinControl` | Ejecutar y observar (no se cambia el código) | ☑ |
| 2 | `Nivel2Synchronized` | TODO 2a-2c | ☑ |
| 3 | `Nivel3Semaforos` | TODO 3a-3g | ☑ |
| 4 | `Nivel4Monitor` | TODO 4a-4c | ☑ |

## Capturas

### Nivel 2 · `Nivel2Synchronized`

![Nivel 2 OK](img/nivel2-ok.png)

```text
===== CIERRE DEL NIVEL 2 =====
Coches que aparcaron: 3 · se fueron sin aparcar: 5
  OK     Nunca hubo más coches que plazas (máximo 3/3)
  OK     La caja cuadra (6 €)
  OK     Al cerrar quedan 3 plazas libres
  PERO   5 coches se han ido sin aparcar: nadie espera su turno.
```

### Nivel 3 · `Nivel3Semaforos`

![Nivel 3 OK](img/nivel3-ok.png)

```text
===== CIERRE DEL NIVEL 3 =====
Pagos: 7 · recaudado: 14 €
  OK     Nunca hubo más coches que plazas (máximo 3/3)
  OK     La caja cuadra
  OK     Al cerrar, el semáforo tiene sus 3 permisos
  Han aparcado 7 de 8 coches (el impaciente puede irse sin aparcar).
```

### Nivel 4 · `Nivel4Monitor`

![Nivel 4 OK](img/nivel4-ok.png)

```text
===== CIERRE DEL NIVEL 4 =====
  OK     Han aparcado los 8 coches (recaudado 16 €)
  OK     Nunca hubo más coches que plazas (máximo 3/3)
  OK     Al cerrar quedan 3 plazas libres
```

## Respuestas a «Para pensar»

### Nivel 1
1. **Quita `Util.dormir(5);` de `entrar()` y ejecuta diez veces. ¿Sigue fallando siempre? ¿Significa eso que el programa ya es correcto?**
   No, ya no falla en todas las ejecuciones. Al quitar esa pausa de 5 ms, el margen de tiempo entre mirar `if (libres > 0)` y restar `libres--` se hace mínimo, así que casi siempre da la sensación de que funciona bien. Pero eso no quiere decir que el código esté arreglado: la condición de carrera sigue ahí (y en `salir()` seguimos teniendo el retardo de la caja, por lo que se siguen perdiendo pagos). En concurrencia, que un fallo pase de ocurrir siempre (como cuando nos llegaron a entrar 7 coches en 3 plazas dejando las libres en `-4`) a ocurrir una vez de cada cien no lo hace correcto; en cuanto el sistema operativo pause un hilo justo entre comprobar y entrar, volverá a fallar.

2. **Si cambias `libres--` por `libres = libres - 1`, ¿se arregla algo? ¿Por qué?**
   No cambia nada, sigue fallando igual. Tanto `libres--` como `libres = libres - 1` se dividen por debajo en tres pasos distintos: leer cuánto vale `libres`, restarle 1 y guardar el nuevo valor. Si dos coches leen a la vez que queda `1` plaza libre antes de que ninguno guarde el cambio, los dos van a calcular `0` y lo van a escribir encima, pisándose exactamente igual.

### Nivel 2
3. **`entrar()` devuelve las plazas que quedan en vez de que el coche las lea después con `getLibres()`. ¿Qué podría pasar si las leyera después?**
   Si el coche llamara a `getLibres()` fuera de `entrar()`, ya habría soltado el cerrojo del monitor y otro coche podría entrar o salir justo en ese instante cambiando el número de plazas. Por ejemplo, en nuestras pruebas `Coche-1`, `Coche-2` y `Coche-4` entran todos en el segundo `0,04s` dejando `2`, `1` y `0` plazas; si `Coche-1` hubiera mirado las plazas después con `getLibres()`, podría haber sacado por pantalla que quedaban `0` plazas cuando en el momento real en el que él entró quedaban `2`.

4. **Quita `synchronized` solo de `salir()`. ¿Qué comprobación puede fallar ahora?**
   Pueden fallar las tres comprobaciones del cierre:
    * **La caja cuadra:** como los 3 coches que entran acaban saliendo casi a la vez y `salir()` tarda 10 ms en contar el dinero, dos coches pueden leer el mismo total y pisarse el pago (recaudando 2 € o 4 € en vez de los 6 € reales).
    * **Al cerrar quedan 3 plazas libres:** al no estar protegido `libres++`, si dos coches salen a la vez se puede perder una suma y acabar con 1 o 2 plazas libres en lugar de 3.
    * **Nunca hubo más coches que plazas:** como `entrar()` sí tiene cerrojo pero `salir()` no, pueden modificarse `dentro` y `libres` a la vez sin control y descuadrar el conteo.

### Nivel 3
5. **Cambia `new Semaphore(PLAZAS, true)` por `new Semaphore(PLAZAS)`. ¿Siguen entrando en orden de llegada? ¿Qué problema podría aparecer con muchos coches?**
   No siempre. Sin el `true`, el semáforo deja de respetar la cola (*fairness*) y un coche que llegue nuevo justo en el instante en que se libera una plaza puede colarse por delante de los que llevaban rato esperando (mientras que con `true` vimos en todas nuestras pruebas que `Coche-4`, `Coche-5`, `Coche-6` y `Coche-7` entraban siempre en el orden exacto en el que habían llegado). Si hubiera muchos coches entrando y saliendo sin parar, esto provocaría **inanición**: un hilo con mala suerte podría quedarse esperando indefinidamente mientras otros se le cuelan todo el rato.

6. **Mueve `plazas.release()` fuera del `finally`, justo después de pagar. ¿En qué situación dejaría de funcionar?**
   Fallaría si ocurre **cualquier excepción** mientras el coche está dentro del parking (por ejemplo, si interrumpen el hilo durante el `Util.dormir(...)` mientras está aparcado o pagando). Como no se llegaría a ejecutar la línea de `plazas.release()`, ese permiso se perdería para siempre, el parking se quedaría con una plaza menos y al final fallaría la comprobación de que el semáforo vuelve a tener sus 3 permisos.

7. **¿Qué pasaría si el cajero fuera `new Semaphore(2)`? ¿Y `new Semaphore(0)`?**
    * **Con `new Semaphore(2)`:** podrían entrar **dos conductores a pagar a la vez** en el cajero. El dinero de la caja seguiría cuadrando porque `Caja` tiene sus métodos `synchronized`, pero estaríamos rompiendo la norma del parking de que solo hay un cajero automático para una persona cada vez.
    * **Con `new Semaphore(0)`:** el programa se quedaría **colgado para siempre (interbloqueo)**. Al empezar con 0 permisos, el primer coche que intente pagar se quedará bloqueado en `cajero.acquire()` esperando un permiso que nadie va a liberar nunca; y como sigue dentro del `try` de `plazas`, tampoco soltará su plaza, dejando al resto de coches bloqueados sin poder terminar.

### Nivel 4
8. **En el panel, ¿en qué estado está un coche que espera plaza? ¿Y uno que está aparcado? ¿Por qué no son el mismo?**
   Como se ve en las líneas del panel (por ejemplo, `LIBRES 0 | C1=TWAIT C2=TWAIT C3=TWAIT C4=WAIT C5=WAIT C6=WAIT C7=WAIT C8=WAIT`):
    * El coche que **espera plaza** está en **`WAIT` (`WAITING`)** porque se ha quedado dormido con `wait()` sin un tiempo fijo, esperando a que otro hilo salga y llame a `notifyAll()`.
    * El coche que **está aparcado** está en **`TWAIT` (`TIMED_WAITING`)** porque está ejecutando `Util.dormir(...)` (`Thread.sleep`), que es una espera con temporizador tras la cual se despierta él solo.

9. **Cambia `notifyAll()` por `notify()`. Aquí sigue funcionando. ¿En qué tipo de programa dejaría de funcionar?**
   Dejaría de funcionar en programas donde haya **hilos esperando por motivos distintos dentro del mismo monitor**, como pasa en el **productor-consumidor**. Por ejemplo, si el almacén está lleno y hay productores esperando hueco, y un consumidor saca un producto y llama a `notify()`, Java despierta a un hilo cualquiera: si le toca a otro consumidor en lugar de a un productor, ese consumidor verá que no hay nada para él en el `while`, volverá a dormirse y el aviso se perderá, pudiendo quedarse todos bloqueados.

10. **Cambia el `while` por `if` y ejecuta varias veces. ¿Qué comprobación falla? Explica con una secuencia concreta de coches por qué ocurre.**
    Falla **`Nunca hubo más coches que plazas`** (llegando a entrar 4 coches en 3 plazas y dejando `libres` en `-1`). Pasa por esta secuencia:
    1. `Coche-1`, `Coche-2` y `Coche-3` llenan las 3 plazas (`libres = 0`).
    2. Llegan `Coche-4` y `Coche-5`, entran al `if (libres == 0)` y se quedan dormidos en `wait()`.
    3. Sale `Coche-1`, deja `libres = 1` y lanza `notifyAll()`, despertando a `Coche-4` y `Coche-5` a la vez.
    4. `Coche-4` coge el cerrojo primero, sale del `if` sin volver a mirar si hay sitio, resta `libres--` (`libres = 0`), entra al parking y suelta el cerrojo.
    5. Justo detrás entra `Coche-5` al monitor, continúa justo después del `if` **sin volver a comprobar `libres`**, ejecuta `libres--` dejando `libres = -1` y se mete en el parking cuando ya estaba lleno.
## Uso de IA

Para el desarrollo de esta práctica se ha utilizado únicamente la guía oficial del módulo de PSP (Temas 5 y 6) y los apuntes del tema para consultar dudas conceptuales sobre el ciclo de vida de los hilos, el uso de bloques `try/finally` en semáforos y las reglas de los monitores con `wait()` y `notifyAll()`.