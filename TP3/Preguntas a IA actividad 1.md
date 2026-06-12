**Explícame como poder realiza esta actividad**



**1. Pedir el nombre del componente**

Usas prompt() para que el usuario escriba el nombre.



let componente = prompt("Ingrese el nombre del componente:");



**2. Pedir la cantidad en stock**

También usas prompt(), pero como el dato debe ser un número, lo convertís con Number().



let stock = Number(prompt("Ingrese la cantidad actual en stock:"));



**3. Validar los datos ingresados**

Verificar que sea un número



if (isNaN(stock)) {

&#x20;   alert("Error: Debe ingresar un número.");

}



Verificar que no sea negativo



else if (stock < 0) {

&#x20;   alert("Error: El stock no puede ser negativo.");

}



**4. Determinar el estado del stock**

Si los datos son correctos, usas if, else if y else.



if (stock < 3) {

&#x20;   estado = "Pedido urgente";

}

else if (stock >= 3 \&\& stock <= 10) {

&#x20;   estado = "Stock bajo, considerar reponer";

}

else {

&#x20;   estado = "Stock suficiente";

}



¿Qué hace cada condición?

Menor que 3 → Pedido urgente

Entre 3 y 10 → Stock bajo

Mayor que 10 → Stock suficiente



**5. Mostrar el resumen**

Finalmente mostrás toda la información:



alert(

&#x20;   "Componente: " + componente +

&#x20;   "\\nCantidad actual: " + stock +

&#x20;   "\\nEstado: " + estado

);









