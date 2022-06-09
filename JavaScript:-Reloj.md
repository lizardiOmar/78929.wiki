Este script sirve para iniciar el [reloj en tiempo real](https://github.com/lizardiOmar/78929/blob/main/Ginelife/src/main/resources/public/JS/Reloj.js); este reloj es muy útil ya que la mayoría de los documentos generados deben contener la hora en la que fueron creados. El código que lleva a acabo esta función es recursiva y se expone a continuación:

***
````JavaScript
function mueveReloj(){
    momentoActual = new Date();
    hora = momentoActual.getHours();
    minuto = momentoActual.getMinutes();
    segundo = momentoActual.getSeconds();
    if(minuto<10){
        minuto='0'+minuto;
    }
    if(segundo<10){
        segundo='0'+segundo;
    }
    if(hora<10){
        hora='0'+hora;
    }
    horaImprimible = hora + ":" + minuto + ":" + segundo;
    document.form_reloj.reloj.value = horaImprimible;
    setTimeout("mueveReloj()", 1000);
}
````
***
