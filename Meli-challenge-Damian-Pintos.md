# Arquitectura

Decidi implementar la solución usando MVC sumándole un Coordinator el cual se detalla a continuación

# Coordinator

Es el encargado del manejo de los flujos de navegación por toda la app, para eso se crea el protocolo Coordinator

<img width="623" alt="CoordinatorProtocolo" src="https://user-images.githubusercontent.com/11823347/94459533-dd50ab00-018d-11eb-9d30-06644c6d79e5.png">

![](/Users/damian.pintos/Downloads/teas/CoordinatorProtocolo.png)

# MainCoordinator

Esta es la clase que adopta el protocolo coordinator

<<Imagen coordinator>>

Se agrega una variable coordinator  de tipo MainCoordinator a nivel de la clase SceneDelegate, allí se inicializa y se setes el rootViewController
Todos los Viewcontroller de las app tendrán una referencia a dicho coordinador

<< Image SceneDelegate >>

Cada vez que una vista quiere instancias a otra llamar al coordinador para hacerlo.

<< Image llamada search >>

# Dependencias

El proyecto usa SDWebImage para la carga asincrónica de imágenes

# Manejador de dependencias

Elegi usar Swift Package Manager para el manejo de dependencias

# Componentes

## # Product Manager

Es el encargado de interactuar con la capa de servicios para la busqueda de productos
Se le pasa una referencia al SearchViewController al momento de crearlo en el coordinator

## # APIClient

Cumple la función de interactuar con la API de MercadoLibre

Contiene un método request el cual recibe un objeto de la enum Router que contiene toda la info de la info de la Request a construir

<< Imagen router >>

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