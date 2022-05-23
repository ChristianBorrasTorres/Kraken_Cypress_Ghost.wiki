# ESTRATEGIAS UTILIZADAS
## Escenarios A-priori
**Pool de Datos para Escenarios A-Priori:** Para la generación de las pruebas y sus distintos escenarios se hizo uso de la herramienta **Cypress**, a traves de oraculos especificados, así mismo, para la generación de los datos se utilizo **Mockaroo**, el cual permitio la creación de cuatro esquemas con los que correria cada uno de los 40 escenarios positivos y negativos, a saber, estos esquemas y los datos almacenados se encuentran en formato JSON, lo que permite que cada escenario los consuma, cumpliendo claramente con la estrategia A-priori, dado que los datos existen antes de que las pruebas sean ejecutadas. Las carpetas contentivas de estas pruebas se pueden observar en la imagen a continuación:


![apriori](https://user-images.githubusercontent.com/98656753/169737882-f04c6e90-d6e1-4c0e-943c-39c389fdb3ff.png)


## Escenarios aleatorios
Para la generacion de las pruebas se utilizo la herramienta cypress, utilizando oraculos especificos; para la generación de datos aleatorios se utilizo la libreria FakerJS, donde traves de los metodos expuestos se generaron emails, nombres, titulos, textos, etc. para cada escenario positivo y negativo al momento de la ejecución de los mismos. Todos estos escenarios fueron creados utilizando los escenarios y existentes y generando los positivos y negativos a partir de estos. dichos escenarios se encuentran ubicados dentro de la carpeta "/pruebas Aleatorias" como se puede ver acontinuación:


![Screen Shot 2022-05-22 at 23 36 23](https://user-images.githubusercontent.com/98573254/169744336-156b753c-ac89-4530-82e9-a360b228becb.png)


## Escenarios pseudo-aleatorio
Para la generacion de las pruebas se utilizo la herramienta cypress; para la generación de los datos pseudo-aleatorios se utilizo la libreria FakerJS, utilizando el metodo "seed", que nos permite inyectar la semilla que utilizara el algoritmo para la generación de los datos. a traves de los metodos expuestos se generaron emails, nombres, titulos, textos, etc. que al utilizar la semilla inyectada en el faker le permitieron al set de pruebas interactuar con unos datos casi predecibles en cada una de sus ejecuciones. dichos escenarios se encuentran ubicados dentro de la carpeta "/pruebasPseudo-aleatorias" como se puede ver a continuación: 


![Screen Shot 2022-05-22 at 23 37 12](https://user-images.githubusercontent.com/98573254/169744299-b094d7ff-626a-417a-8a22-7fffb8b28cff.png)

