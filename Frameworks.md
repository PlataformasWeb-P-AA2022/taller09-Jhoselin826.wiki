# Clasificación frameworks de ambiente web según los lenguajes de programación.
## ¿Qué es un frameworks?

> > > > > ![](http://www.martincordova.com/images/ws-architecture.png)

Es el esquema o estructura que se establece y que se aprovecha para desarrollar y organizar un software determinado. Esta definición, algo compleja, podría resumirse como el entorno pensado para hacer más sencilla la programación de cualquier aplicación o herramienta actual.
Este sistema plantea varias ventajas para los programadores, ya que automatiza muchos procesos y además facilita el conjunto de la programación.Plantea muchas ventajas y, además, es capaz de hacer que se realicen incluso labores mucho más complejas que, por otros medios, serían imposibles de plantear siquiera a la hora de programar algo. No obstante, su utilidad es algo que depende del tipo de programa y de contexto en el que vaya a emplearse.

# Ventajas  

* **Estructura y organización del código predeterminada:** Los frameworks proporcionan tanto un esqueleto como una forma de trabajar. Por lo tanto, evitan tener que realizar un análisis sobre dónde situar los diferentes archivos de la aplicación.

* **Reutilización del código:** Evitar duplicidad de código. En el desarrollo de una aplicación existen ciertos apartados que suelen repetirse, como la conexión con la base de datos, validación de formularios, páginas de estilos, etc. Con la utilización de un framework ahorraremos tiempo en desarrollar funcionalidades que ya están cubiertas y podremos enfocarnos en el funcionamiento de la aplicación más que en cómo llevarla a cabo.

* **Agilidad y rapidez en el desarrollo:** Precisamente gracias a la reutilización de código mencionada anteriormente, conseguimos mayor rapidez en el desarrollo, ya que no perderemos tiempo en desarrollar funcionalidades nuevas.

* **Menor coste en el desarrollo:** El coste es un parámetro que está directamente relacionado con la rapidez y agilidad. Acabar antes un proyecto implica que la dedicación es menor y por lo tanto el coste del proyecto también disminuye. Al igual que la rapidez en el desarrollo, esta ventaja beneficia tanto al cliente como al desarrollador.

* **Buenas prácticas de desarrollo con el uso de patrones:** La mayoría de frameworks están basados en patrones de diseños, que nos indican pautas sobre cómo solucionar un problema específico que ya ha ocurrido con anterioridad. El patrón de diseño más popular es MVC (Modelo-Vista-Controlador), que nos ayuda a separar la capa de datos de la lógica del negocio de la interfaz con el usuario.

* **Minimizar errores y mayor facilidad para solucionarlos:** Como el framework ya incorpora código implementado por otros programadores, los posibles errores que este pueda tener siempre serán menores que al desarrollarlo desde cero. Además, en caso de que hubiera un error, lo más probable es que ya haya sido solucionado por la comunidad.

* **Facilidad a la hora de encontrar una librería o código que ya cubra funcionalidades de tu desarrollo:** Resulta más fácil encontrar herramientas (utilidades, librerías) adaptadas al framework que para un desarrollo propio.

* **Facilita la colaboración con otros desarrolladores:** Tanto si son compañeros de tu equipo como de GitHub, leer el código desarrollado por otra persona puede resultar complejo. Sin embargo, si ya sabes qué estructura va a seguir el código y cómo se organiza, resultará más fácil comprenderlo y poder aplicarle nuevos cambios. Lo que nos lleva a la siguiente ventaja.

* **Facilita el mantenimiento:** Si todos los miembros de un equipo trabajan de la misma forma, en el momento que haya que actualizar la aplicación o realizar algún evolutivo, tardaremos menos tiempo y el coste será menor.

# Desventajas

* **Tiempo de aprendizaje:** Antes de empezar a utilizar un framework debemos familiarizarnos con él, con cómo se estructuran sus archivos, con la forma en la que se comunican los componentes, etc. Por lo tanto, tendremos que invertir tiempo en superar la curva de aprendizaje para poder comenzar un nuevo desarrollo utilizando el framework.

* **Versiones inestables:** El hecho de que los frameworks sean tan populares provoca que estén en constante actualización para cumplir con las nuevas tecnologías y las nuevas políticas de seguridad. Por ello, si en el desarrollo surgen incompatibilidades con otras librerías o se detectan errores de seguridad, la elección de una versión muy reciente del framework podría ralentizarnos.

* **Menor rendimiento:** Los frameworks consumen, en general, más recursos que una aplicación creada desde cero y orientada al rendimiento. En aplicaciones muy exigentes, un framework puede resultar poco apropiado.

* **Código sin utilizar:** Si la aplicación es pequeña o no requiere mucha funcionalidad, probablemente estaremos desaprovechando mucho código que viene implementado en el framework, por lo que la aplicación ocupará más espacio del que realmente necesitaría.

* **Elección del framework:** Puede resultar complicado elegir cuál es el framework en el que te vas a especializar, ya que existe una gran variedad, y cada uno posee sus propias características.

# ORM usado

![](https://neuralcovenant.files.wordpress.com/2020/09/django.png)

El framework Django es uno de los más populares para el desarrollo de aplicaciones web usando el lenguaje Python.

Al ser un framework, tiene ventajas como su uso de patrones de arquitectura de software, su flexibilidad, la alta calidad de su documentación y su amplia comunidad de desarrolladores.

Django además tiene características particulares que lo hacen una muy buena opción para desarrollar nuestras aplicaciones web.

# Instalación de Django

Para la instalacion de Django abrimos el terminal de nuestro PC y ejecutamos el comando `pip install django`

Para la creación de un proyecto en Django se ejecuta el siguente comando: `django-admin startproject (nombre del proyecto)`
Para crear las tablas por defecto del proyecto se usar el siguiente comando: `python manage.py migrate`

Para ver en acción el proyecto se usa el siguiente comando: `python manage.py runserver`

Finalmente para la creación de una aplicación es con el siguente comando: `python manage.py startapp (nombre de la aplicación)`

# Documentación Oficial

Toda la documentación acerca de django la podemos encontrar en el siguente enlace:

`https://docs.djangoproject.com/es/4.0/`

# Bibligrafia

* NeoAttack. (27 de Agosto de 2020). Obtenido de https://neoattack.com/neowiki/framework/
* tiThink. (29 de Agosto de 2018). Obtenido de https://www.tithink.com/es/2018/08/29/framework-o-librerias-ventajas-y-desventajas/
* Franzani, G. D. (18 de Noviembre de 2021). La clase ejecutiva. Obtenido de https://www.claseejecutiva.com.ec/blog/articulos/por-que-usar-el-framework-django/