# Extraer contenido de un correo a una entidad
Vamos a crear un flujo en PowerAutomate que nos permitirá agregar en el timeline los correos que estén relacionados con una entidad en particular.
Tomaré como ejemplo un flujo que hice para extraer el contenido de un correo en particular que contenga ciertas palabras clave en el asunto del correo, para este caso, aquí utilice 2 cosas, 1. una regla en outlook, que cuando identifica ese patrón en el asunto, me lo envía a una carpeta en particular, 2. Cuando cae un correo a esta carpeta, la misma sirve como **trigger** para el flujo.
Lo primero que vamos a hacer es crear una regla en outlook: 
![image](https://github.com/user-attachments/assets/af2977f2-0548-494d-8d92-1dbdcbafd674)
![image](https://github.com/user-attachments/assets/ae9ed7ee-893a-4e23-862b-f45ab8e9eeef)
Para este caso, lo que he hecho es que si recibo cualquier correo que incluya palabras específicas en el cuerpo o en el asunto del corre, 'AH-CCG', 'RDC-PCCG' etc ect Mover a la carpeta Oficios. _En la empresa donde trabajo, estas son las nomenclaturas de los escritos oficiales._
## Creando el Flujo.
Ya que hemos creado la regla, ahora debemos de elaborar el flujo, nuestro trigger, o activador será **_When a new email arrives (V3)_** en la carpeta Oficios 
![image](https://github.com/user-attachments/assets/78b3957b-d96b-42a3-b664-c87281e70047)
Después vamos a inicializar una variable a la que llamaremos cantidadEncontrada tipo entero y la asignaremos en 0.
después vamos a hacer un condicional donde agregaremos todas las palabras claves que queremos que hagan que nuestro flujo se active:
![image](https://github.com/user-attachments/assets/f655311d-d06c-45e9-a4fc-dbfbbc42093b)
Haremos un Compose con la siguiente fórmula:
`if(
    greaterOrEquals(indexOf(triggerOutputs()?['body/subject'], 'RDC-PCCG'), 0),
    substring(
        triggerOutputs()?['body/subject'],
        indexOf(triggerOutputs()?['body/subject'], 'RDC-PCCG'),
        17
    ),
    if(
        greaterOrEquals(indexOf(triggerOutputs()?['body/subject'], 'AH-CCG'), 0),
        substring(
            triggerOutputs()?['body/subject'],
            indexOf(triggerOutputs()?['body/subject'], 'AH-CCG'),
            15
        ),
        if(
            greaterOrEquals(indexOf(triggerOutputs()?['body/subject'], 'DOIH-CCG'), 0),
            substring(
                triggerOutputs()?['body/subject'],
                indexOf(triggerOutputs()?['body/subject'], 'DOIH-CCG'),
                17
            ),
            ''
        )
    )
)
`


