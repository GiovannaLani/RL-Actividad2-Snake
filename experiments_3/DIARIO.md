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