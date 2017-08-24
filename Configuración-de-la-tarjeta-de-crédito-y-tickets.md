Este proceso explicará cómo configurar el módulo para aceptar pagos con Checkout Personalizado con tarjeta de crédito y tickets:

1. Vaya al menú **Systems > Configuration**, en la página de configuración vaya a la opción **Payment Methods**:

![Configuration](https://raw.githubusercontent.com/gmatsuoka/cart-magento/master/README.img/wiki/config-01.gif)

2. Para configurar las credenciales acceda a la opción **Mercado Pago - Custom Checkout**, aparecerá el campo **Public Key** y el campo **Access Token**. Puede obtener las credenciales en la url:

[https://www.mercadopago.com/mla/account/credentials](https://www.mercadopago.com/mla/account/credentials)

![Configuration](https://raw.githubusercontent.com/gmatsuoka/cart-magento/master/README.img/wiki/config-02.gif)

> Existen dos tipos de credenciales:
> * Modo Sandbox: Las credenciales de este modo se utilizan para realizar pruebas.
> * Modo Produção: Las credenciales de este modo se utilizan para recibir los pagos en Producción. Para utilizar las credenciales del modo de producción debe completar el formulario de "Quiero ir a producción"

3. Con las credenciales completadas, debe habilitar los métodos de pago. Haga un clic en el botón **Configure** y marque la opción **Enable** como **Yes**. Siga este proceso para **Checkout Custom - Credit Card** y para **Checkout Custom - Ticket** haga un clic en **Save Config** para guardar la configuración.

![Configuration](https://raw.githubusercontent.com/gmatsuoka/cart-magento/master/README.img/wiki/config-03.gif)

4. ¡Listo! El Checkout Custom con Tarjeta de crédito y Ticket ha sido configurado y habilitado con éxito!
 
![Configuration](https://raw.githubusercontent.com/gmatsuoka/cart-magento/master/README.img/wiki/save.png)