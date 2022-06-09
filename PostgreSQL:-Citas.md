Esta es la tabla correspondiente a la entidad cita:

***
````sql
CREATE TABLE citas (
  idcitas SERIAL NOT NULL,
  nombre text NOT NULL,
  hora text NOT NULL,
  dia text NOT NULL,
  mes text NOT NULL,
  descripcion text NOT NULL,
  idginecologa int NOT NULL,
  estado integer NOT NULL,
  PRIMARY KEY (idcitas)
);
````
***
Esta es la relación que existe entre la tabla citas y la tabla [ginecólogas](https://github.com/lizardiOmar/78929/wiki/PostgreSQL:-Ginecologas):

***
````sql
//FK de "GINECOLOGAS" a "CITAS"
ALTER TABLE citas
ADD FOREIGN KEY (idginecologa) REFERENCES ginecologas(idginecologa);
````
***
