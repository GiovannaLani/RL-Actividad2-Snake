# Diario de iteraciones · REINFORCE en el Snake

Nombre: Giovanna Lani, Sofía Fernández, Patricia Rodríguez, Joana Artetxe, Gaizka Carrasco

Uso de asistentes de IA (para qué y en qué partes): Usamos la IA para revisar el código y resolver dudas sobre los experimentos. También lo usamos de apoyo durante las iteraciones.

## Iteración 1 · `it01_original`

**Hipótesis.** La observación original incluye la posición de la cabeza, la distancia a la manzana, la longitud y las últimas 30 acciones. Creemos que esta información puede ser insuficiente, ya que el agente no detecta directamente los peligros cercanos y tiene que aprender a identificarlos. Además, el historial de acciones puede aportar información innecesaria, haciendo más difícil el aprendizaje del modelo. Por último, como recibe pocas recompensas durante la partida, le puede resultar más complicado aprender qué decisiones son las correctas.

**Cambio.** 

```
python experiments_3/lab_3_3_reinforce.py --obs original --reward sparse --seeds 0,1 --steps 100000 --tag it01_original
```

**Predicción.** Esperamos conseguir entre 1 y 2 manzanas por partida. También esperamos que la mayoría de las partidas terminen por colisión con una pared.

**Resultado.**
| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it01_original | REINFORCE | original | sparse | 2 | 100.028 | 0,09 | [0,07, 0,12] | 0,09 | 100 % | 0 % | 0 % | punto de partida |

- seed 0: [0, 0, 0] y ['pared', 'pared', 'pared']
- seed 1: [0, 1, 0] y ['pared', 'pared', 'pared']
Al observar las partidas vimos que el agente sigue recorridos repetitivos, subiendo y bajando o formando cuadrados, hasta chocar contra la pared. El rendimiento apenas supera al de una política aleatoria (0,04 manzanas).

**Decisión.** Descartamos esta configuración como solución final, pero la mantenemos como referencia. Los resultados muestran que el principal problema es que el agente no identifica los peligros inmediatos. Por ello, en la siguiente iteración añadimos información sobre el peligro en las cuatro direcciones, manteniendo la recompensa sparse.

---

## Iteración 2 · `it02_peligro`

**Hipótesis.** En la versión anterior, todas las partidas acababan chocando contra una pared. Para solucionarlo, añadimos información sobre los peligros en las cuatro direcciones, junto con la dirección actual y la distancia a la manzana. Así, el agente puede identificar mejor qué movimientos debe evitar.

**Cambio.** Creamos una observación propia de 10 valores: dirección actual, distancia a la manzana y peligro en cada una de las cuatro direcciones.

```
python experiments_3/lab_3_3_reinforce.py --obs custom --reward sparse --seeds 0,1 --steps 100000 --tag it02_peligro
```

**Predicción.** Esperamos que consiga comer entre 3 y 6 manzanas y que deje de chocar principalmente contra las paredes, aunque puedan aparecer muertes por el cuerpo o por hambre.

**Resultado.**
| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it02_peligro | REINFORCE | custom | sparse | 2 | 100.726 | 9,48 | [6,82, 12,13] | 9,48 | 1 % | 50 % | 49 % | obs |

- seed 0: [4, 18, 31] y ['hambre', 'cuerpo', 'cuerpo']
- seed 1: [24, 6, 32] y ['cuerpo', 'cuerpo', 'cuerpo']

Al observar las partidas vimos que la serpiente consigue comer bastantes manzanas, pero no siempre va directamente hacia ellas y acaba dando vueltas o encerrándose con su propio cuerpo.

**Decisión.** Mantenemos esta observación porque supone una mejora clara respecto a la original. El principal problema ahora es que el agente conoce los peligros inmediatos, pero no tiene información sobre el espacio disponible para seguir avanzando. En la siguiente iteración añadimos el número de casillas libres en cada dirección.

---

## Iteración 3 · `it03_libres`

**Hipótesis.** Si la observación incluye cuántas casillas libres hay en línea recta en cada dirección, la serpiente evitará callejones sin salida y bajarán los finales por cuerpo.

**Cambio.** Ampliamos la observación de 10 a 14 dimensiones. Mantenemos los 10 valores anteriores y añadimos 4 valores que indican el número de casillas libres en línea recta en cada dirección.

```
python experiments_3/lab_3_3_reinforce.py --obs custom --reward sparse --seeds 0,1 --steps 100000 --tag it03_libres
```

**Predicción.** Esperamos aumentar el número de manzanas por partida y reducir las muertes por colisión con el cuerpo.

**Resultado.**
| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it03_libres | REINFORCE | custom | sparse | 2 | 100.053 | 0,54 | [0,37, 0,72] | 0,54 | 0 % | 0 % | 100 % | código de la observación |

- seed 0: [0, 0, 1] y ['hambre', 'hambre', 'hambre']
- seed 1: [0, 0, 1] y ['hambre', 'hambre', 'hambre']

Al observar las partidas vimos que la serpiente repite continuamente el mismo recorrido en diagonal y apenas consigue comer manzanas. Las seis partidas terminan por hambre, por lo que el rendimiento empeora mucho respecto a la iteración anterior.

**Decisión.** Descartamos esta observación, ya que el agente no consigue encontrar manzanas y su rendimiento empeora mucho. Volveremos a la observación de 10 dimensiones de la iteración 2.

---

## Iteración 4 · `it04_penalizacion`

**Hipótesis.** Con la recompensa actual, dar vueltas sin comer no tiene ninguna penalización. Por eso, añadimos una pequeña penalización por cada paso para evitar que el agente dé vueltas sin avanzar y reducir las muertes por hambre.

**Cambio.** Modificamos únicamente la recompensa, añadiendo una penalización de -0,001 por cada paso. Utilizamos de nuevo la observación de 10 dimensiones de la iteración 2 y mantenemos el resto de parámetros.

```
python experiments_3/lab_3_3_reinforce.py --obs custom --reward custom --seeds 0,1 --steps 100000 --tag it04_penalizacion
```

**Predicción.** Esperamos reducir las muertes por hambre y aumentar el rendimiento de manzanas por partida.

**Resultado.**
| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it04_penalizacion | REINFORCE | custom | custom | 2 | 100.123 | 4,90 | [4,62, 5,18] | 4,90 | 1 % | 13 % | 86 % | recompensa, código de la observación |

