Este script sirve para [cancelar una cita](https://github.com/lizardiOmar/78929/blob/main/Ginelife/src/main/resources/public/JS/CancelarCita.js); esta función permite cancelar una cita especifica. Se utiliza Axios para enviar dicha (solicitud de tipo POST)[#] al servidor. El código que lleva a acabo esto se expone a continuación:

***
````JavaScript
function cancelarCita(idCita) {
    axios.get("/cancelarCitaById?idCita="+idCita,{
        completed: false  
    })
    .then(function(response){
        if(response.data.estado=="SI"){
            alert("Cita cancelada");
            window.location.href='/ginelife';
        }else{
            alert("Cita no cancelada; error desconocido.");
        }
    })
}
````
***