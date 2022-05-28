Welcome to the Hexapoduino wiki!

# Impresión de partes 
Los planos para impresión de partes se pueden encontrar en el apartado de código, todas las partes se deben imprimir en el material de impresión 3D PLA este material es de fácil acceso y bastante económico.

Aqui unas imagenes de las partes 
![WhatsApp Image 2022-05-11 at 4 33 22 PM](https://user-images.githubusercontent.com/105387721/170844595-efc9744e-2ec5-4a14-8aec-d9f39e2a75fc.jpeg)
![WhatsApp Image 2022-05-11 at 4 33 22 PM (1)](https://user-images.githubusercontent.com/105387721/170844602-1c4ef59e-c13a-4a18-9967-daa8efd0d494.jpeg)
![WhatsApp Image 2022-05-11 at 4 33 23 PM](https://user-images.githubusercontent.com/105387721/170844613-24e3fa26-68af-426d-bdcc-2ae0453acb42.jpeg)

# Armar el robot
Primero hay que fijar los motores a la placa con silicona caliente. Luego, utilizando unos tornillos m3 (6), tuercas (6) y arandelas (12), puede fijar las patas a la placa, por ultimo hay que fijar las patas a los servomotores.
![WhatsApp Image 2022-05-13 at 6 43 44 PM](https://user-images.githubusercontent.com/105387721/170844662-6c786224-e087-45a8-a175-06a81e3ae9ff.jpeg)
![WhatsApp Image 2022-05-13 at 6 43 53 PM](https://user-images.githubusercontent.com/105387721/170844674-0bb579fd-71db-4252-9344-8b19c83988ca.jpeg)

# Programacion de la targeta Arduino
Descargue el codigo para el hexapoduino, descargue el IDE arduino para poner el codigo, descargue las librerias necesarias las cuales estan en el apartado de problemas, agregue las librerias al IDE y compile el codigo, compile el codigo a la targeta Arduino UNO.

# Conexion de motores a la targeta arduino
La targeta arduino no tiene los suficientes pines para poder conectar los motores necesarios para el movimiento del robot que son 3, por lo tanto debemos hacernos con una Protoboard y usar el siguiente esquema para conectar los motores 
![image](https://user-images.githubusercontent.com/105387721/170844499-4fc08200-d212-4104-971c-9f4cce695a21.png)

Luego de conectados los motores, utilizaremos el codigo servo_prueba que esta en el apartado de codigo para probar el correcto funcionamiento de los motores con el arduino.

# Manejar el hexapodo via bluetooth
Para este paso necesita:
1 módulo bluetooth HC-05 (o compatible)
1 resistencia 2K2
1 regulador de voltaje TS2950 33 (o compatible).
Se necesita crear una aplicacion bluetooth para el manejo del hexapodo, la aplicacion se puede programar con la pagina http://appinventor.mit.edu/

 