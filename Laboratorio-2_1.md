### **Grupo:** Triple P
### **Integrantes:**
* Bryan Pilco
* Andrés Palacios
* Paul Sanchez
### Tomando como base el tema grupal desarrollado en el primer bimestre, proponer un esquema para un sistema de base de datos distribuida. La propuesta debe incluir lo siguiente: 
## Una breve explicación de la propuesta. 
Se busca levantar un registro de todas las personas que han sido afectas durante esta crisis del COVID-19, este levantamiento busca un registro de los siguientes datos, cedula, correo, número de teléfono, empleado actualmente (profesión, habilidades), problemática (Salud, Económica, Empleado)  

El fin del registro es facilitar a las personas que quieran apoyar económicamente o con contrato de servicios a las personas afectadas, de manera que puedan encontrar fácilmente el contacto para realizar donaciones o buscar servicios que puedan contratar de las personas en la base de datos. 
## Un diagrama que complemente la propuesta. 
### Diagrama Relacional para el proyecto propuesto: 
![DiagramaRelacional](https://github.com/PalaHz/LaboratorioBD1/blob/master/Diagrama%20Relacional.JPG?raw=true)
### Diccionario de datos: 
![](https://github.com/PalaHz/LaboratorioBD1/blob/master/Diccionario%20de%20datos.JPG?raw=true)
## Esquema de base de datos distribuida:
En primer lugar es necesario establecer si es necesaria la replicación o fragmentación dependiendo de la información de las tablas o la importancia de los datos. por lo que se realizó la siguiente tabla, donde se establece la justificación:

![](https://github.com/PalaHz/LaboratorioBD1/blob/master/Tabla%20Fragmentacion%20Rep.JPG?raw=true)

Para poder idear una base de datos distribuida en base al proyecto propuesto, se consideró un modelo donde cada nodo propuesto sería una ciudad distinta, por lo cual se distribuirían los datos entre las diferentes ciudades.

![EsquemaBDD](https://github.com/PalaHz/LaboratorioBD1/blob/master/EsquemaBDD.jpg?raw=true)
