# JUnit
JUnit es un conjunto de clases que permite realizar la ejecución de clases Java de manera controlada, para poder evaluar si el funcionamiento de cada uno de los métodos de la clase se comporta como se espera.

Cuando probamos un programa, lo ejecutamos con unos datos de entrada para verificar que el funcionamiento cumple los requisitos esperados. Los casos de prueba son clases o módulos que disponen de métodos para probar los métodos de una clase o módulo concreto.
JUnit es un framework Java para implementar test en Java. Se basa en anotaciones:

* @Test: indica que el método que la contiene es un test: expected y timeout.
* @Before: ejecuta el método que la contiene justo antes de cada test.
* @After: ejecuta el método que la contiene justo después de cada test.
* @BeforeClass: ejecuta el método (estático) que la contiene justo antes del primer test.
* @AfterClass: ejecuta el método (estático) que la contiene justo después del último test.
* @Ignore: evita la ejecución del tests. No es muy recomendable su uso porque puede ocultar test fallidos. Si dudamos si el test debe estar o no, quizás borrarlo es la mejor de las decisiones.
Las condiciones de aceptación del test se implementa con los asserts. Los más comunes son los siguientes:

* assertTrue/assertFalse (condición a testear): Comprueba que la condición es cierta o falsa.
* assertEquals/assertNotEquals (valor esperado, valor obtenido). Es importante el orden de los valores esperado y obtenido.
* assertNull/assertNotNull (object): Comprueba que el objeto obtenido es nulo o no.
* assertSame/assertNotSame(object1, object2): Comprueba si dos objetos son iguales o no.
fail(): Fuerza que el test termine con fallo. Se puede indicar un mensaje.
Además existen otras posibilidades más avanzadas:

* Suites: es una colección de un conjunto de test que se ejecutan de forma independiente (@RunWith(Suite.class),@SuiteClasses({})
* Runners: Definen cómo ejecutar los test (@RuntWith)
* Test parametrizados: test genéricos que se ejecutan con juegos de datos distintos (@Parameters)
* Rules: Pueden ejecutar código antes, después o dentro de los métodos (@Rule)
## Ejemplo
![](http://www.jtech.ua.es/j2ee/publico/lja-2012-13/imagenes/herramientas/junit_eclipse.gif)

![](http://www.jtech.ua.es/j2ee/publico/lja-2012-13/imagenes/herramientas/junit_eclipse1.gif)

![](http://www.jtech.ua.es/j2ee/publico/lja-2012-13/imagenes/herramientas/junit_asistente.gif)

![](http://www.jtech.ua.es/j2ee/publico/lja-2012-13/imagenes/herramientas/junit_metodos.gif)

![](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-Jhoselin826/master/JUint/Junit.PNG)

![](http://www.jtech.ua.es/j2ee/publico/lja-2012-13/imagenes/herramientas/junit_resultados.gif)

Bibliografia:
Recuperado de : https://blog.softtek.com/es/testing-unitario