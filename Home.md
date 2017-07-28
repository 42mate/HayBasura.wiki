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


##Google Analytics


```
<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','https://www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-103554872-1', 'auto');
  ga('send', 'pageview');

</script>

```