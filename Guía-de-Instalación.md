### REQUISITOS PREVIOS
- Eclipse IDE 2023-09 o cualquier de 2022 en adelante.
- MySQL 8.0

***

### PASOS DEL CONFIGURACIÓN
**CLONAR EL REPOSITORIO**                               
Lo primero debemos descargar el proyecto desde GitHub a nuestro ordenador, para ello usamos el comando:                                    
* [git clone https://github.com/Hooligans-DAW.git](https://github.com/enzo2212ruiz/Hooligans-DAW.git)                             

Este comando crea una copia local del proyecto en tu ordenador, descargando todo el código, carpetas y archivos necesarios para poder trabajar con él.
                        
**IMPORTACIÓN DEL SCRIPT**                                                
* [ednamoda.sql](https://github.com/user-attachments/files/27346278/ednamoda.sql)
                                               
Este es el script utilizado para crear y estructurar la base de datos, que posteriormente conectamos al proyecto en eclipse. La conexión se realiza mediante código Java implementado dentro del propio proyecto. Todas las clases encargadas de gestionar esta conexión y el acceso a los datos se encuentran en el paquete Modelo, siguiendo correctamente el patrón  MVC (Modelo–Vista–Controlador).

**INSTALACIÓN DE DEPENCIAS**          
                
El proyecto utiliza una libreria externa .jar, el cual no me deja adjuntar ya que markdown no lo permite.    
               
**Cómo añadirlo en Eclipse:**
1. Clic derecho en el proyecto
1. Build Path -> Configure Build Path
1. Libraries -> Add External JARs
1. Seleccionar el archivo .jar ya instalado
1. Apply and Close