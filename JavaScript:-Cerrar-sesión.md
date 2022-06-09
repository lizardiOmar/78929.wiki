Este script sirve para [terminar la sesión actual](https://github.com/lizardiOmar/78929/blob/main/Ginelife/src/main/resources/public/JS/CerrarSesion.js); esta función es muy necesaria, ya que es necesario que el usuario pueda terminar sus sesión en el momento que así lo necesite. Se utiliza Axios para enviar dicha (solicitud de tipo POST)[#] al servidor. El código que lleva a acabo esto se expone a continuación:

***
````JavaScript
//Cerrar sesión
document.getElementById('salir').addEventListener('click', salir);
function salir(e){
    axios.post('/logout', {
        completed: false
    })
    .then(function (response) {
        console.log(response.data);
        if(response.data=='EXIT'){
            alert('Saliendo.');
            window.location.href="/";
        }else{
            alert('Error.');
        }
    })
    .catch(function (error) {
        console.log(error);
    });
}
````
***