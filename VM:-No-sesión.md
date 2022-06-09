Esta plantilla sirve para redireccionar a los usuarios hacia el [formulario de login](https://github.com/lizardiOmar/78929/wiki#01-iniciar-sesi%C3%B3n) cuando no hay una sesión activa en el servidor. El aspecto estético que tiene es el siguiente:
![image](https://user-images.githubusercontent.com/71732399/172785644-cd11f5ef-f1fa-4c10-ab7a-30384c52420a.png)
Y la estructura html que lo compone es:

***
````html
<!DOCTYPE html>
<html>
    <head>
        <meta charset='utf-8'>
        <title>No hay sesión iniciada</title>
        <meta name='Inicia sesión' content='width=device-width, initial-scale=1'>
        <link rel="icon" type="image/png" href="public/IMG/favicon-256x256.png">
        <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-1BmE4kWBq78iYhFldvKuhfTAU6auU8tT94WrHftjDbrCEXSU1oBoqyl2QvZ6jIW3" crossorigin="anonymous">
        <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/js/bootstrap.bundle.min.js" integrity="sha384-ka7Sk0Gln4gmtz2MlQnikT1wXgYsOg+OMhuP+IlRH9sENBO0LRn5q+8nbTov4+1p" crossorigin="anonymous"></script>
    </head>
    <body style="background-color: #ffcccc;" class="container-fluid text-center">
        <div class="card rounded-3 border-4 d-block mx-auto"  style="background-color: #ffcccc;">
            <img src="https://ginelife-mx.herokuapp.com/public/IMG/Logo.png" alt="logo" class="img-fluid w-25 p-3">
            <div class="card-body">
                <h5 class="card-title">Ginelife</h5>
                <p class="card-text">Haga click en el botón para iniciar sesión</p>
                <a href="/" class="btn btn-primary">Acceder</a>
            </div>
        </div>
    </body>
</html>
````
***
