Este método que usa el verbo web GET muestra la plantilla HTML correspondiente al formulario de [login](#). Se ubica en el archivo [App.java](https://github.com/lizardiOmar/78929/blob/main/Ginelife/src/main/java/mx/ginelife/App.java#:~:text=//GET%3A%20Mostrar%20plantilla%20de%20LOGIN,%7D%2C%20new%20VelocityTemplateEngine()) en las líneas 84 a 95. 
***
````java
//GET: Mostrar plantilla de LOGIN
get("", (req, res) -> {
    Map<String, Object> model = new HashMap<>();//CRea el modelo para almacenar los datos necesarios
    Connection c=Conexion.getConexion();//Prueba de conexión a la BD
    String vista="/mantenimiento.vm";//Direccion de la vista en caso de que la base de datos esté en mantenimiento
    if(c!=null){//Si la conexión no es nula, entonces la base de datos no está en mantenimiento
        vista="/login.vm";//Se carga el path de la vista correspondiente al formulario de logeo
        c.close();//Se cierra la conexión a la base de datos
    }
    return new ModelAndView(model, vista);//Regresar modelo y vista de la pagina de logeo
}, new VelocityTemplateEngine()); //método para cargar la página desde velocity
````
***