- seed 0: [3, 13, 18] y ['hambre', 'pared', 'cuerpo']
- seed 1: [9, 1, 1] y ['hambre', 'hambre', 'hambre']

Al observar las partidas vimos que el agente tiene resultados muy irregulares: en algunas consigue comer varias manzanas, pero en otras apenas come ninguna y termina por hambre. También sigue chocando contra la pared o encerrándose con su cuerpo. El rendimiento baja de 9,48 a 4,90 manzanas respecto a la iteración anterior.

**Decisión.** Descartamos este cambio porque no conseguimos mejorar los resultados ni reducir las muertes por hambre. La penalización por paso parece no ser suficiente para evitar que el agente repita recorridos. Además, los resultados varían bastante entre semillas.

---

## Iteración 5 · `it05_baseline`

**Hipótesis.** En las iteraciones anteriores hemos observado que los resultados varían bastante entre semillas y que al agente le cuesta mantener el aprendizaje. Creemos que añadir un baseline puede ayudar a mejorar la estabilidad, ya que permite comparar las recompensas obtenidas con un valor esperado. De esta forma, esperamos que el agente aprenda de manera más estable y consiga mejores resultados.

**Cambio.** Añadimos un baseline mediante `--baseline`, incorporando una red de valor que ayuda a calcular la ventaja de cada acción. Volvemos a utilizar la observación de 10 dimensiones de la iteración 2 y mantenemos la recompensa sparse y el resto de parámetros.

```bash
python experiments_3/lab_3_3_reinforce.py --obs custom --reward sparse --baseline --seeds 0,1 --steps 100000 --tag it05_baseline
```

**Predicción.** Esperamos conseguir entre 10 y 18 manzanas por partida, mejorando los resultados de la iteración 2. También esperamos que haya menos diferencias entre semillas y que las curvas de aprendizaje sean más estables, aunque puedan seguir apareciendo muertes por hambre.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it05_baseline | REINFORCE + baseline | custom | sparse | 2 | 100.156 | 3,69 | [0,98, 6,40] | 3,69 | 2 % | 13 % | 84 % | baseline, recompensa |

- seed 0: alcanza 12,30 manzanas a los 75.000 pasos, pero baja a 6,35 en la última evaluación.
- seed 1: apenas aprende, manteniéndose entre 0,25 y 0,45 manzanas hasta los 75.000 pasos y llegando a 2,25 al final.
- Con `--watch`: seed 0 [4, 7, 11] y ['cuerpo', 'hambre', 'hambre']; seed 1 [5, 11, 4] y ['hambre', 'hambre', 'hambre'].

Para valorar el efecto del baseline, comparamos los resultados con los de la iteración 2, que utiliza la misma observación de 10 dimensiones y la recompensa sparse, pero sin baseline. De esta forma, podemos comprobar si incorporar la red de valor ayuda a mejorar el aprendizaje.

Los resultados empeoran respecto a la iteración 2, pasando de 9,48 a 3,69 manzanas por partida. Además, las dos semillas presentan resultados muy diferentes y el hambre sigue siendo la principal causa de finalización, con un 84 % de las partidas.

**Decisión.** Los resultados no confirman nuestra hipótesis de que el baseline ayudaría a reducir la variabilidad y estabilizar el aprendizaje. Sin embargo, tampoco podemos descartarlo definitivamente, ya que solo hemos utilizado dos semillas y los resultados pueden variar bastante entre ejecuciones. Por ello, mantendremos pendiente una comparación con cinco semillas y 200.000 pasos para comprobar si realmente aporta alguna mejora. Mientras tanto, conservamos la observación de 10 dimensiones de la iteración 2 como referencia y continuamos con las siguientes pruebas.

---

## Iteración 6 · `it06_sin_direccion`

**Hipótesis.** En la iteración 2 añadimos información sobre la dirección actual de la serpiente y los peligros en las cuatro direcciones. Creemos que la dirección podría ser redundante, ya que el agente puede deducir hacia dónde se mueve observando los peligros. Por ello, queremos comprobar si podemos eliminar esta información sin empeorar los resultados y reducir así el tamaño de la observación.

**Cambio.** Eliminamos únicamente la información de la dirección actual (one-hot), reduciendo la observación de 10 a 6 dimensiones. Mantenemos la distancia a la manzana, los cuatro indicadores de peligro, la recompensa sparse y el resto de parámetros de la iteración 2.

```bash
python experiments_3/lab_3_3_reinforce.py --obs custom --reward sparse --seeds 0,1 --steps 100000 --tag it06_sin_direccion
```

**Predicción.** Esperamos conseguir entre 7 y 12 manzanas por partida, manteniendo unos resultados similares a los de la iteración 2. También esperamos que las causas de finalización sean parecidas, con muertes tanto por colisión con el cuerpo como por hambre. Si la dirección aporta información importante, esperamos que aumenten las dificultades para evitar el propio cuerpo.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it06_sin_direccion | REINFORCE | custom | sparse | 2 | 100.259 | 1,75 | [1,17, 2,33] | 1,75 | 1 % | 4 % | 95 % | código de la observación |

Para valorar esta modificación, comparamos los resultados con los de la iteración 2, que utiliza la misma recompensa sparse y tampoco incorpora baseline. De esta forma, podemos comprobar el efecto de eliminar la dirección actual de la observación, reduciendo sus dimensiones de 10 a 6.

Los resultados empeoran considerablemente respecto a la iteración 2, pasando de 9,48 a 1,75 manzanas por partida. Además, las muertes por hambre aumentan del 49 % al 95 %, mientras que las muertes por colisión con el cuerpo bajan del 50 % al 4 %. Con `--watch`, las seis partidas terminan por hambre: seed 0 [1, 4, 0] y seed 1 [1, 3, 1]. En ambas semillas se observa un comportamiento parecido, con dificultades para conseguir manzanas.

**Decisión.** Descartamos esta modificación, ya que los resultados muestran que eliminar la dirección actual empeora considerablemente el aprendizaje. Por tanto, mantenemos la observación de 10 dimensiones de la iteración 2. Una posible explicación es que los indicadores de peligro no permiten distinguir qué dirección corresponde al cuello de la serpiente cuando también hay una pared o parte del cuerpo cerca. Sin esa información, al agente le puede resultar más difícil mantener una trayectoria adecuada hacia la manzana. No obstante, debemos tener en cuenta que solo hemos utilizado dos semillas y que la iteración 2 pudo obtener resultados especialmente favorables. De hecho, las iteraciones 4 y 5, que también utilizan la observación de 10 dimensiones, obtuvieron resultados inferiores. Por ello, aunque la ablación apunta a que la dirección aporta información importante, sería necesario confirmar el tamaño de este efecto con más ejecuciones. En las siguientes iteraciones volveremos a utilizar la observación de la iteración 2 y probaremos cambios en los hiperparámetros para intentar mejorar la estabilidad del aprendizaje.

