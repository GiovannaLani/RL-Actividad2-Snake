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

**Cambio.** Ampliamos la observación de 10 a 14 dimensiones. Mantenemos los 10 valores anteriores y añadimos 4 valores que indican el número de casillas libres en línea recta en cada dirección

```
python experiments_3/lab_3_3_reinforce.py --obs custom --reward sparse --seeds 0,1 --steps 100000 --tag it03_libres
```

**Predicción.** Esperamos aumentar el número manzanas por partida y reducir las muertes por colisión con el cuerpo.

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