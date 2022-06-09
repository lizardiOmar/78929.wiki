Este método que usa el verbo web GET muestra la plantilla HTML correspondiente a la [página principal](#) una vez que se inició sesión exitosamente. Se ubica en el archivo [App.java](https://github.com/lizardiOmar/78929/blob/main/Ginelife/src/main/java/mx/ginelife/App.java#:~:text=//GET%3A%20Mostrar%20plantilla%20de%20MAIN,%7D%2C%20new%20VelocityTemplateEngine()) en las líneas 96 a 147. 
Este método carga los datos de la base de datos de la [Ginecóloga](#) que inició sesión y los datos de las [citas de este día](#) y de las [citas de esta semana](#). 
***
````java
//GET: Mostrar plantilla de MAIN
get("ginelife", (req, res) -> {//Path del metodo que cargará el panel principal despés de iniciar sesión
    Map<String, Object> model = new HashMap<>();//Modelo de datos que cargará los datos de la ginecologa y de las citas
    String vista="/Main.vm";//Vista principal
    Calendar calendar = Calendar.getInstance();//Instancia del calendario que permite obtener la fecha del servidor para las consultas de las citas
    System.out.println(calendar.get(Calendar.HOUR_OF_DAY));
    calendar.add(Calendar.HOUR, -5); //Se atrasa la hora de la fecha obtenida en 5 horas, para sincronizarla con la hora local
    System.out.println("HORA:" +calendar.get(Calendar.HOUR_OF_DAY));//
    List <Cita> citasHoy=null;//Arreglo que almacenara el resultado de la consulta de las fechas por día
    List <Cita> citasSemanaAux=null;//Arreglo que almacenara el resultado de la consulta de las fechas por semana
    Ginecologa doctora=GinecologaDAO.getDoctoraByCorreo(req.session().attribute("correo"));//Con este metodo se comprueba que exista una sesión en el sevidor y que esta sea válida
    if(doctora!=null){//si la sesión es válida se cargan en el modelo los datos de la ginecologa
        model.put("nombres", doctora.getNombres());
        model.put("apellidos", doctora.getApellidoPaterno()+" "+doctora.getApellidoMaterno());
        model.put("correo", doctora.getCorreo());
        model.put("cedulaProfesional", doctora.getCedulaProfesional());
        model.put("cedulaEspecialista", doctora.getCedulaEspecialista());
        model.put("telefono", doctora.getTelefono());
        citasHoy=CitaDAO.getItinerarioByFecha(sdf.format(calendar.getTime()), doctora.getIdGinecologa());//se realiza la consulta de las citas para este día
        if(citasHoy!=null){
            model.put("citasHoy", citasHoy);//Si no es un arreglo nulo, se agregan las citas al modelo de la vista
        }else{
            model.put("citasHoy", "NO");//Si es un arreglo nulo, se agrega con el valor "NO"
        }
        String fechaHoy=sdf.format(calendar.getTime());//Se almacena la fecha de hoy
        calendar.set(Calendar.DAY_OF_MONTH, Calendar.DAY_OF_MONTH+7);//Se añaden 7 días a esa fecha
        calendar.add(Calendar.HOUR, -5); //Se restan 5 horas para establecer la hora local
        String fechaSemana=sdf.format(calendar.getTime());//Se almacena la fecha creada
        citasSemanaAux=CitaDAO.getCitasByDateRange(fechaHoy, fechaSemana);//Se realiza la consulta con la función que mediante dos fechas obtiene los datos
        if(citasSemanaAux!=null){
            List <Cita> citasSemana=new ArrayList<>();//Si no es un arreglo nulo, se filtran las citas que corresponden solo a la ginecóloga que inició sesión
            for (Cita c : citasSemanaAux) {
                if(c.getIdGinecologa()==doctora.getIdGinecologa()){
                    citasSemana.add(c);//se almacenan en un arreglo
                }
            }
            if (!citasSemana.isEmpty()) {
                model.put("citasSemana", citasSemana);//si el arreglo no está vacío se agrega el resultado al modelo
            } else {
                model.put("citasSemana", "NO");//Si es un arreglo nulo, se agrega con el valor "NO"
            }
        }else{
            model.put("citasSemana", "NO");//Si es un arreglo nulo, se agrega con el valor "NO"
        }
   }else{
       vista="/NoSesion.vm";//Si la sesión no es valida se carga la vista que corresponde a la redirección al inicio de sesión 
   }
   return new ModelAndView(model, vista);//Se carga el modelo y la vista de la página
}, new VelocityTemplateEngine());//Método de Velocity para cargar los resultados de este método 
````
***