---

## Iteración 7 · `it07_lote32`

**Hipótesis.** En las iteraciones anteriores hemos observado que los resultados pueden variar bastante entre semillas, incluso utilizando la misma configuración. En la iteración 2 conseguimos 9,48 manzanas por partida, mientras que en la iteración 5 obtuvimos 3,69. Creemos que utilizar únicamente 8 partidas por actualización puede hacer que el gradiente de REINFORCE sea demasiado variable. Por ello, queremos comprobar si aumentar el tamaño del lote a 32 partidas permite obtener un aprendizaje más estable.

**Cambio.** Aumentamos el número de partidas por actualización de 8 a 32 mediante `--batch-episodes 32`. Mantenemos la observación de 10 dimensiones de la iteración 2, la recompensa sparse, no utilizamos baseline y conservamos el resto de parámetros. La comparación se realizará con la iteración 2. Hay que tener en cuenta que, con el mismo presupuesto de pasos, utilizar un lote de 32 partidas supone realizar aproximadamente cuatro veces menos actualizaciones.

```bash
python experiments_3/lab_3_3_reinforce.py --obs custom --reward sparse --batch-episodes 32 --seeds 0,1 --steps 100000 --tag it07_lote32
```

**Predicción.** Esperamos conseguir curvas de aprendizaje más estables y resultados más parecidos entre semillas. Sin embargo, al realizar menos actualizaciones, el aprendizaje podría ser más lento. Por ello, esperamos conseguir entre 4 y 9 manzanas por partida, con resultados similares o algo inferiores a los de la iteración 2.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it07_lote32 | REINFORCE | custom | sparse | 2 | 100.588 | 1,84 | [0,37, 3,32] | 1,84 | 0 % | 4 % | 96 % | código de la observación, partidas por lote |

Para valorar el efecto de aumentar el tamaño del lote, comparamos los resultados con los de la iteración 2, que utiliza la misma observación de 10 dimensiones y la recompensa sparse, pero con 8 partidas por actualización en lugar de 32. De esta forma, podemos comprobar si aumentar el número de partidas por lote mejora la estabilidad del aprendizaje.

Los resultados empeoran respecto a la iteración 2, pasando de 9,48 a 1,84 manzanas por partida. Además, las muertes por hambre aumentan del 49 % al 96 %. Las dos semillas presentan comportamientos muy diferentes: la seed 0 apenas aprende, manteniéndose entre 0,35 y 0,65 manzanas durante todo el entrenamiento. Al observar las partidas con `--watch`, vemos que repite un recorrido sobre sí misma ([0, 0, 1], todas terminan por hambre). Por otro lado, la seed 1 empieza a mejorar a partir de los 50.000 pasos, alcanza 4,95 manzanas a los 75.000 pasos y termina con 4,35. En las partidas observadas obtiene [2, 6, 4]. Por tanto, no observamos una mejora clara en la estabilidad entre semillas y el intervalo de confianza sigue siendo amplio.

**Decisión.** Descartamos el uso de lotes de 32 partidas con este presupuesto de entrenamiento, ya que no conseguimos mejorar los resultados ni reducir las diferencias entre semillas. Sin embargo, no podemos concluir que aumentar el tamaño del lote sea necesariamente perjudicial, porque este cambio también reduce aproximadamente cuatro veces el número de actualizaciones realizadas. Es posible que el principal problema sea que el aprendizaje avanza más lentamente, algo que podría explicar que la seed 1 empiece a mejorar bastante tarde. Por ello, en la siguiente iteración probaremos un lote más pequeño para comprobar si realizar más actualizaciones permite mejorar el aprendizaje.

Además, en la seed 0 observamos que el agente repite continuamente un recorrido cerrado y termina por hambre. Una posible explicación es que la observación no incluye información sobre los pasos anteriores y que, durante la evaluación, se selecciona siempre la acción con mayor probabilidad mediante `argmax`. Esto puede favorecer que el agente repita el mismo recorrido. Es un comportamiento que hemos observado en varias iteraciones, donde el hambre sigue siendo una de las principales causas de finalización.

---

## Iteración 8 · `it08_lote4`

**Hipótesis.** En la iteración 7 observamos que aumentar el tamaño del lote a 32 partidas empeoraba los resultados y que una de las semillas empezaba a aprender bastante tarde. Creemos que esto puede deberse a que, con el mismo presupuesto de entrenamiento, utilizar lotes más grandes reduce el número de actualizaciones y hace que el aprendizaje sea más lento. Por ello, queremos comprobar si reducir el tamaño del lote permite que el agente aprenda más rápido.

**Cambio.** Reducimos el número de partidas por actualización de 8 a 4 mediante `--batch-episodes 4`. Mantenemos la observación de 10 dimensiones de la iteración 2, la recompensa sparse, no utilizamos baseline y conservamos el resto de parámetros. La comparación se realizará principalmente con la iteración 2 y también tendremos en cuenta los resultados de la iteración 7.

```bash
python experiments_3/lab_3_3_reinforce.py --obs custom --reward sparse --batch-episodes 4 --seeds 0,1 --steps 100000 --tag it08_lote4
```

**Predicción.** Esperamos que el agente consiga aprender más rápido y que las semillas empiecen a mejorar antes, aunque las curvas de aprendizaje podrían ser más irregulares debido al menor tamaño del lote. Esperamos conseguir entre 5 y 10 manzanas por partida, aunque las muertes por hambre podrían seguir siendo frecuentes.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre |
|---|---|---|---|---|---|---|---|---|---|---|---|
| it08_lote4 | REINFORCE | custom | sparse | 2 | 100.171 | 7,64 | [4,52, 10,77] | 7,64 | 0 % | 22 % | 78 % |

- seed 0: alcanza 7,5 manzanas.
- seed 1: alcanza 17,45 manzanas y sigue mejorando al llegar a los 100.000 pasos.
- Con `--watch`: seed 0 [0, 19, 26] y ['hambre', 'cuerpo', 'cuerpo']; seed 1 [10, 10, 11] y ['cuerpo', 'hambre', 'hambre'].

