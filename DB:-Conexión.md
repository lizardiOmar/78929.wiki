Este objeto hace referencia a la clase [Conexion.java](https://github.com/lizardiOmar/78929/blob/main/Ginelife/src/main/java/mx/ginelife/db/Conexion.java) que permite comunicar la aplicación con la [base de datos](#). 
***
````java
public class Conexion {
    public static Connection getConexion() throws URISyntaxException, SQLException {
        URI dbUri = new URI(System.getenv("DATABASE_URL"));//Se obtiene la url de la base de datos del servidor de HEROKU

        String username = dbUri.getUserInfo().split(":")[0];//Nombre de usuario de el servidor de base de datos de HEROKU
        String password = dbUri.getUserInfo().split(":")[1];//Contraseña de usuario de el servidor de base de datos de HEROKU
        String dbUrl = "jdbc:postgresql://" + dbUri.getHost() + ':' + dbUri.getPort() + dbUri.getPath() + "?sslmode=require";//Se crea la uri para la conexión
        Connection c=null;//Se crea la instancia para la conexión a la base de datos
        try{
            Class.forName("org.postgresql.Driver");//Se inicializa el objeto que hará la conexión a la bd
            c=DriverManager.getConnection(dbUrl, username, password);//Mediante el driver se hace la conexión 
        }catch(Exception e){
            System.out.println(e.getLocalizedMessage());//Si no se logra la conexión se muestra el error en los logs del servidor
        }
        return c;//se regresa la conexión, que puede ser nula o correcta, dependiendo del estado del servidor
    }
}
````
***
