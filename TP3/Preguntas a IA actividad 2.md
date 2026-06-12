Explícame como poder realiza esta actividad



**1. Solicitar el número**

Primero pedís al usuario que ingrese un número del 1 al 5:



let opcion = Number(prompt("Ingrese un número del 1 al 5"));



**2. Crear la estructura switch**

La variable opcion se evalúa dentro del switch.



switch(opcion) {

&#x20;   case 1:

&#x20;       alert("Registrar número de serie y estado general");

&#x20;       break;



&#x20;   case 2:

&#x20;       alert("Controlar temperatura durante el funcionamiento");

&#x20;       break;



&#x20;   case 3:

&#x20;       alert("Ejecutar una prueba de rendimiento");

&#x20;       break;



&#x20;   case 4:

&#x20;       alert("Verificar espacio disponible y estado del almacenamiento");

&#x20;       break;



&#x20;   case 5:

&#x20;       alert("Comprobar conexiones eléctricas");

&#x20;       break;



&#x20;   default:

&#x20;       alert("Opción no válida");

}



**3. ¿Qué hace cada parte?**

case 1: Si el usuario ingresa 1.

case 2: Si ingresa 2.

case 3: Si ingresa 3.

case 4: Si ingresa 4.

case 5: Si ingresa 5.

default: Si ingresa cualquier otro número.



El break es importante porque evita que se ejecuten los demás casos.