Para valorar el efecto de reducir el tamaño del lote, comparamos los resultados con los de las iteraciones 2 y 7. Frente a la iteración 7, el rendimiento mejora de 1,84 a 7,64 manzanas por partida. Sin embargo, respecto a la iteración 2, que obtuvo 9,48, los resultados son algo inferiores. Los intervalos de confianza se solapan ampliamente, por lo que no podemos afirmar que exista una diferencia clara entre ambas configuraciones.

**Decisión.** Los resultados muestran una mejora con el lote de 4 partidas respecto a la iteración 7, en la que utilizamos 32. Esto apunta a que realizar más actualizaciones con el mismo presupuesto de pasos puede favorecer el aprendizaje. Sin embargo, no conseguimos superar los resultados de la iteración 2 y tampoco podemos afirmar que un lote de 4 sea mejor que uno de 8, ya que solo hemos utilizado dos semillas. Además, cambiar el tamaño del lote modifica tanto el número de actualizaciones como la variabilidad del gradiente, por lo que no podemos separar ambos efectos con estos experimentos. Por tanto, mantenemos el lote de 8 partidas como configuración de referencia para las siguientes pruebas.

---

## Iteración 9 · `it09_lr_bajo`

**Hipótesis.** La iteración 7 sugiere que reducir la velocidad de aprendizaje puede dificultar que REINFORCE aprenda dentro del presupuesto de 100.000 pasos. Queremos comprobar si reducir directamente el learning rate a casi un tercio hace el entrenamiento más estable, aunque avance más despacio. Usaremos la iteración 2 como referencia, manteniendo el lote en 8 para cambiar una sola variable.

**Cambio.** Reducimos el learning rate de `0.001` a `0.0003` con `--lr 0.0003`. Mantenemos la observación propia de 10 dimensiones, la recompensa sparse, 8 partidas por lote y sin baseline. La comparación principal es con `it02_peligro`.

```bash
python experiments_3/lab_3_3_reinforce.py --obs custom --reward sparse --batch-episodes 8 --lr 0.0003 --seeds 0,1 --steps 100000 --tag it09_lr_bajo
```

**Predicción.** No quedó registrada por escrito antes del lanzamiento. La expectativa asociada a la hipótesis era que el learning rate menor hiciera el entrenamiento más estable, pero más lento; esto no cuenta como una predicción previa documentada.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre |
|---|---|---|---|---|---|---|---|---|---|---|---|
| it09_lr_bajo | REINFORCE | custom | sparse | 2 | 100.273 | 0,72 | [0,55, 0,90] | 0,72 | 1 % | 1 % | 98 % |

- En la última evaluación, la semilla 0 obtuvo 0,50 manzanas y la semilla 1 obtuvo 1,05.
- Con `--watch`, ambas semillas dan [1, 0, 0] y terminan por hambre en las tres partidas observadas.

Frente a la iteración 2, que obtuvo 9,48 manzanas por partida con `lr 0.001`, esta configuración obtuvo 0,72. Las evaluaciones terminaron principalmente por hambre. Aunque el resultado es claramente inferior en estas dos semillas, la muestra pequeña no permite generalizar con seguridad. Tampoco se ha probado si un entrenamiento de 200.000 pasos permitiría recuperar terreno.

**Decisión.** Se descarta `lr 0.0003` para el presupuesto de 100.000 pasos: con esta configuración el agente no aprendió a llegar a la manzana de forma consistente. La iteración 7 también obtuvo un rendimiento bajo, pero allí se cambió el tamaño del lote; por tanto, no podemos atribuir ambos resultados a una misma causa ni concluir que el límite sea únicamente la velocidad de aprendizaje.

---

## Iteración 10 · `it10_lr_alto`

**Hipótesis.** En la iteración 9, reducir el learning rate a `0.0003` dio un rendimiento bajo dentro del presupuesto de 100.000 pasos. Queremos comprobar si aumentarlo a `0.003` permite aprender antes, aunque las actualizaciones más grandes puedan hacer la política menos estable. La comparación principal será con la iteración 2, que usa `lr 0.001`.

**Cambio.** Aumentamos el learning rate de `0.001` a `0.003` con `--lr 0.003`. Mantenemos la observación propia de 10 dimensiones, la recompensa sparse, 8 partidas por lote y sin baseline.

```bash
python experiments_3/lab_3_3_reinforce.py --obs custom --reward sparse --batch-episodes 8 --lr 0.003 --seeds 0,1 --steps 100000 --tag it10_lr_alto
```

**Predicción.** No consta si se registró por escrito antes del lanzamiento. La expectativa planteada es que el learning rate más alto permita aprender antes, pero aumente la inestabilidad.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre |
|---|---|---|---|---|---|---|---|---|---|---|---|
| it10_lr_alto | REINFORCE | custom | sparse | 2 | 100.651 | 6,55 | [6,47, 6,63] | 6,55 | 8 % | 28 % | 64 % |

- La semilla 0 alcanza 6,10 manzanas a los 50.000 pasos y 7,90 a los 75.000; termina con 5,40.
- La semilla 1 está en 1,30 manzanas a los 75.000 pasos y sube a 16,40 en la última evaluación.
- El IC es estrecho porque las medias finales de las dos semillas son parecidas (6,47 y 6,63), aunque sus trayectorias difieren mucho. Con solo dos semillas, no permite concluir que el resultado sea estable.
- Con `--watch`, la semilla 0 obtiene [12, 1, 1] manzanas y termina por ['cuerpo', 'hambre', 'hambre']; la semilla 1 obtiene [20, 23, 20] y termina por ['pared', 'cuerpo', 'cuerpo'].

Frente a la iteración 2, el resultado baja de 9,48 a 6,55 manzanas por partida y aumenta el porcentaje de finales por pared del 1 % al 8 %. La subida tardía de la semilla 1 contrasta con la trayectoria de la semilla 0. Las partidas de `--watch` también difieren mucho entre semillas: la política de la semilla 0 falla por hambre en dos de tres partidas, mientras que la semilla 1 come entre 20 y 23 manzanas en las tres. Son muestras pequeñas, pero ilustran que una media final similar no implica un comportamiento uniforme.

