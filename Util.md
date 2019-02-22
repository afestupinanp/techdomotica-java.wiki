# Util
La clase de Util es una clase estática (no se puede instanciar), y contiene algunos métodos que permite facilitar

```java
//Ejemplo de la aplicación de los metodos de Util
String label = jLabel1.getText();
String label2 = jLabel2.getText();
if(!chequearStrings(label, label2)) {
     //Código.
}
```

## Métodos

### chequearString(String str)
Método que permite retornar un valor true/false dependiendo si el texto está vacío.

### chequearStrings(String... str)
Método que sirve para múltiples Strings. Chequea si TODOS los elementos están vacíos (devolviendo true) o no (devolviendo false). Internamente, usa el método de arriba para obtener este valor.