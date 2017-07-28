# Componentes

## App
Se encarga de la conexion con Firebase: Obtener los puntos guardados y guardar nuevos puntos.

## Map
Se encarga de dibujar el mapa y sus puntos.
Recibe dos propiedades, `points` que es un array de puntos, y `onNewPoint` que es una funcion que recibe un nuevo punto como parametro.

Un punto tiene la siguiente forma:

```
{
  lat: number,
  long: number,
  photoUrl: string
}
```

## NewPoint

Recibe una propiedad que es una funcion que recibe un nuevo punto como parametro.


```
  // Initialize Firebase
  var config = {
    apiKey: "AIzaSyBqTlsuEbZjVFZHqj210WNaekKffMiF-5Q",
    authDomain: "haybasura-1501268339245.firebaseapp.com",
    databaseURL: "https://haybasura-1501268339245.firebaseio.com",
    projectId: "haybasura-1501268339245",
    storageBucket: "",
    messagingSenderId: "599927924989"
  };
  firebase.initializeApp(config);
```