**Decisión.** No se adopta `lr 0.003`: no mejora el resultado de referencia con `lr 0.001` y muestra trayectorias muy distintas entre semillas. En estas exploraciones, `lr 0.0003` obtuvo 0,72 manzanas, `lr 0.001` obtuvo 9,48 y `lr 0.003` obtuvo 6,55. Estos datos sugieren que el valor por defecto funciona mejor en este presupuesto, pero con dos semillas por configuración la comparación no es concluyente.

---

## Iteración 11 · `it11_sin_normalizar`

**Hipótesis.** La implementación normaliza los retornos del lote restando su media y dividiéndolos por su desviación estándar. Esta transformación puede hacer más comparables las señales de actualización entre lotes. Queremos comprobar si quitarla empeora el aprendizaje y mantenerla como decisión de implementación si el rendimiento cae.

**Cambio.** Desactivamos la normalización con `--no-normalize`. Mantenemos la observación propia de 10 dimensiones, la recompensa sparse, lote de 8 partidas, `lr 0.001`, sin baseline y el resto de parámetros de la iteración 2. La comparación principal es con `it02_peligro`.

```bash
python experiments_3/lab_3_3_reinforce.py --obs custom --reward sparse --batch-episodes 8 --lr 0.001 --no-normalize --seeds 0,1 --steps 100000 --tag it11_sin_normalizar
```

**Predicción.** Antes del lanzamiento se planteó que quitar la normalización empeoraría el aprendizaje.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre |
|---|---|---|---|---|---|---|---|---|---|---|---|
| it11_sin_normalizar | REINFORCE | custom | sparse | 2 | 100.141 | 0,21 | [0,08, 0,33] | 0,21 | 54 % | 1 % | 45 % |

- En la última evaluación, la semilla 0 obtuvo 0,15 manzanas y la semilla 1 obtuvo 0,20.

Frente a la iteración 2, el promedio de las últimas evaluaciones baja de 9,48 a 0,21 manzanas por partida. Los finales por pared aumentan del 1 % al 54 %. Con solo dos semillas, la estimación es exploratoria. El resultado muestra que la configuración sin normalización rindió peor en esta prueba, pero no mide directamente la magnitud ni la variabilidad de los gradientes.

**Decisión.** Se mantiene la normalización para REINFORCE en esta configuración, ya que al desactivarla el rendimiento observado cayó considerablemente. Una posible explicación es que, con recompensas sparse y retornos mayoritariamente negativos, centrar y escalar los retornos ayuda a conservar una señal de actualización más comparable entre lotes. Sin embargo, este mecanismo no se comprobó directamente; el experimento solo compara el rendimiento final. La conclusión debe considerarse provisional porque se utilizaron dos semillas.

---

## Iteración 12 · `it12_mas_neuronas`

**Hipótesis.** La observación propia tiene 10 valores y la red de 64 neuronas podría ser suficiente para procesarla. Aumentamos el tamaño a 128 para comprobar si la capacidad de la red limita el aprendizaje; si no es el caso, no esperamos una mejora clara.

**Cambio.** Aumentamos únicamente el tamaño de la capa oculta de 64 a 128 neuronas con `--hidden 128`. Mantenemos la observación propia de 10 dimensiones, la recompensa sparse, lote de 8 partidas, `lr 0.001`, normalización y sin baseline. La comparación principal es con `it02_peligro`.

```bash
python experiments_3/lab_3_3_reinforce.py --obs custom --reward sparse --batch-episodes 8 --lr 0.001 --hidden 128 --seeds 0,1 --steps 100000 --tag it12_mas_neuronas
```

**Predicción.** La expectativa era que 128 neuronas mejoraran el resultado si la capacidad de la red era el límite. No consta si esta predicción se anotó en `DIARIO.md` antes del lanzamiento.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre |
|---|---|---|---|---|---|---|---|---|---|---|---|
| it12_mas_neuronas | REINFORCE | custom | sparse | 2 | 100.470 | 7,52 | [7,17, 7,87] | 7,52 | 2 % | 37 % | 62 % |

- En la última evaluación, la semilla 0 obtuvo 18,90 manzanas y la semilla 1 obtuvo 2,35.

Frente a la iteración 2, con 64 neuronas y 9,48 manzanas por partida, la media de esta iteración es 7,52. Los intervalos de confianza se solapan y las causas de finalización tienen una composición parecida. Con dos semillas no hay evidencia suficiente de que 128 neuronas mejore el resultado ni de que el tamaño de la red no importe en general.

**Decisión.** Se descarta el aumento a 128 neuronas para esta configuración y se mantiene el tamaño de 64. No se observa una mejora frente a la referencia y la semilla 1 termina con un resultado bajo. La conclusión es provisional, dado que solo se probaron dos semillas.

---

## Iteración 13 · `it13_gamma_bajo`

**Hipótesis.** Con recompensa sparse, el factor de descuento γ decide cuánto pesa la manzana lejana en el retorno de cada acción. Con γ = 0,99 el horizonte efectivo es de unos 100 pasos y con γ = 0,95 baja a unos 20. Un horizonte más corto puede reducir la varianza del retorno, aunque también hace que comer pese menos. Queremos comprobar si γ es una palanca relevante en este presupuesto.

**Cambio.** Solo `--gamma 0.95` (antes 0,99). Mantenemos la observación propia de 10 dimensiones, la recompensa sparse, lote de 8 partidas, sin baseline, 2 semillas y 100.000 pasos. La comparación principal es con `it02_peligro`.

```bash
python experiments_3/lab_3_3_reinforce.py --obs custom --reward sparse --gamma 0.95 --seeds 0,1 --steps 100000 --tag it13_gamma_bajo
```

**Predicción.** Antes del lanzamiento, se esperaba obtener un resultado parecido al de la iteración 2, ya que con γ = 0,95 la manzana conserva un 36 % de su valor a 20 pasos.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre |
|---|---|---|---|---|---|---|---|---|---|---|---|
| it13_gamma_bajo | REINFORCE | custom | sparse | 2 | 100.414 | 8,27 | [7,62, 8,93] | 8,27 | 2 % | 38 % | 60 % |

- Semilla 0: 0,20 manzanas a los 25.000 pasos, 5,55 a los 50.000, 12,10 a los 75.000 y 9,15 en la última evaluación.
- Semilla 1: 1,95 manzanas a los 25.000 pasos, 4,45 a los 50.000, 4,50 a los 75.000 y 13,90 en la última evaluación.

