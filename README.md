
# Tip Calculator

> A Java-based tip calculator with a graphical user interface and a hidden mini-game Easter egg.

> Calculadora de propinas con interfaz gráfica desarrollada en Java, con un Easter Egg escondido en forma de minijuego.
---

<p align="center">
  <img width="977" height="482" alt="image" src="https://github.com/user-attachments/assets/f5736b6b-a45c-4968-9bea-5e20b3147123" />
</p>

---

<h1 align="center">English</h1>

## About the Application

**Tip Calculator** is a desktop application that calculates how much to tip based on the price of a service or product and a percentage selected by the user.

The application guides the user through a series of prompts, which can be answered using an on-screen numeric keypad. Users can choose from four preset percentages (**5%, 10%, 15% and 20%**) or enter a custom value. Once completed, the application displays a receipt showing the original price, the tip amount and the final total. Users can then start a new calculation or exit the application.

## Development

The idea was to keep everything within a single window. On one side, there is a display where the application asks questions and shows the user's input, working much like a chat interface. On the other side, there is a keypad for entering responses. This way, questions, answers and the final receipt are all displayed in the same place, one below another.

The visual design follows a retro aesthetic inspired by old computer terminals, with a dark background and green text. No external images were used: every visual element, including the mini-game, is drawn entirely through code.

Each time a tip is calculated, the receipt is saved to a `Recibos.txt` file inside the project folder. Any subsequent receipts are appended to the same file, creating a complete history of all calculations.

The application also hides an **Easter egg**. To unlock it, the user must make **three input mistakes**, such as pressing ENTER without entering any data. After the third mistake, a window called **CASTIGO** opens, launching a mini-game in which percentages fall from the top of the screen. The player must collect them by moving a basket using the arrow keys.

To exit the mini-game, the player must reach a target percentage of **50%** by collecting the falling percentages. If no percentages are collected for a while, the target gradually increases. If it reaches **100%**, the game automatically closes and the user is charged double the original price.

The percentage reached when exiting the mini-game becomes the tip percentage applied to the receipt. In other words, the user no longer gets to choose how much to tip: the punishment decides!

<p align="center">
  <img width="276" height="280" alt="image" src="https://github.com/user-attachments/assets/f68962ad-02e6-480d-8935-f863fa29b818" />
</p>

## Project Context

This project was developed as an academic assignment for the Programming course in the Cross-Platform Application Development program at CPR Plurilingüe Karbo.

It was based on several programs developed earlier during the course, from which different components were reused and adapted: a calculator with a graphical user interface, a temperature converter with a menu and input validation, and a fruit-catching game featuring a basket, which eventually inspired the Easter egg.

To run the application, open the project in **NetBeans** and execute the `CalculadoraPropinas` class.

---

<h1 align="center">Español</h1>

## Sobre el programa

**Calculadora de Propinas** es una aplicación de escritorio que calcula cuánto dejar de propina a partir del precio de un servicio o producto y de un porcentaje elegido por el usuario.

El programa va preguntando los datos y el usuario responde mediante un teclado numérico en pantalla. Se puede elegir uno de los porcentajes fijos (**5%, 10%, 15% y 20%**) o introducir cualquier otro valor. Al terminar, muestra un recibo con el precio base, la propina y el total, y permite realizar otro cálculo o salir.

## Desarrollo

La idea era tenerlo todo en una misma ventana. A un lado, una pantalla donde el programa pregunta y el usuario ve lo que escribe, como si de un chat se tratase; al otro lado, el teclado para poder responder. De esta forma, las preguntas, las respuestas y el recibo final aparecen en el mismo sitio, uno debajo de otro.

En cuanto al diseño, se buscó un aspecto retro, como el de una terminal antigua, con fondo oscuro y letras en verde. No se ha usado ninguna imagen: todo, incluido el minijuego, está dibujado mediante código.

Cada vez que se calcula una propina, el recibo se guarda en un archivo `Recibos.txt` dentro de la carpeta del proyecto. Si se hacen más cálculos, los nuevos recibos se van añadiendo al mismo archivo, uno debajo de otro, creando un historial con todos ellos.

El programa también esconde un **Easter Egg**. Para llegar a él hay que equivocarse **tres veces** al introducir los datos, por ejemplo, pulsando ENTER sin escribir nada. Al tercer fallo, el programa abre una ventana llamada **CASTIGO**, un minijuego en el que caen porcentajes desde la parte superior de la pantalla y hay que recogerlos moviendo una cesta con las flechas del teclado.

Para salir del juego hay que alcanzar un objetivo del **50%** recogiendo dichos porcentajes. Si pasa un rato sin recoger ninguno, el objetivo empieza a subir poco a poco. Si llega al **100%**, el juego se cierra automáticamente y se paga el doble del precio original.

El porcentaje alcanzado al salir del minijuego se convierte en el porcentaje de propina aplicado al recibo. Es decir, el usuario ya no elige cuánto paga: lo decide el castigo.

<p align="center">
  <img width="276" height="280" alt="image" src="https://github.com/user-attachments/assets/f68962ad-02e6-480d-8935-f863fa29b818" />
</p>

## Contexto del proyecto

Este proyecto se realizó como actividad académica para la asignatura de Programación del ciclo de Desarrollo de Aplicaciones Multiplataforma (DAM) del CPR Plurilingüe Karbo.

Se partió de varios programas realizados anteriormente durante el curso, de los que se reutilizaron y adaptaron distintas partes: una calculadora con interfaz gráfica, un conversor de temperatura con menú y control de errores, y un juego de recoger frutas con una cesta, que dio lugar al Easter Egg.

Para ejecutarlo, abre el proyecto con **NetBeans** y ejecuta la clase `CalculadoraPropinas`.
