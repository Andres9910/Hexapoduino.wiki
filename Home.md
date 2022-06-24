Welcome to the Hexapoduino wiki!

# Impresión de partes 
Los planos para impresión de partes se pueden encontrar en el apartado de código, todas las partes se deben imprimir en el material de impresión 3D PLA este material es de fácil acceso y bastante económico.

Aquí unas imágenes de las partes 
![WhatsApp Image 2022-05-11 at 4 33 22 PM](https://user-images.githubusercontent.com/105387721/170844595-efc9744e-2ec5-4a14-8aec-d9f39e2a75fc.jpeg)
![WhatsApp Image 2022-05-11 at 4 33 22 PM (1)](https://user-images.githubusercontent.com/105387721/170844602-1c4ef59e-c13a-4a18-9967-daa8efd0d494.jpeg)
![WhatsApp Image 2022-05-11 at 4 33 23 PM](https://user-images.githubusercontent.com/105387721/170844613-24e3fa26-68af-426d-bdcc-2ae0453acb42.jpeg)

# Armar el robot
Primero hay que fijar los motores a la placa con silicona caliente. Luego, utilizando unos tornillos m3 (6), tuercas (6) y arandelas (12), puede fijar las patas a la placa, por ultimo hay que fijar las patas a los servomotores.
![WhatsApp Image 2022-05-13 at 6 43 44 PM](https://user-images.githubusercontent.com/105387721/170844662-6c786224-e087-45a8-a175-06a81e3ae9ff.jpeg)
![WhatsApp Image 2022-05-13 at 6 43 53 PM](https://user-images.githubusercontent.com/105387721/170844674-0bb579fd-71db-4252-9344-8b19c83988ca.jpeg)

# Programación de la tarjeta Arduino
Descargue el código para el hexapoduino, descargue el IDE Arduino para poner el código, descargue las librerías necesarias las cuales están en el apartado de problemas, agregue las librerías al IDE y compile el código, compile el código a la tarjeta Arduino UNO.

# Conexion de motores a la targeta arduino
La tarjeta Arduino no tiene los suficientes pines para poder conectar los motores necesarios para el movimiento del robot que son 3, por lo tanto debemos hacernos con una Protoboard y usar el siguiente esquema para conectar los motores 
![image](https://user-images.githubusercontent.com/105387721/170844499-4fc08200-d212-4104-971c-9f4cce695a21.png)

Luego de conectados los motores, utilizaremos el código servo_prueba que esta en el apartado de código para probar el correcto funcionamiento de los motores con el Arduino.

# Manejar el hexapodo via bluetooth
Para este paso necesita:
1 módulo bluetooth HC-05 (o compatible)
1 resistencia 2K2
1 regulador de voltaje TS2950 33 (o compatible).
Se necesita crear una aplicación bluetooth para el manejo del hexapodo, la aplicación se puede programar con la pagina http://appinventor.mit.edu/

Tuvimos que guiarnos con otro esquema para conectar el modulo bluetooth al Arduino

![IMG-20220624-WA0017](https://user-images.githubusercontent.com/105387721/175552216-22385ab1-b49f-4d44-bd03-6fc2ee796bee.jpg)

Aquí anexo unas fotos de como quedo conectado el modulo bluetooth y de la aplicación que hicimos.

![WhatsApp Image 2022-06-07 at 6 51 33 PM](https://user-images.githubusercontent.com/105387721/175551073-aa18dea5-661d-46f3-988d-58982d9463d9.jpeg)

![WhatsApp Image 2022-06-07 at 6 51 13 PM](https://user-images.githubusercontent.com/105387721/175551232-73b64b94-9244-41de-95df-1fc0faa1537a.jpeg)

![WhatsApp Image 2022-06-07 at 6 51 14 PM](https://user-images.githubusercontent.com/105387721/175551272-77b96098-89be-421c-9493-11b05f48ca7f.jpeg)

# Producto final
Aquí mostramos el resultado final del proyecto y hasta donde lo pudimos terminar según las limitaciones que tuvimos 

![IMG_20220624_085010](https://user-images.githubusercontent.com/105387721/175553673-e0397222-e9af-4c35-aff0-ee8caa84b323.jpg)

![IMG_20220624_084958](https://user-images.githubusercontent.com/105387721/175553722-f0a91336-3e62-4d7e-a4a2-c6801fbe23e0.jpg)

![IMG_20220624_085020](https://user-images.githubusercontent.com/105387721/175553750-7a9466f3-346f-48a7-8282-4b758596adcd.jpg)