Frente a la iteración 2 (9,48 manzanas; pared 1 %, cuerpo 50 %, hambre 49 %), el resultado es parecido: 8,27 manzanas y una composición de finales similar. Los intervalos de confianza se solapan ([7,62, 8,93] frente a [6,82, 12,13]). La semilla 0 despega entre los 25.000 y los 50.000 pasos, mientras que la semilla 1 se mantiene en torno a 4,5 manzanas entre los 50.000 y los 75.000 y solo sube a 13,90 en la última evaluación, así que las curvas siguen siendo irregulares.

**Decisión.** No se aprecia una diferencia clara con 2 semillas, por lo que se mantiene γ = 0,99. Con recompensa sparse, γ = 0,95 no parece una palanca relevante en este presupuesto, el resultado queda dentro del rango de la iteración 2.

---

## Iteración 14 · `it14_gamma_alto`
 
**Hipótesis.** Complementa la iteración 13, en la que se probó 0,95. En este caso, se aumenta γ para dar más peso a las recompensas futuras y alargar el horizonte temporal, de modo que el agente pueda tener más en cuenta las consecuencias a largo plazo de sus acciones.
 
**Cambio.** Solo `--gamma 0.995`. Mantenemos la observación propia de 10 dimensiones, la recompensa sparse, lote de 8 partidas, sin baseline, 2 semillas y 100.000 pasos. La comparación principal es con `it02_peligro`.
 
```bash
python experiments_3/lab_3_3_reinforce.py --obs custom --reward sparse --gamma 0.995 --seeds 0,1 --steps 100000 --tag it14_gamma_alto
```
 
**Predicción.** Antes del lanzamiento, se esperaba obtener un resultado parecido al de la iteración 2, aunque un horizonte mayor podría aumentar la variabilidad entre semillas.
 
**Resultado.**
 
| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre |
|---|---|---|---|---|---|---|---|---|---|---|---|
| it14_gamma_alto | REINFORCE | custom | sparse | 2 | 100.033 | 6,67 | [4,88, 8,45] | 6,67 | 1 % | 28 % | 71 % |

**Decisión.** No se observa una mejora respecto a la iteración 2. Aunque se ha aumentado γ hasta 0,995, el resultado no indica que alargar el horizonte aporte ventajas claras con recompensa sparse. Con solo 2 semillas no se pueden extraer conclusiones definitivas, por lo que se mantiene γ = 0,99.
 
---

## Iteración 15 · `it15_recompensa_distancia`

**Hipótesis.** En la iteración 2, con observación custom y recompensa sparse, el 49 % de las partidas acabó por hambre, evitar morir no bastaba para que la política fuera hacia la manzana. La recompensa `distance` añade una señal positiva al acercarse y negativa al alejarse. Manteniendo la observación custom de 10 dimensiones, debería reducir los finales por hambre y conservar o superar las 9,5 manzanas de la iteración 2.

**Cambio.** Solo la recompensa respecto a la iteración 2: `sparse` → `distance`. Se mantienen la observación custom de 10 dimensiones, REINFORCE sin baseline y los demás parámetros por defecto. La base de comparación es la iteración 2.

```bash
python experiments_3/lab_3_3_reinforce.py --obs custom --reward distance --seeds 0,1 --steps 100000 --tag it15_recompensa_distancia
```

**Predicción.** Escrita antes de lanzar. Esperaba mantener o superar 9,5 manzanas y reducir los finales por hambre frente a la iteración 2.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre |
|---|---|---|---|---|---|---|---|---|---|---|---|
| it15_recompensa_distancia | REINFORCE | custom | distance | 2 | 100.001 | 9,25 | [8,33, 10,17] | 9,25 | 1 % | 86 % | 13 % |

La tabla usa la media de las últimas 3 evaluaciones por semilla. Las evaluaciones impresas al último checkpoint dieron 13,85 manzanas para la semilla 0 y 10,05 para la semilla 1. Frente a la iteración 2 (9,48 manzanas, 49 % hambre y 50 % cuerpo), la iteración 15 mantiene prácticamente las mismas manzanas (9,25), baja el hambre al 13 %, pero los finales por cuerpo suben al 86 %. La predicción se cumple parcialmente, reduce el hambre, pero no supera las manzanas de la referencia. Solo hay 2 semillas; no se compara el retorno porque la recompensa es distinta.

**Decisión.** Resultado prometedor frente a sparse para reducir el hambre, pero no es una mejora global demostrada, los finales se desplazan principalmente a choques con el cuerpo. Confirmar con más semillas y un control sparse emparejado antes de decidir.

---

## Iteración 16 · `it16_distance_mas_semillas`

**Hipótesis.** Comprobar si el rendimiento de la it15 se mantiene con cinco semillas nuevas y el doble de pasos, alrededor de 9,5 manzanas por partida y menos finales por hambre que con la recompensa sparse.

**Cambio.** Confirmación de la misma configuración `distance` de la it15; se amplía el presupuesto a 200 000 pasos y se usan las semillas 2–6. La observación custom de 10 dimensiones y REINFORCE sin baseline se mantienen. Aún no se había ejecutado el control `sparse` con esas mismas semillas y pasos al lanzar it16.

```bash
python experiments_3/lab_3_3_reinforce.py --obs custom --reward distance --seeds 2-6 --steps 200000 --tag it16_distance_mas_semillas
```

**Predicción.** Escrita antes de lanzar. El objetivo era comprobar si se reproducía el resultado de it15 con más semillas.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre |
|---|---|---|---|---|---|---|---|---|---|---|---|
| it16_distance_mas_semillas | REINFORCE | custom | distance | 5 | 200.562 | 9,55 | [8,38, 10,74] | 9,57 | 0 % | 74 % | 26 % |

La tabla usa la media de las últimas 3 evaluaciones de cada semilla. El promedio de 9,55 confirma que el nivel de manzanas de la iteración 15 (9,25) se mantiene; el hambre queda en 26 % y el 74 % acaba por cuerpo. El resultado es compatible con la hipótesis, pero falta compararlo directamente con sparse, la iteración 2 usó solo 2 semillas y 100 000 pasos, por lo que no es el control emparejado de esta confirmación.

**Decisión.** `distance` mantiene alrededor de 9,5 manzanas en cinco semillas, pero el cuerpo sigue siendo la causa dominante de finalización.

---

## Iteración 17 · `it17_sparse_control`

