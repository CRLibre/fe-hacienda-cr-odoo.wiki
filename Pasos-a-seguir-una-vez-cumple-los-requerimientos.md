Documento Original elaborado por: Jason Ulloa H jason.ulloa@techmicrocr.com


1.	Una vez dentro de Odoo nos dirigimos al menú “setting”

![](https://crlibre.org/wp-content/uploads/2018/10/1.png)

2.	El menú settings abre una ventana de configuración como se muestra a continuación

![](https://crlibre.org/wp-content/uploads/2018/10/2.png) 

3.	En la Pantalla anterior nos movemos a la izquierda y damos clic en “ACTIVATE THE DEVELOPER MODE” y esperamos a que finalice

![](https://crlibre.org/wp-content/uploads/2018/10/2.png)

4.	Cuando finaliza, veremos que nuestra URL cambia a modo debug

 
![](https://crlibre.org/wp-content/uploads/2018/10/4.png)

5.	El siguiente paso será realizar la instalación de los aplicativos base requeridos para instalar y utilizar la factura electrónica en este orden: “Invoice Managemenrt”, “Sales Management” y “Facturación Electrónica”

6.	Para instalar el módulo de Invoice Management, nos vamos a APPS y damos clic en Invoicing Management
![](https://crlibre.org/wp-content/uploads/2018/10/6.png)
 

Al dar clic se abrirá una nueva ventana con la información del módulo que podemos revisar, una vez revisada, clic en install y esperamos a que finalice

 ![](https://crlibre.org/wp-content/uploads/2018/10/6-1.png)

Durante el proceso veremos que el sistema esta realizando la instalación ya que aparece el símbolo de “Loading…”

 ![](https://crlibre.org/wp-content/uploads/2018/10/6-2.png) 

Al finalizar nos aparecerá el nuevo menú
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/6-3.png)


7.	El siguiente módulo a instalar será el de “Sales Management”, para lo cual vamos de nuevo a la opción de APPS y buscamos “Sales Management” y damos clic sobre el módulo

 ![](https://crlibre.org/wp-content/uploads/2018/10/7.png) 

Al dar clic se abrirá una nueva ventana con la información del módulo que podemos revisar, una vez revisada, clic en install y esperamos a que finalice

  ![](https://crlibre.org/wp-content/uploads/2018/10/7-1.png)

Durante el proceso veremos que el sistema esta realizando la instalación ya que aparece el símbolo de “Loading…”

  ![](https://crlibre.org/wp-content/uploads/2018/10/7-2.png)

Al finalizar nos aparecerá el nuevo menú
  ![](https://crlibre.org/wp-content/uploads/2018/10/7-3.png)

8.	Finalmente procedemos a instalar el módulo de facturación electrónica. Para lo cual nos dirigimos nuevamente a APPS y en el cuadro de búsqueda eleminamos el filtro APPS

  ![](https://crlibre.org/wp-content/uploads/2018/10/8.png)
Una vez eliminado escribimos costa rica y le damos buscar
  ![](https://crlibre.org/wp-content/uploads/2018/10/8-2.png)


Al realizar la búsqueda nos aparecen los siguientes módulos
  <a href="https://ibb.co/cNq0Jp"><img src="https://preview.ibb.co/bTpGr9/1.jpg" alt="1" border="0"></a>

Damos clic en la opción install del módulo “Facturación electrónica Costa Rica”, este modulo se encargara de instalar todos los demás
<a href="https://ibb.co/bLBPdp"><img src="https://preview.ibb.co/joiFjU/2.jpg" alt="2" border="0"></a>
 

Nuevamente nos aparece la ventana de “Loading” indicando que está ejecutando la instalación

  ![](https://crlibre.org/wp-content/uploads/2018/10/8-5.png)

NOTA: Tomar en cuenta que el módulo debe instalar una cantidad importante de información y configuraciones para cumplir con lo establecido por el Ministerio de Hacienda por lo que su instalación puede demorarse bastante, sea paciente…

Una vez finalizado, continuamos con el punto 10

9.	Posterior a la instalación procedemos a realizar la configuración del módulo, tome en cuenta que este proceso es extenso. Para iniciar, el menú superior vamos a settings
  ![](https://crlibre.org/wp-content/uploads/2018/10/9.png)

Esto nos desplegará un menú en la parte izquierda de la pantalla similar al siguiente
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/9-2.png)












10.	En el menú anterior nos desplazamos hasta la parte inferior y buscamos “GENERAL SETTINGS TECHNICAL”  “AUTOMATION”  “SCHEDULED ACTIONS” y damos clic

  ![](https://crlibre.org/wp-content/uploads/2018/10/10.png)

11.	Al dar clic en “SCHEDULED ACTIONS” nos abrirá una nueva ventana como la siguiente
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/11.png)
12.	Nuestra tarea será actualizar el tipo de cambio por lo que seleccionamos la tarea “CURRENCY CRC RATE UPDATE” y damos clic

  ![](https://crlibre.org/wp-content/uploads/2018/10/12.png)

Al hacer clic nos desplegara la ventana de configuración del ACTION
  ![](https://crlibre.org/wp-content/uploads/2018/10/12-2.png)

Hacemos clic en la parte superior en la opción “RUN MANUALLY” y esperamos a que actualice

13.	El próximo paso será realizar las configuraciones de la compañía. Damos clic en “SETTINS”  “COMPANIES”

 ![](https://crlibre.org/wp-content/uploads/2018/10/13.png) 

Esto nos abre la lista de compañías
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/13-2.png)
Damos clic sobre la compañía a editar
 

Es obligatorio completar todos los datos ya que estos serán utilizados para generar la Factura Electrónica. Una vez ingresados los datos de la empresa, damos clic en la pestaña “Facturación Electrónica” y procedemos a configurarla.
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/13-3.png)

Una vez ingresados todos los datos, le damos save

 ![](https://crlibre.org/wp-content/uploads/2018/10/13-4.png)

14.	El siguiente paso, será dar clic en la opción “Settings”  “Users”
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/14.png)

Esto nos abrirá la lista de usuarios
 ![](https://crlibre.org/wp-content/uploads/2018/10/14-2.png) 

Damos clic en el usuario que estamos utilizando para editarlo y en la ventana que se despliega damos clic en EDIT
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/14-3.png)

En esta ventana, nos desplazamos hacia abajo y marcamos la opción “SHOW FULL ACCOUNTING FEATURES”
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/14-4.png)
Y damos clic en save

15.	Ahora vamos a el menú “INVOICING”  “CONFIGURATION”  “SETTINGS”
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/15.png)
 

Esto nos abrirá una nueva ventana como la siguiente
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/15-2.png)

Seleccionamos en la ventana anterior la opción “INVOICING” y en la ventana nos desplazamos hasta “CURRENCIES” y marcamos “Multi-Currencies”

 ![](https://crlibre.org/wp-content/uploads/2018/10/15-3.png) 

Clic en SAVE
 ![](https://crlibre.org/wp-content/uploads/2018/10/15-4.png)

16.	En la misma ventana hacemos clic en el menú SALES
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/16.png)

En la ventana que se despliega buscamos la opción “UNITS OF MEASURE” y la activamos
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/16-2.png)

Clic en SAVE


17.	El siguiente paso es dar clic en el menú superior “INVOICING”
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/17.png)

En el menú derecho nos desplazamos hasta “ACCOUNTING”
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/17-2.png)

Y damos clic en “CURRENCIES” nos aparece lo siguiente
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/17-3.png)

Damos clic en CRC y nos aparece lo siguiente

  ![](https://crlibre.org/wp-content/uploads/2018/10/17-4.png)

En la ventana damos clic en la opción RATES y nos aparece lo siguiente
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/17-5.png)

En esta lista veríamos los tipos de cambio una vez que el cron lo actualice con los datos del BCCR


18.	El siguiente paso será dar clic en el menú superior “INVOICING”
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/18.png)

En el menú izquierdo buscamos la opción “DASHBOARD SALES”  “MASTER DATA”  “CUSTOMERS” y damos clic

 ![](https://crlibre.org/wp-content/uploads/2018/10/18-2.png) 

Se mostrará lo siguiente
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/18-3.png)

Procedemos a crear un cliente de prueba

 ![](https://crlibre.org/wp-content/uploads/2018/10/18-4.png) 

Una ve completados los datos básicos, nos desplazamos hacia abajo en la ventana para visualizar las opciones adicionales
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/18-5.png)

Damos clic en la pestaña “INVOICING” y colocamos el “Método de Pago”, “Términos de Pago” y nos desplazamos hasta la parte superior y damos clic en “SAVE”

  ![](https://crlibre.org/wp-content/uploads/2018/10/18-6.png)

Una vez guardado, si nos desplazamos a la lista de clientes veremos algo así
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/18-7.png)

19.	Ahora, damos clic en el menú superior “INVOICING”
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/19.png)

En el menú izquierdo buscamos la opción “DASHBOARD SALES”  “MASTER DATA”  “SELLABLE PRODUCTS” y damos clic

  ![](https://crlibre.org/wp-content/uploads/2018/10/19-2.png)

Nos desplegará algo como lo siguiente
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/19-3.png)

Clic en Create
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/19-4.png)


Una vez completados los datos, damos clic en la pestaña Invoicing y colocamos las cuentas

  ![](https://crlibre.org/wp-content/uploads/2018/10/19-5.png)

Finalmente damos clic en SAVE

Si damos clic en la lista de Productos, ahora veremos algo asi

  ![](https://crlibre.org/wp-content/uploads/2018/10/19-6.png)


20.	El próximo paso será configurar las secuencias para la factura electrónica. Para ello vamos al menú superior “INVOICING”

  ![](https://crlibre.org/wp-content/uploads/2018/10/20.png)

En el menú izquierdo, buscamos la opción “CONFIGURATION”  “ACCOUNTING”  “JOURNALS”
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/20-2.png)

Al dar clic en Journals nos desplegará lo siguiente
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/20-3.png)

En la lista anterior, seleccionamos “CUSTOMER INVOICES” 
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/20-4.png)

Y nos desplegará lo siguiente

 ![](https://crlibre.org/wp-content/uploads/2018/10/20-5.png) 

21.	Hacemos clic en “EDIT”
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/21.png)

En la pantalla de EDIT nos desplazamos hasta la pestaña “JOURNAL ENTRIES” y damos clic en “Customer Invoices”
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/21-2.png)

Al dar clic en “Customer Invoices” veremos lo siguiente
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/21-3.png)

Damos clic en “EDIT” 
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/21-4.png)

En la ventana anterior:
1.	Borramos el PREFIX
2.	FROM – TO BORRARLO
3.	Desmarcar “USE SUBSEQUENCES PER DATE_RANGE” 
4.	Sequence SIZE cambiarlo a 10

Quedaría de la siguiente forma
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/21-5.png)

Damos clic en SAVE
22.	Para crear una factura de prueba en el menú superior “INVOICING”
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/22.png)

Luego “DASHBOARD SALES”  “DOCUMENTS”  “CUSTOMER INVOICES”
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/22-2.png)

Clic en CREATE y completar los datos de la factura
 
 ![](https://crlibre.org/wp-content/uploads/2018/10/22-3.png)

Damos clic en la parte superior en SAVE
Al darle clic en SAVE aparece el botón de VALIDAR

 ![](https://crlibre.org/wp-content/uploads/2018/10/22-4.png)
 
