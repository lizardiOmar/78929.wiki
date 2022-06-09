Este método que usa el verbo web POST inicia la sesión en el servidor, si las credenciales son válidas. Se ubica en el archivo [App.java](https://github.com/lizardiOmar/78929/blob/main/Ginelife/src/main/java/mx/ginelife/App.java#:~:text=path(%22/%22,%7D)%3B) en las líneas 59 a 73. 
***
````java
    //POST: Iniciar sesión e iniciar cookie en el servidor.
    post("login", (req, res) -> {//Declaración del método.
        Gson gson=new Gson();//Crear un Gson para recibir los datos del body.
        Ginecologa aux = gson.fromJson(req.body(), Ginecologa.class);//Se instancia la clase Ginecologa para obtener las credenciales ingresadas.
        String correo=aux.getCorreo();//String que contiene el correo ingresado.
        String clave=aux.getClave();//String que contiene la clave ingresada.
        if (GinecologaDAO.acceso(correo, clave)) {//Validación de los campos obtenidos del body.
             req.session().attribute("correo", correo);//Si son correctos los datos se inicializa la cookie en el servidor.
             req.session().maxInactiveInterval(1800);//Se inicializa el tiempo de inactividad en 30 mins. 
             req.session(true);//Se inicia el atributo sesión en el servidor.
             return "SI";//Respuesta de la solicitud.
       } 
       return "NO";//En caso de ser errónea alguna credencial, esta es la respuesta que arroja el servidor.
    });
````
***
