Este método que usa el verbo web POST termina la sesión en el servidor. Se ubica en el archivo [App.java](https://github.com/lizardiOmar/78929/blob/main/Ginelife/src/main/java/mx/ginelife/App.java#:~:text=path(%22/%22,%7D)%3B) en las líneas 74 a 83. Es utilizado mediante el JavaScript [Cerrar sesión](https://github.com/lizardiOmar/78929/wiki/JavaScript:-Cerrar-sesi%C3%B3n). El código que realiza esta tarea es: 
***
````java
//POST: Cerrar sesión y  borrar cookie en el servidor
post("logout", (req, res)->{//VERBO POST y endpoint para la solicitud
    req.session().removeAttribute("correo");//Quita el correo de la sesión iniciada
    if(req.session().attribute("correo")==null){//Si el proceso es correcto
        req.session(false);//Se anula la sesión en el servidor
        return "EXIT";//Se regresa la palabra "EXIIT"
    }else{
        return "ERROR";//Se regresa la palabra "ERROR"
    }
});
````
***