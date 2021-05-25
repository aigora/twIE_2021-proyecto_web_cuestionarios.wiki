# Bienvenidos a la Web de Cuestionarios variados
En esta Web podrás realizar diferentes cuestionarios para poner a prueba tus conocimientos sobre diversos temas.  
El objetivo es observar el nivel de intelecto, como también aprender del tema en cuestión.  
![2021-05-25 (6)](https://user-images.githubusercontent.com/79969508/119556568-7a0c2c80-bd9f-11eb-84ac-021766e20548.png) 
## · Funcionamiento de la pagina web
Como se indica en el diagrama de flujo, lo primero q se ve al iniciar el programa es el menú principal, donde tienes para elegir 6 opciones, 5 cuestionarios y la opción de cerrar el programa.  
 En el programa se han utilizado 2 librerías distintas, `Preguntas.h` y `Soluciones.h`, para organizar todos los cuestionarios.  
También se han usado varios ficheros individuales para cada cuestionario, dichos ficheros contienen las preguntas, opciones y respuestas correctas.  

![2021-05-25](https://user-images.githubusercontent.com/79969508/119539038-07458600-bd8c-11eb-9b9b-cf0a866c9a8a.png)  
El codigo de cada cuestionario es bastante similar, usando principalmente funciones `if` y `if - else` e incrementos en las variables para calcular las puntuaciones.  
![2021-05-25 (7)](https://user-images.githubusercontent.com/79969508/119557318-509fd080-bda0-11eb-9129-c59d45aadedd.png)  
Aquí se puede ver como ejemplo el codigo usado para el test de personalidad.  

  
## Menú Principal:  
Esto es lo que se vería al ejecutar el programa:  
  

![2021-05-25 (1)](https://user-images.githubusercontent.com/79969508/119541541-cef37700-bd8e-11eb-97cf-04dfb2e34187.png)  

### 1.Personalidad:
Para el cuestionario de personalidad se buscaron 4 personalidades, opuestas dos a dos, y se escribieron sus debidas preguntas y descripciones, una personalidad por integrante.  
Las personalidades son:  
* Social/Tímido  
* Egocéntrico/Altruista  
  
Se realizan 30 preguntas de "a" y "b" divididas entre las 4 personalidades, 15 para Social/Tímido y otras 15 para Egocéntrico/Altruista. Dependiendo del numero de "a" o "b" seleccionadas, aparecerá una de 8 personalidades junto a un abreve descripción (4 personalidades en caso de que no coincidan el numero de respuestas para dos personalidades, y otras 4 personalidades "conjuntas")  
![2021-05-25 (2)](https://user-images.githubusercontent.com/79969508/119546144-df5a2080-bd93-11eb-9c5e-7b6400d284f5.png)
### 2.Cultura:  
En este cuestionario se ha optado por preguntas de cultura a nivel general, de carácter curioso, que en su mayoría son bastante complicadas.  
En total el cuestionario opta de 30 preguntas, de las cuales tendrá que acertar 15 o mas para aprobarlo. 
  
 
![2021-05-25 (3)](https://user-images.githubusercontent.com/79969508/119553977-76c37180-bd9c-11eb-9b3b-ca779ae22925.png)  
  
Al final de dicho cuestionario aparecerá un mensaje distinto dependiendo de su puntuación:  
![2021-05-25 (4)](https://user-images.githubusercontent.com/79969508/119555580-4da3e080-bd9e-11eb-9fee-436ad3411417.png) 
### 3.Conducir:  
Es un cuestionario que simula un examen teórico para el carné de conducir, con 30 preguntas. En este caso únicamente tiene tres oportunidades de fallar  
entre todas las preguntas, aprobando el test siempre y cuando el número de aciertos sea como mínimo 27.  
Cada pregunta consta de tres opciones, de manera similar al cuestionario de cultura, pero en este caso la descripción final es distinta ya que se requiere un menor numero de fallos para aprobar.  
![2021-05-25 (5)](https://user-images.githubusercontent.com/79969508/119555898-ab382d00-bd9e-11eb-8e22-1a5a31f4f43b.png)
### 4.Geografía:  
Consta de 30 preguntas, basadas en su mayoría, en saber la capital de distintos países del mundo.  
Al igual que en el cuestionario de cultura, es necesario acertar 15 de las 30 preguntas para poder aprobarlo.
### ·5.Deportes:  
Este cuestionario se divide en diferentes apartados de 5 preguntas cada uno:  
* Deporte General  
* JJ.OO.  
* Fútbol Español  
* Tenis  
* Baloncesto  
  
Son preguntas difíciles que buscan enseñar aspectos no conocidos sobre el deporte. El cuestionario se puntuara de la misma manera que el de cultura o países, necesitando 15 aciertos para aprobar.  

![2021-05-25 (8)](https://user-images.githubusercontent.com/79969508/119558747-1a635080-bda2-11eb-8974-e089191fa50b.png)
