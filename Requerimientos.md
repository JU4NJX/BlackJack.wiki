## REQUERIMIENTOS FUNCIONALES
|Código|Descripción|
|-|-|
|RF-01|	El sistema debe permitir al usuario iniciar una nueva partida de Blackjack, repartiendo inicialmente dos cartas al jugador y dos al crupier.|
|RF-02|	El sistema debe permitir al jugador solicitar cartas adicionales para aumentar su puntuación, siempre que no haya superado los 21 puntos.|
|RF-03|	El sistema debe permitir al jugador finalizar su turno y dar paso al turno del crupier.|
|RF-04|	El sistema debe calcular automáticamente el valor de las cartas del jugador y del crupier, considerando el valor especial del As (1 u 11).|
|RF-05|	El sistema debe comparar las puntuaciones y determinar si el jugador gana, pierde o empata, aplicando las reglas del Blackjack.|
|RF-06|	El sistema debe permitir iniciar una nueva partida después de finalizar la anterior, creando y barajando un nuevo mazo de cartas.|
|RF-07|	El sistema debe asignar automáticamente 2000 puntos al usuario al crear su cuenta.|
|RF-08|	El sistema debe registrar el historial de partidas de cada usuario en la base de datos.|
|RF-09|	El sistema debe mostrar la fecha en la que se realizó cada partida en el historial.|
|RF-10|	El sistema debe mostrar el resultado de cada partida, indicando si el jugador ganó, perdió o empató.|
|RF-11|	El sistema debe registrar la cantidad de puntos ganados o perdidos en cada partida.|
|RF-12|	El sistema debe actualizar automáticamente el saldo de puntos del usuario al finalizar cada partida, según el resultado obtenido y la apuesta realizada.|
|RF-13|	El sistema debe permitir al jugador realizar apuestas de 50, 100, 500 o 1000 puntos antes de iniciar una partida.|
|RF-14|	El sistema debe permitir al jugador apostar la totalidad de los puntos disponibles en su cuenta.|
|RF-15|	El sistema debe validar que el jugador tenga saldo suficiente para realizar la apuesta seleccionada.|
|RF-16|	El sistema debe impedir que el jugador modifique el valor de su apuesta una vez iniciada la partida.|
|RF-17|	El sistema debe duplicar el valor de la apuesta cuando el jugador gane la partida, devolviendo el valor apostado y entregando una ganancia equivalente a la apuesta.|
|RF-18|	El sistema debe descontar el valor de la apuesta cuando el jugador pierda la partida.|
|RF-19|	El sistema debe devolver el valor completo de la apuesta cuando el resultado de la partida sea un empate.|
|RF-20|	El sistema debe asignar automáticamente 500 puntos al jugador cuando su saldo llegue a cero después de perder una partida.|
|RF-21|	El sistema debe registrar el valor de la apuesta realizada en el historial de partidas.|
|RF-22|	El sistema debe mostrar el saldo actualizado del jugador después de finalizar cada partida.|

## REQUERIMIENTOS NO FUNCIONALES
|Nro|Descripción|
|-|-|
|RNF-01|	La interfaz gráfica desarrollada en Java Swing debe ser intuitiva, permitiendo al usuario identificar fácilmente las cartas, puntuaciones, saldo disponible y botones de acción.|
|RNF-02|	El sistema debe responder a las acciones del usuario en un tiempo máximo de 2 segundos, evitando retrasos perceptibles durante el desarrollo de la partida.|
|RNF-03|	El código fuente debe estar organizado mediante programación orientada a objetos, encapsulamiento y polimorfismo, facilitando su modificación, mantenimiento y ampliación.|
|RNF-04|	El sistema debe implementar los patrones de diseño MVC, State, Observer, Strategy y Factory Method para organizar y separar las responsabilidades del software.|
|RNF-05|	El sistema debe utilizar DTOs (Data Transfer Objects) para transportar información entre las diferentes capas de la aplicación.|
|RNF-06|	El sistema debe utilizar una base de datos para almacenar y mantener la información de los usuarios, sus puntos y el historial de partidas.|
|RNF-07|	El desarrollo del software debe aplicar la metodología TDD (Test-Driven Development), creando pruebas automatizadas antes de implementar la lógica correspondiente.|
|RNF-08|	El sistema debe garantizar la integridad del saldo de puntos, evitando valores negativos y actualizaciones inconsistentes durante las operaciones de apuestas.|

