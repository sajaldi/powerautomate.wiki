# Extraer contenido de un correo a una entidad
Vamos a crear un flujo en PowerAutomate que nos permitirá agregar en el timeline los correos que estén relacionados con una entidad en particular.
Tomaré como ejemplo un flujo que hice para extraer el contenido de un correo en particular que contenga ciertas palabras clave en el asunto del correo, para este caso, aquí utilice 2 cosas, 1. una regla en outlook, que cuando identifica ese patrón en el asunto, me lo envía a una carpeta en particular, 2. Cuando cae un correo a esta carpeta, la misma sirve como **trigger** para el flujo.
Lo primero que vamos a hacer es crear una regla en outlook: 
![image](https://github.com/user-attachments/assets/af2977f2-0548-494d-8d92-1dbdcbafd674)


