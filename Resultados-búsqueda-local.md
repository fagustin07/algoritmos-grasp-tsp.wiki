# Experimentación
Para esta prueba se realizaron 100 iteraciones de GRASP para cada instancia, con la condición de corte de búsqueda local sólo al encontrar el mejor del vecindario en base al resultado obtenido de la solución greedy (heurística).

# ![image](https://user-images.githubusercontent.com/57112653/177473199-2d4c02b5-ae32-4713-8a64-d8439883ef4c.png)
# ![image](https://user-images.githubusercontent.com/57112653/177473103-557a5cf5-d6ad-457b-8ff9-8f9e1db9e427.png)
# ![image](https://user-images.githubusercontent.com/57112653/177473027-2d3b9c4b-6f8f-402c-9cae-e021510c6dd1.png)
# ![image](https://user-images.githubusercontent.com/57112653/177472847-b1bd6192-e913-4906-9032-48c01fff32a9.png)
# ![image](https://user-images.githubusercontent.com/57112653/177472734-8e520c55-7ace-4460-aec4-7742aee69436.png)
# ![image](https://user-images.githubusercontent.com/57112653/177472519-7a2a512d-ca59-462a-8406-e4fbbf9541a0.png)
# ![image](https://user-images.githubusercontent.com/57112653/177472479-df66ab34-26f5-4026-9a88-3e0e782877b0.png)
# ![image](https://user-images.githubusercontent.com/57112653/177472155-4c633799-048d-48e4-96a2-bcea5d9f543e.png)
![image](https://user-images.githubusercontent.com/57112653/177472124-6a23fa7e-286a-4fc9-ab6f-6c0fd1e15e72.png)  
Esta prueba la ejecuté varias veces y me dió siempre resultados similares. Asumo que es por algo específico de esta instancia y que, en el general de las instancias de 180 ciudades, necesitarán 130 ejecuciones de GRASP.
# ![image](https://user-images.githubusercontent.com/57112653/177471637-32bd8da1-ae45-49f1-b1f6-d7bac1d679f6.png)

# Gráfico final de instancias
![image](https://user-images.githubusercontent.com/57112653/177475675-25c35a17-4077-4726-ab2b-b17fb3de1f4f.png)  
Este gráfico fue construido redondeando los resultados obtenidos en la fase de experimentación a criterio propio y a su vez manteniendo un equilibrio entre tiempo de ejecución y calidad de la solución.

# Conclusión
Basándome en los resultados obtenidos, concluyo que la mejor forma de obtener resultados cercanos al óptimo sin desperdiciar tiempo de cómputo en cuanto a iteraciones de búsqueda local es de N/2 veces, siendo N la cantidad de ciudades, independientemente del tamaño de la entrada, en casi todos los casos alrededor del 50% de N las lineas se aplanan.