**Hipótesis.** La iteración 16 mostró que la recompensa `distance` mantiene unas 9,5 manzanas con 5 semillas y 200 000 pasos, pero no tenemos un control `sparse` en las mismas condiciones: la iteración 2 usó solo 2 semillas y 100 000 pasos. Sin ese control no podemos saber si `distance` aporta algo de verdad.

**Cambio.** Solo la recompensa respecto a la iteración 16: `distance` → `sparse`. Mismas semillas (2–6), mismos pasos (200 000), misma observación custom de 10 dimensiones y REINFORCE sin baseline.

```bash
python experiments_3/lab_3_3_reinforce.py --obs custom --reward sparse --seeds 2-6 --steps 200000 --tag it17_sparse_control
```

**Predicción.** Algo menos de manzanas que la iteración 16 (entre 8 y 9,5) y más partidas acabadas por hambre, porque sin `distance` no hay ninguna señal que empuje hacia la manzana.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it17_sparse_control | REINFORCE | custom | sparse | 5 | 200.249 | 9,65 | [5,46, 12,58] | 11,07 | 3 % | 43 % | 54 % | recompensa |

Comparación con la iteración 16 (usan las mismas semillas y pasos, solo cambia la recompensa):

| Recompensa | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre |
|---|---|---|---|---|---|---|
| distance (it16) | 9,55 | [8,38, 10,74] | 9,57 | 0 % | 74 % | 26 % |
| sparse (it17) | 9,65 | [5,46, 12,58] | 11,07 | 3 % | 43 % | 54 % |

La media es prácticamente igual (9,65 frente a 9,55) y los intervalos se solapan casi por completo, así que no hay diferencia clara en manzanas. La predicción de manzanas no se cumple (esperábamos algo menos de 9,5), pero sí la de las causas de fin de partida: con `sparse`, los finales por hambre suben del 26 % al 54 %. La diferencia importante está en la estabilidad, ya que el intervalo de `sparse` es casi el triple de ancho y su IQM (11,07) queda por encima de la media, lo que indica que algunas semillas aprenden muy bien y otras se quedan atascadas. Al ver jugar al agente (semilla 2) observamos que se mantiene cerca de la manzana dando vueltas pero finalmente muere de hambre ya que no alcanza la manzana, solo se acerca.

**Decisión.** `distance` no mejora las manzanas medias respecto a `sparse`, pero consigue el mismo rendimiento de forma mucho más estable entre semillas y reduce a la mitad las muertes por hambre, que era el problema que queríamos atacar. Nos quedamos con `distance` como recompensa final. Con `distance`, la causa principal de fin de partida pasa a ser el choque con el cuerpo (74 %). En la siguiente iteración añadimos el baseline para comprobar si reduce todavía más la varianza.

---

## Iteración 18 · `it18_baseline`

**Hipótesis.** REINFORCE actualiza la política con el retorno completo de cada partida, que cambia mucho de una partida a otra, y eso hace que el aprendizaje sea ruidoso. Un baseline (una red de valor que estima el retorno esperado en cada estado) resta esa estimación al retorno, de modo que la política solo aprende de lo que salió mejor o peor de lo esperado. Esto debería reducir la varianza y hacer el aprendizaje más estable entre semillas. La it05 lo probó con solo 2 semillas y quedó pendiente confirmarlo con 5.

**Cambio.** Solo añadir el baseline (`--baseline`) a la configuración elegida en la iteración 17. Observación custom de 10 dimensiones y recompensa `distance`. La base de comparación es la iteración 16 (misma configuración sin baseline, mismas semillas 2–6 y 200 000 pasos).

```bash
python experiments_3/lab_3_3_reinforce.py --obs custom --reward distance --baseline --seeds 2-6 --steps 200000 --tag it18_baseline
```

**Predicción.** Un intervalo de confianza más estrecho que el de la iteración 16 ([8,38, 10,74]) y una mejora pequeña en manzanas (entre 9,5 y 11). Las causas de fin de partida deberían ser parecidas a las de la iteración 16, con el cuerpo como causa principal, porque el baseline no le da al agente información nueva sobre su cuerpo.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it18_baseline | REINFORCE + baseline | custom | distance | 5 | 200.290 | 9,96 | [7,99, 12,12] | 9,76 | 0 % | 78 % | 22 % | baseline, recompensa |

`diario.py` compara con la iteración 17. La referencia real es la iteración 16 (9,55 manzanas, IC [8,38, 10,74]), de la que solo cambia el baseline. Las manzanas suben un poco, pero los intervalos se solapan. La predicción no se cumple: el intervalo es casi el doble de ancho, así que hay más variabilidad entre semillas, no menos. Al ver jugar al agente (semilla 2) observamos que la causa de muerte es el cuerpo. En este caso no se queda dando vueltas cerca de las manzanas, sino que las come y luego se choca con su propio cuerpo.

**Decisión.** El baseline no mejora claramente ni reduce la variabilidad. Con el mismo criterio que en la iteración 17, nos quedamos con la iteración 16 (`distance` sin baseline) como configuración final.

---

## Iteración 19 · `it19_ref`

**Hipótesis.** REINFORCE solo aprende al acabar cada partida. A2C y PPO usan un crítico y actualizan con trozos cortos de experiencia, así que deberían aprovechar mejor los mismos pasos. PPO, además, limita cuánto cambia la política en cada actualización.

**Cambio.** Solo el algoritmo: A2C y PPO (SB3) con la configuración final (obs custom, recompensa `distance`). Mismas semillas y pasos que la iteración 16.

```bash
python experiments_3/lab_3_3_referencia_sb3.py --obs custom --reward distance --seeds 2-6 --steps 200000 --tag it19_ref
```

**Predicción.** PPO > A2C ≥ REINFORCE (9,55 manzanas).

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it19_ref_a2c | A2C | custom | distance | 5 | 200.000 | 14,66 | [12,82, 16,55] | 14,29 | 0 % | 100 % | 0 % | algoritmo |
| it19_ref_ppo | PPO | custom | distance | 5 | 200.704 | 22,15 | [21,30, 22,96] | 22,32 | 0 % | 100 % | 0 % | algoritmo |

Frente a REINFORCE con el mismo diseño (iteración 16, 9,55 manzanas), A2C sube a 14,66 y PPO a 22,15, más del doble. Los intervalos no se solapan, así que la diferencia es clara. La predicción se cumple (PPO > A2C > REINFORCE). PPO es además el más estable (intervalo más estrecho). Con A2C y PPO ya no hay finales por hambre, el 100 % acaba contra el cuerpo. 

