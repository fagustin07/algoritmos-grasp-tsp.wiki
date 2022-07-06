# Experimentación
A continuación se listan las iteraciones de GRASP con un máximo de 1000 iteraciones. Donde para la búsqueda local las condiciones de corte son, que encuentre el mejor del vecindario, o bien que haya mejorado casi nada (1%) cada 5 iteraciones en N/2 veces. Para instancias donde no se vean las 400 iteraciones es debido a que fueron recortadas ya que los picos se aplanan y para tener mejor visualización de los resultados.

# ![image](https://user-images.githubusercontent.com/57112653/177454008-5d23c9a2-cca1-4f2f-a8ae-d3da2ad881f9.png)
# ![image](https://user-images.githubusercontent.com/57112653/177454388-c9265b53-c75c-4227-8148-99ee3ad38b77.png)
# ![image](https://user-images.githubusercontent.com/57112653/177455919-195795b5-32ff-4bbe-a0a7-3c336a1e3ad5.png)
# ![image](https://user-images.githubusercontent.com/57112653/177456844-42a56aa5-883d-4745-a6bc-0f94cc244d19.png)
# ![image](https://user-images.githubusercontent.com/57112653/177457960-48c4df38-0e39-45bb-9004-09124cf4404a.png)
# ![image](https://user-images.githubusercontent.com/57112653/177459536-4dd4372f-667c-4281-8f5a-3b231857dbfd.png)
![image](https://user-images.githubusercontent.com/57112653/177464460-1606ab62-ee49-4efc-b1da-2cee1794fb17.png)  
Esta prueba la ejecuté varias veces y me dió siempre resultados similares. Asumo que es por algo específico de esta instancia y que, en el general de las instancias de 130 ciudades, necesitarán 130 ejecuciones de GRASP.
# ![image](https://user-images.githubusercontent.com/57112653/177462682-3d74ae9a-7c02-4cb3-81ba-96b6c8d72483.png)
# ![image](https://user-images.githubusercontent.com/57112653/177467103-bf3ca0cc-2ab7-438b-87d7-2f73c74aba35.png)
# ![image](https://user-images.githubusercontent.com/57112653/177462651-4327ae9a-3fde-45e5-bc7e-de89f013369c.png)

# Conclusión
Basándome en los resultados obtenidos, concluyo que la mejor forma de obtener resultados cercanos al óptimo sin desperdiciar tiempo de cómputo en cuanto a iteraciones de GRASP es de N veces, siendo N la cantidad de ciudades. Esta decisión la tomé basándome en que las instancias son relativamente pequeñas y a su vez son sólo un ejemplo para cada cantidad de cdades. Si quisiera ser más estricto, o bien manejara instancias más grandes seguramente este número lo limitaría a algo similar a N/2 o incluso N/4 basándome en los resultados de las instancias más grandes.

# Gráfico final de instancias
![image](https://user-images.githubusercontent.com/57112653/177476300-12d2e62b-702e-4134-9fe0-05218079e696.png)  
Este gráfico fue construido redondeando los resultados obtenidos en la fase de experimentación a criterio propio y a su vez manteniendo un equilibrio entre tiempo de ejecución y calidad de la solución. 