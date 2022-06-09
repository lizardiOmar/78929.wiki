Este script sirve para mostrar la [fecha actual](https://github.com/lizardiOmar/78929/blob/main/Ginelife/src/main/resources/public/JS/Fecha.js); esta fecha es muy útil ya que los documentos generados deben contener la fecha en la que fueron creados. El código que lleva a acabo esta función  se expone a continuación:

***
````JavaScript
const fechaHoy=document.getElementById("fechaHoy");
const hoy = new Date();
const MM=hoy.getMonth();
const DD=hoy.getDate();
const YYYY=hoy.getFullYear();
const locale = 'es';
const intlForMonths = new Intl.DateTimeFormat(locale, { month: 'long' });
const months = [...Array(12).keys()];
const monthName = intlForMonths.format(new Date(YYYY, MM));
var ddAux=DD;
if(ddAux<10){
    ddAux='0'+DD;
}
var mmAux=MM+1;
if(mmAux<10){
    mmAux='0'+mmAux;
}
fechaHoy.value=DD+' de '+monthName+' del '+YYYY;
const dateHoy=YYYY+'-'+mmAux+'-'+ddAux;
````
***