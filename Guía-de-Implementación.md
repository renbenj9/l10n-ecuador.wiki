## Introducción
GUÍA DE IMPLEMENTACIÓN - LOCALIZACIÓN ECUATORIANA ODOO 15/16<br>
La finalidad de este proyecto es crear módulos necesarios para que trabajen con la localización ecuatoriana en Odoo V15, que permita emitir documentos electrónicos para ser validados por el SRI y liberarlos en el repositorio de la OCA, estos módulos seguirán la Lógica de Odoo y los estándares de la OCA.
Esta Localización es el resultado de la iniciativa desinteresada de un grupo de personas entusiastas por el Software Libre y en especial del ERP Odoo 15 en su versión Community.<br>
Te invitamos a colaborar de las diferentes formas en que te sea posible: Desarrollador, Funcional, Test. Todos los aportes a este proyecto son bienvenidos.<br>
A continuación, te dejamos esta guía para que puedas implementar de manera exitosa esta localización en Odoo 15.
## Configuraciones previas:
Una vez que tenga levantado su instancia de Odoo en la versión 15 realice los siguientes pasos:
* Descargue los módulos respectivos desde la cuenta de GitHub de nuestra comunidad en el siguiente link: https://github.com/renbenj9/l10n-ecuador
* Instale con pip3 las dependencias externas que permitirán que los módulos se instalen correctamente en Odoo, los mismo se encuentran en la raíz del proyecto en el archivo requirements.txt<br>
`# pip3 install -r requirements.txt`<br>
_Nota: En caso tengas problemas con la librería cryptography te recomendamos reiniciar el servicio de Odoo._
* Luego de instalar las dependencias externas, procede a instalar de forma normal la Localización Ecuatoriana, las mismas aparecerán luego de actualizar la lista de aplicaciones opción que se habilita una vez actives el Modo Debug en los ajustes del sistema. No olvides quitar el filtro de Aplicaciones en el cuadro de búsqueda predeterminada del Módulo de Aplicaciones.<br>
![Imagen0](https://user-images.githubusercontent.com/120389406/207710345-868a634d-0f23-4c7e-b11f-bad8f0900fc9.png)

## Configurar Firma Electrónica:
Para que el sistema pueda firmar las los XML generados, debe contar con una firma electrónica en un archivo tipo .p12 el mismo que lo debe conseguir con las diferentes instituciones autorizadas para el efecto.<br>
No dirigimos al módulo Facturación en el menú SRI->Electronic Signature Certs.<br>
![Imagen1](https://user-images.githubusercontent.com/120389406/207710398-19d03829-e64e-4eb7-aa67-8a279dc1dd0f.png)

Damos clic en Crear, luego llenamos los campos correspondientes y subimos el archivo .p12, finalmente damos clic en Validate Cert y si todo va bien se cargará la información en la pestaña Cert Info.<br>
![Imagen2](https://user-images.githubusercontent.com/120389406/207710435-cb0b368a-6ce9-469d-b9c5-799be521451f.png)

Nota: Recuerde que, aunque tu finalidad sea para pruebas, la firma electrónica debe ser válida y no estar expirada.
## Configuraciones Contables y Tributarias
Configurar Impuestos: Nos dirigimos al menú Configuración->Impuestos(Sección Contabilidad).<br>
![Imagen4](https://user-images.githubusercontent.com/120389406/207710937-53f67013-e8a2-4a23-9988-aa8efe8fba66.png)

Seleccionamos el nombre del impuesto que deseamos configurar y escribimos el código tributario que le corresponde: p.ej. IVA 12% = 2<br>
![Imagen5](https://user-images.githubusercontent.com/120389406/207711553-4617b6e9-e268-4df4-9070-dc413ef44631.png)<br>
![Imagen6](https://user-images.githubusercontent.com/120389406/207712242-d2f63b6c-7745-45b7-86ce-31a52988c817.png)


CONTINUARÁ...