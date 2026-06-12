**1. Pedir el nombre del equipo**



let equipo = prompt("Ingrese el nombre del equipo:");



prompt() muestra una ventana para que el usuario escriba algo.



**2. Pedir la prioridad**



let prioridad = Number(prompt(

&#x20;   "Ingrese el nivel de prioridad:\\n" +

&#x20;   "1 = Baja\\n" +

&#x20;   "2 = Media\\n" +

&#x20;   "3 = Alta"

));



Se usa Number() porque el usuario ingresa un número.



**3. Utilizar SWITCH**

El switch sirve para elegir una opción entre varias.



switch (prioridad) {

&#x20;   case 1:

&#x20;       mensajePrioridad = "La tarea puede programarse para los próximos días.";

&#x20;       break;



&#x20;   case 2:

&#x20;       mensajePrioridad = "La tarea debe realizarse esta semana.";

&#x20;       break;



&#x20;   case 3:

&#x20;       mensajePrioridad = "La tarea requiere atención inmediata.";

&#x20;       break;



&#x20;   default:

&#x20;       alert("Nivel de prioridad no válido.");

}

¿Qué pasa aquí?



Si el usuario escribe:



1 → Prioridad Baja

2 → Prioridad Media

3 → Prioridad Alta

Otro número → Error



El break hace que el programa salga del switch cuando encuentra la opción correcta.



**4. Validar que la prioridad sea correcta**



if (prioridad >= 1 \&\& prioridad <= 3)



Esta condición significa:



"Solo continuar si la prioridad es 1, 2 o 3."



**5. Pedir los días transcurridos**



let dias = Number(prompt(

&#x20;   "Ingrese la cantidad de días transcurridos:"

));



**6. Utilizar IF, ELSE IF y ELSE**



if (dias < 3) {

&#x20;   seguimiento = "Seguimiento normal.";

}

else if (dias >= 3 \&\& dias <= 7) {

&#x20;   seguimiento = "Realizar control del estado de la tarea.";

}

else {

&#x20;   seguimiento = "Generar alerta por demora.";

}



**7. Crear el resumen**



let resumen =

"Nombre del equipo: " + equipo + "\\n" +

"Nivel de prioridad: " + prioridad + "\\n" +

"Mensaje de prioridad: " + mensajePrioridad + "\\n" +

"Cantidad de días transcurridos: " + dias + "\\n" +

"Estado de seguimiento: " + seguimiento;



Se juntan todos los datos en una sola variable.



**8. Mostrar el resultado**



alert(resumen);

console.log(resumen);



alert() muestra una ventana emergente.

console.log() muestra el resultado en la consola.





