# Experimentación
A continuación se listan las iteraciones de GRASP con un máximo de 1000 iteraciones. Donde para la búsqueda local las condiciones de corte son, que encuentre el mejor del vecindario, o bien que haya mejorado casi nada (1%) cada 5 iteraciones en N/2 veces. Para instancias donde no se vean las 1000 iteraciones es debido a que fueron recortadas ya que, como los picos se aplanan, quería tener mejor visualización de los resultados.

![image](https://user-images.githubusercontent.com/57112653/177588659-fd510e7d-e6be-46a1-9d63-cf7475d70278.png)  
1 iteración sin desperdiciar tiempo de cómputo   

---

![image](https://user-images.githubusercontent.com/57112653/177589200-f31a449f-ad10-44f8-9164-1bf6c81e7d8c.png)  
2 iteraciones sin desperdiciar tiempo de cómputo   

---

![image](https://user-images.githubusercontent.com/57112653/177589524-8695e85d-5224-4e4d-bd4a-d21660badf25.png)  
3 iteraciones sin desperdiciar tiempo de cómputo   

---

![image](https://user-images.githubusercontent.com/57112653/177589941-f46e8592-8422-4f1c-97dc-c968ea818239.png)  
2 iteraciones sin desperdiciar tiempo de cómputo   

---

![image](https://user-images.githubusercontent.com/57112653/177593573-766a55d5-21b5-4763-b427-466afda48aad.png)  
14 iteraciones sin desperdiciar tiempo de cómputo   

---

![image](https://user-images.githubusercontent.com/57112653/177594024-9c6f1204-c10e-47ad-a18e-b266f3cac2aa.png)  
9 iteraciones sin desperdiciar tiempo de cómputo   

---

![image](https://user-images.githubusercontent.com/57112653/177592387-df20529a-0a4f-43e1-bc1f-c34eaa0d0839.png)  
17 iteraciones sin desperdiciar tiempo de cómputo   

---

![image](https://user-images.githubusercontent.com/57112653/177599912-8f7caec7-a180-44e3-8970-a5aec133886c.png)  
29 iteraciones sin desperdiciar tiempo de cómputo   

---

![image](https://user-images.githubusercontent.com/57112653/177596493-51ce299e-e555-49ca-bca2-4c6f5569ebaa.png)  
10 iteraciones sin desperdiciar tiempo de cómputo   

---

![image](https://user-images.githubusercontent.com/57112653/177598877-289eeaae-6db9-4f70-b4ba-1aa129f76585.png)  
16 iteraciones sin desperdiciar tiempo de cómputo   

---

![image](https://user-images.githubusercontent.com/57112653/177600758-fe77cf3c-4548-4a42-bbf0-c5937a991f87.png)  
24 iteraciones sin desperdiciar tiempo de cómputo   

---

![image](https://user-images.githubusercontent.com/57112653/177601388-06c7135b-8a4e-453d-ac9f-da3391a8b947.png)  
11 iteraciones sin desperdiciar tiempo de cómputo   

---

![image](https://user-images.githubusercontent.com/57112653/177592811-a9a48c7d-4a36-4ef5-a135-eccb5cf31e71.png)  
51 iteraciones sin desperdiciar tiempo de cómputo   

---

![image](https://user-images.githubusercontent.com/57112653/177603619-0c42edcb-6536-476a-be64-8caefebae95b.png)  
43 iteraciones sin desperdiciar tiempo de cómputo  

---

![image](https://user-images.githubusercontent.com/57112653/177595876-89f3e63f-d27b-4a89-9056-05e8ffc6c579.png)  
40 iteraciones sin desperdiciar tiempo de cómputo   

---

![image](https://user-images.githubusercontent.com/57112653/177609621-5961af49-952c-46de-8038-00f954ae4044.png)  
116 iteraciones sin desperdiciar tiempo de cómputo  

# Gráfico final de instancias
Este gráfico fue construido redondeando los resultados obtenidos en la fase de experimentación a criterio propio y a su vez manteniendo un equilibrio entre tiempo de ejecución y calidad de la solución. 
![image](https://user-images.githubusercontent.com/57112653/177610207-6d66394b-7859-4d8e-bccf-9a1ccbe9c723.png)

# Conclusión
Basándome en los resultados obtenidos, concluyo que la mejor forma de obtener resultados cercanos al óptimo sin desperdiciar tiempo de cómputo en cuanto a iteraciones de GRASP es de el 60% de N, siendo N la cantidad de ciudades. Basándome en el general de los resultados concluyo que este porcentaje es el que mejor equilibra las iteraciones de GRASP entre las instancias chicas y las grandes.

Estas pruebas fueron hechas dos veces, en la primera la condición de corte de búsqueda local era que encuentre el mejor del vecindario, o bien que haya mejorado casi nada (10%) en N/2 veces, que como resultado me dió de hacer N iteraciones de GRASP. Pero en clase con los profesores entendí que estaba siendo demasiado exigente con la búsqueda local, por lo que refactoricé la condición de corte por la mencionada al incio y obtuve estos resultados que poseen mejor calidad de soluciones en cada iteración de GRASP.