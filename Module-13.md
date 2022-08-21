# Seguridad en Power BI

![image](https://user-images.githubusercontent.com/11634026/183422420-5f3d9f5e-132f-4569-8539-4602b8a75a57.png)

# Configuración de la seguridad de nivel de fila con el método estático
El método estático de la seguridad de nivel de fila (RLS) usa un valor fijo en el filtro DAX, mientras que el método dinámico usa una función DAX.

# Creación de roles de RLS en Power BI Desktop

![image](https://user-images.githubusercontent.com/11634026/184993088-9d26ca0d-7755-4984-8cf9-aacdf0f6eb02.png)

![image](https://user-images.githubusercontent.com/11634026/184993100-682f469a-95a7-4e7b-995f-333ff302716f.png)

La seguridad de nivel de fila (RLS) de Power BI usa DAX para controlar quién puede ver qué datos.
En la página Administrar roles, cree un rol para cada departamento y, después, agréguele una expresión DAX. Por ejemplo, puede crear un rol denominado Juegos y, después, agregar la expresión DAX [department] = "Juegos". Luego, cada vez que un miembro de ese rol interactúe con el informe, Power BI agregará ese filtro a sus interacciones, con lo que se limitará lo que ve.

![image](https://user-images.githubusercontent.com/11634026/184993173-7ffc4bde-1015-4202-89aa-35d092f3c6ea.png)

Observe cómo se aplica el filtro DAX en la tabla de dimensiones. La seguridad de nivel de fila funciona mejor cuando los datos se organizan en un esquema de estrella. Aplique el filtro DAX a una tabla de dimensiones, como se ha hecho con la tabla de productos.

El filtro DAX se aplica a todas las interacciones, segmentaciones y filtros que aplique el usuario. Si tiene un filtro DAX con un rendimiento bajo, la experiencia del usuario se verá afectada de manera negativa. Por tanto, intente que el filtro DAX sea lo más sencillo posible.

# Adición de miembros al rol en el servicio Power BI
Para agregar miembros al rol en el servicio Power BI, vaya al área de trabajo en el servicio Power BI. Busque el conjunto de datos que ha creado con el mismo nombre que el informe. Seleccione el botón de puntos suspensivos (...) y, luego, Seguridad.

![image](https://user-images.githubusercontent.com/11634026/184993291-175addf5-649c-451b-9d79-7f2008f3d684.png)

En la pantalla Seguridad de nivel de fila, puede agregar usuarios y grupos de seguridad de Microsoft Azure Active Directory (Azure AD) al rol de seguridad. Cuando se agreguen miembros a este rol, se les aplicará el filtro DAX que ha definido antes. Si los miembros no se agregan al rol, pero tienen acceso al informe, no se les aplicará la seguridad de nivel de fila. Puede agregar a las tres personas del departamento de juegos al rol Juegos. Ahora, cuando esos miembros inicien sesión, solo verán el informe con los datos que les corresponden.

![image](https://user-images.githubusercontent.com/11634026/184993344-36e05491-0b91-4313-bf99-342b55d06503.png)

# Configuración de la seguridad de nivel de fila con el método dinámico
Como administrador en Tailwind Traders, quiere que la seguridad de nivel de fila de Power BI solo muestre las ventas a la persona que las haya realizado. En este ejemplo, Russel King ha realizado cuatro ventas.

![image](https://user-images.githubusercontent.com/11634026/183422494-6593c2be-0e3d-47d4-9389-5b606c4fa5bb.png)

Observe que, en lugar de la cadena fija, como Juegos o Ropa, aquí se usa una función DAX en el filtro de seguridad de nivel de fila. La función userprincipalname() comparará la dirección de correo electrónico de la tabla de empleados con el correo electrónico que el usuario ha escrito para iniciar sesión en el servicio Power BI. Si Russel King usa la dirección de correo electrónico russel@tailwindtraders.com para iniciar sesión en el servicio Power BI, el sistema comparará ese valor con la dirección de correo electrónico de la tabla de empleados. Suponiendo que se haya creado una relación entre las tablas de empleados y ventas, Russel solo verá sus cuatro ventas.

![image](https://user-images.githubusercontent.com/11634026/183422542-f25244c3-6af0-4f56-889e-cdf14e46c933.png)

# References

• DA-100 Implement row-level security

https://docs.microsoft.com/en-us/learn/modules/row-level-security-power-bi/





