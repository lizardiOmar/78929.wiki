Este script sirve para mostrar u ocultar el [panel de citas](https://github.com/lizardiOmar/78929/blob/main/Ginelife/src/main/resources/public/JS/Main.js); esta función mostrar las citas del día o las citas de la semana. El código que lleva a acabo esto se expone a continuación:

***
````JavaScript
btnCitasHoy=document.getElementById("btnCitasHoy");
btnCitasHoy.addEventListener("click", mostrarCitasHoy);
btnCitasSemana=document.getElementById("btnCitasSemana");
btnCitasSemana.addEventListener("click", mostrarCitasSemana);

containerHoy=document.getElementById("containerHoy");
containerSemana=document.getElementById("containerSemana");

function mostrarCitasHoy() {
    btnCitasHoy.style.backgroundColor="#ffcccc";
    btnCitasSemana.style.backgroundColor="#ffe6e6";
    btnCitasHoy.style.color="#262322";
    btnCitasSemana.style.color="#996600";
    containerHoy.style.display="block";
    containerSemana.style.display="none";
}
function mostrarCitasSemana() {
    btnCitasHoy.style.backgroundColor="#ffe6e6";
    btnCitasSemana.style.backgroundColor="#ffcccc";
    btnCitasHoy.style.color="#996600";
    btnCitasSemana.style.color="#262322";
    containerHoy.style.display="none";
    containerSemana.style.display="block";
}

containerHoy.style.display="block";
containerSemana.style.display="none";
btnCitasHoy.style.backgroundColor="#ffcccc";
btnCitasSemana.style.backgroundColor="#ffe6e6";
btnCitasHoy.style.color="#262322";
btnCitasSemana.style.color="#996600";

var btnAgregarPaciente=document.getElementById('agregarPaciente');
btnAgregarPaciente.addEventListener('click', agregarPaciente)
function agregarPaciente() {
    window.location.href="/nuevoPaciente"
}
````
***