**Decisión.** A2C y PPO superan claramente a REINFORCE porque aprenden en cada paso con un crítico. El límite ahora es la observación: solo ve las casillas vecinas y no anticipa cuándo se encierra. En la iteración 20 probamos el tamaño del tablero con REINFORCE.

---

## Iteración 20 · `it20_tablero8`

**Hipótesis.** En la iteración 16 la mayoría de partidas acaban contra el cuerpo. Un tablero más pequeño acerca la manzana y facilita aprender, pero deja menos espacio, así que la serpiente se encerrará antes.

**Cambio.** Solo el tamaño del tablero, pasa a ser de 12 × 12 a 8 × 8, con la configuración final de REINFORCE. Mismas semillas y pasos.

```bash
python experiments_3/lab_3_3_reinforce.py --obs custom --reward distance --grid 8 --seeds 2-6 --steps 200000 --tag it20_tablero8
```

**Predicción.** Menos finales por hambre y más por cuerpo. Puede que las manzanas bajen, porque en 8 × 8 caben menos.

**Resultado.**

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it20_tablero8 | REINFORCE | custom | distance | 5 | 200.031 | 10,64 | [8,69, 12,56] | 10,74 | 1 % | 84 % | 16 % | algoritmo, tablero |

La referencia es la iteración 16 (9,55 manzanas en 12 × 12), de la que solo cambia el tablero. Las manzanas suben ligeramente, pero los intervalos se solapan, así que no hay diferencia clara. Se cumple la predicción de los finales: el hambre baja del 26 % al 16 % y el cuerpo sube del 74 % al 84 %. En el GIF vemos que la serpiente come 7 manzanas y acaba chocando con su cuerpo, igual que la mayoría de partidas de la tabla.

**Decisión.** Reducir el tablero no cambia las manzanas, solo hace que el agente se encierre antes.

| Iteración | Algoritmo | Obs | Recompensa | Semillas | Pasos | Manzanas | IC 95 % | IQM | Pared | Cuerpo | Hambre | Cambia respecto a la anterior |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| it01_original | REINFORCE | original | sparse | 2 | 100.028 | 0,09 | [0,07, 0,12] | 0,09 | 100 % | 0 % | 0 % | punto de partida |
| it02_peligro | REINFORCE | custom | sparse | 2 | 100.726 | 9,48 | [6,82, 12,13] | 9,48 | 1 % | 50 % | 49 % | obs |
| it03_libres | REINFORCE | custom | sparse | 2 | 100.053 | 0,54 | [0,37, 0,72] | 0,54 | 0 % | 0 % | 100 % | código de la observación |
| it04_penalizacion | REINFORCE | custom | custom | 2 | 100.123 | 4,90 | [4,62, 5,18] | 4,90 | 1 % | 13 % | 86 % | recompensa, código de la observación |
| it05_baseline | REINFORCE + baseline | custom | sparse | 2 | 100.156 | 3,69 | [0,98, 6,40] | 3,69 | 2 % | 13 % | 84 % | baseline, recompensa, código de la observación |
| it06_sin_direccion | REINFORCE | custom | sparse | 2 | 100.259 | 1,75 | [1,17, 2,33] | 1,75 | 1 % | 4 % | 95 % | baseline, código de la observación |
| it07_lote32 | REINFORCE | custom | sparse | 2 | 100.588 | 1,84 | [0,37, 3,32] | 1,84 | 0 % | 4 % | 96 % | código de la observación, partidas por lote |
| it08_lote4 | REINFORCE | custom | sparse | 2 | 100.171 | 7,64 | [4,52, 10,77] | 7,64 | 0 % | 22 % | 78 % | partidas por lote |
| it09_lr_bajo | REINFORCE | custom | sparse | 2 | 100.273 | 0,72 | [0,55, 0,90] | 0,72 | 1 % | 1 % | 98 % | código de la observación, lr, partidas por lote |
| it10_lr_alto | REINFORCE | custom | sparse | 2 | 100.651 | 6,55 | [6,47, 6,63] | 6,55 | 8 % | 28 % | 64 % | lr |
| it11_sin_normalizar | REINFORCE | custom | sparse | 2 | 100.141 | 0,21 | [0,08, 0,33] | 0,21 | 54 % | 1 % | 45 % | lr, normalización |
| it12_mas_neuronas | REINFORCE | custom | sparse | 2 | 100.470 | 7,52 | [7,17, 7,87] | 7,52 | 2 % | 37 % | 62 % | neuronas, normalización |
| it13_gamma_bajo | REINFORCE | custom | sparse | 2 | 100.414 | 8,27 | [7,62, 8,93] | 8,27 | 2 % | 38 % | 60 % | γ, neuronas |
| it14_gamma_alto | REINFORCE | custom | sparse | 2 | 100.033 | 6,67 | [4,88, 8,45] | 6,67 | 1 % | 28 % | 71 % | γ |
| it15_recompensa_distancia | REINFORCE | custom | distance | 2 | 100.001 | 9,25 | [8,33, 10,17] | 9,25 | 1 % | 86 % | 13 % | recompensa, γ |
| it16_distance_mas_semillas | REINFORCE | custom | distance | 5 | 200.372 | 9,55 | [8,38, 10,74] | 9,57 | 0 % | 74 % | 26 % | pasos |
| it17_sparse_control | REINFORCE | custom | sparse | 5 | 200.249 | 9,65 | [5,46, 12,58] | 11,07 | 3 % | 43 % | 54 % | recompensa |
| it18_baseline | REINFORCE + baseline | custom | distance | 5 | 200.290 | 9,96 | [7,99, 12,12] | 9,76 | 0 % | 78 % | 22 % | baseline, recompensa |
| it19_ref_a2c | A2C | custom | distance | 5 | 200.000 | 14,66 | [12,82, 16,55] | 14,29 | 0 % | 100 % | 0 % | algoritmo |
| it19_ref_ppo | PPO | custom | distance | 5 | 200.704 | 22,15 | [21,30, 22,96] | 22,32 | 0 % | 100 % | 0 % | algoritmo |
| it20_tablero8 | REINFORCE | custom | distance | 5 | 200.031 | 10,64 | [8,69, 12,56] | 10,74 | 1 % | 84 % | 16 % | algoritmo, tablero |