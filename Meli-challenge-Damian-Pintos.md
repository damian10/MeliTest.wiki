# Arquitectura

Decidi implementar la solución usando MVC sumándole un Coordinator para aprovechar las ventajas del mismo, quitando de los viewControllers la creacion, seteo y presentacion de otros viewControllers, dejando esa responsabilidad al Coordinator.

# Coordinator

Es el encargado del manejo de los flujos de navegación por toda la app, para eso se crea el protocolo Coordinator

<img width="623" alt="CoordinatorProtocolo" src="https://user-images.githubusercontent.com/11823347/94459533-dd50ab00-018d-11eb-9d30-06644c6d79e5.png">

# MainCoordinator

Esta es la clase que adopta el protocolo coordinator

<img width="617" alt="MainCoordnator" src="https://user-images.githubusercontent.com/11823347/94459670-112bd080-018e-11eb-90b6-6fa3852fbede.png">


Se agrega una variable coordinator  de tipo MainCoordinator a nivel de la clase SceneDelegate, allí se inicializa y se setea el rootViewController, todos los Viewcontroller de las app tendrán una referencia a dicho coordinador

<img width="634" alt="Scene delegate cooridnator start" src="https://user-images.githubusercontent.com/11823347/94459872-50f2b800-018e-11eb-8499-bbc39eaaabd3.png">


Cada vez que una vista quiere instanciar a otra llamar al coordinador para hacerlo.


<img width="600" alt="Coordinator ShowProduct" src="https://user-images.githubusercontent.com/11823347/94459927-649e1e80-018e-11eb-94af-db0fcdb9be91.png">

# Dependencias

El proyecto usa SDWebImage para la carga asincrónica de imágenes
https://github.com/SDWebImage/SDWebImage

# Manejador de dependencias

Elegi usar Swift Package Manager para el manejo de dependencias

# Componentes

## # Product Manager

Es el encargado de interactuar con la capa de servicios para la busqueda de productos
Se le pasa una referencia al SearchViewController al momento de crearlo en el coordinator

## # APIClient

Cumple la función de interactuar con la API de MercadoLibre

Contiene un método request el cual recibe un objeto del enum Router que contiene toda la info de la info de la Request a construir

<img width="627" alt="Router" src="https://user-images.githubusercontent.com/11823347/94459936-67007880-018e-11eb-9aa3-75e87c5eb405.png">

## # SearchViewController

Viewcontroller donde se hace la busqueda de productos como se menciono antes tiene un referencia al manager de productos.

## # DetailViewController

Aqui se muestra el detalla de producto

## # Testing

Se creo un pequeño set de test el cual incluye 

testProductJson()
testShipping()
testProductInfo()

Dentro del Target de test se encuentra un archivo JSON llamado MockedProducts.json