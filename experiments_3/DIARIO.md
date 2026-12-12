# Diario de iteraciones · REINFORCE en el Snake

Nombre: Giovanna Lani, Sofía Fernández, Patricia Rodríguez, Joana Artetxe, Gaizka Carrasco
Uso de asistentes de IA (para qué y en qué partes):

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

La comparación correcta es con la iteración 2, ya que ambas utilizan la misma observación y recompensa. Aunque `diario.py` indica también un cambio en la recompensa, esto se debe a que compara automáticamente con la iteración 4. En realidad, el único cambio respecto a la iteración 2 es la incorporación del baseline.

Los resultados empeoran respecto a la iteración 2, pasando de 9,48 a 3,69 manzanas por partida. Además, las dos semillas presentan resultados muy diferentes y el hambre sigue siendo la principal causa de finalización, con un 84 % de las partidas.

**Decisión.** Descartamos esta configuración por el momento, ya que no conseguimos mejorar los resultados ni reducir las diferencias entre semillas. Sin embargo, no descartamos definitivamente el uso del baseline, porque solo hemos probado dos semillas. Más adelante realizaremos una comparación con cinco semillas y 200.000 pasos para comprobar si realmente aporta alguna mejora. Mientras tanto, mantenemos la observación de 10 dimensiones de la iteración 2 como referencia y continuamos con las siguientes pruebas.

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

La comparación correcta es con la iteración 2, ya que ambas utilizan la recompensa sparse y no incorporan baseline. Aunque `diario.py` indica también un cambio en el baseline, esto se debe a que compara automáticamente con la iteración 5. En realidad, el único cambio respecto a la iteración 2 es la eliminación de la dirección one-hot, pasando de 10 a 6 dimensiones.

Los resultados empeoran considerablemente respecto a la iteración 2, pasando de 9,48 a 1,75 manzanas por partida. Además, las muertes por hambre aumentan del 49 % al 95 %, mientras que las muertes por colisión con el cuerpo bajan del 50 % al 4 %. Con `--watch`, las seis partidas terminan por hambre: seed 0 [1, 4, 0] y seed 1 [1, 3, 1]. En ambas semillas se observa un comportamiento parecido, con dificultades para conseguir manzanas.

**Decisión.** Descartamos esta modificación, ya que los resultados muestran que eliminar la dirección actual empeora considerablemente el aprendizaje. Por tanto, mantenemos la observación de 10 dimensiones de la iteración 2. Una posible explicación es que los indicadores de peligro no permiten distinguir qué dirección corresponde al cuello de la serpiente cuando también hay una pared o parte del cuerpo cerca. Sin esa información, al agente le puede resultar más difícil mantener una trayectoria adecuada hacia la manzana. No obstante, esta explicación todavía no está comprobada. También debemos tener en cuenta que solo hemos utilizado dos semillas y que la iteración 2 pudo obtener resultados especialmente favorables. Por ello, sería necesario confirmar la diferencia con más ejecuciones. En las siguientes iteraciones volveremos a utilizar la observación de la iteración 2 y probaremos cambios en los hiperparámetros para intentar mejorar la estabilidad del aprendizaje.

---
