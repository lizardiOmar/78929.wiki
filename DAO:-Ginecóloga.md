Clase de tipo DAO (Data Access Object). Sirve para acceder a la base de datos a la tabla [Ginecologa](https://github.com/lizardiOmar/78929/blob/main/script_bd.sql#:~:text=CREATE%20TABLE%20ginecologas). Se ubica en el archivo [Ginecologa.java](https://github.com/lizardiOmar/78929/blob/main/Ginelife/src/main/java/mx/ginelife/db/dao/GinecologaDAO.java). Contiene dos métodos: uno para [validar las credenciales](https://github.com/lizardiOmar/78929/blob/main/Ginelife/src/main/java/mx/ginelife/db/dao/GinecologaDAO.java#:~:text=%7D-,public%20static%20Boolean%20acceso(String%20correo%2C%20String%20clave)%7B,%7D,-%7D) y otro para [obtener una instancia de la base de datos mediante el correo](https://github.com/lizardiOmar/78929/blob/main/Ginelife/src/main/java/mx/ginelife/db/dao/GinecologaDAO.java#:~:text=%22ginecologas%22%3B-,public%20static%20Ginecologa%20getDoctoraByCorreo(String%20correo)%7B,%7D,-public%20static%20Boolean)
***
````java
    private static final String table="ginecologas";//nombre de la tabla de la base de datos
    public static Ginecologa getDoctoraByCorreo(String correo){
        Statement statement;//statement para hacer la consulta
        Ginecologa aux = null;//Instancia iniciada en null
        try{
            Connection conn= Conexion.getConexion();//Conexión a la base de datos
            statement = conn.createStatement();//crear el statement para la consulta
            ResultSet rs=statement.executeQuery("select * from "+ table + " where correo='"//Iniciar el query para la consulta
            +correo+"';");//Iniciar el query para la consulta
            if(rs.next()){//Si el resultado de la consulta no es nulo
                aux = new Ginecologa(rs.getInt("idginecologa"), rs.getString("nombres"), rs.getString("apellidoPaterno"), rs.getString("apellidoMaterno"), rs.getString("cedulaProfesional"), rs.getString("cedulaEspecialista"), rs.getString("telefono"), rs.getString("correo"), rs.getString("clave"));//Se instancia la el objeto ginecologa 
            }
            rs.close();//Cerramos el resultset
            statement.close();//Cerramos el statement
            conn.close();//Cerramos la conexión
        }catch(SQLException | URISyntaxException e){
            System.out.println(e.getMessage());//Capturamos la excepción si se diera algún error
        }

        return aux;//Regresa el objeto de la consulta
    }
    public static Boolean acceso(String correo, String clave){
        Statement statement;//Se crea el statement para la consulta
        Boolean result=false;//Se inicia el booleano que indicará si las credenciales son válidas
        try{
            Connection conn= Conexion.getConexion();//Abrimos la conexión a la base de datos
            statement = conn.createStatement();//Iniciamos el statement
            String str = clave;//Se almacena la clave en una variable local
            String b64 = Base64.getEncoder().encodeToString(str.getBytes());//Se encripta la clave
            ResultSet rs=statement.executeQuery("select * from "+table+" where correo='"+correo+"' and clave='"+b64+"';");//Se hace la consulta
            if(rs.next()){
                result=true;//Si hay resultados de la consulta, el booleano es true
            }
            rs.close();//Cerrar el resultset
            statement.close();//Cerrar el statement
            conn.close();//Cerrar la conexión
        }catch(SQLException | URISyntaxException e){
            System.out.println(e.getMessage());//En caso de haber algun error se registra en los logs del servidor
        }

        return result;//Regresamos el booleano resultado
    }
````
***
