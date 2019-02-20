# Configuracion
La clase de configuración tiene varios métodos que permite acceder al archivo de settings.properties del proyecto.

```java
//Ejemplo de la aplicación de los metodos de configuración
private Config configuracion = new Config();//Crear un nuevo objeto para leer el archivo de configuación.
System.out.println(configuracion.getConfigKey("daemon"));//Se lee una propiedad del archivo de configuración.
configuracion.closeConfigFile();//Se cierra el archivo.
```

## Métodos

### openConfigFile()
Es un método que permite abrir el archivo de configuración. Debe de ejecutarse para poder leer propiedades de settings.properties. Este método se ejecuta por defecto en el método constructor de Config.

### getConfigKey(String key)
Obtiene una propiedad de la lista de configuración.
* key: La propiedad que se desea obtener en forma de String.
Valor de retorno: Retorna el valor de la propiedad en forma de String.

### cambiarConfigKey(String key, String value)
Cambiar un valor de propiedad y lo guarda inmediatamente.
* key: nombre de la propiedad a cambiar (String)
* param: nuevo valor a añadir (String)

### refrescarFile()
Este método permite refrescar el archivo de configuración. Es básicamente similar a openConfigFile.

### closeConfigFile()
Cierra el archivo de configuración. Usar para liberar recursos.