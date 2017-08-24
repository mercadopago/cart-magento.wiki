Este proceso explicará cómo configurar el módulo para aceptar pagos con el Checkout Básico en Redirect, Iframe o Lightbox:

1. Vaya al menú **Systems > Configuration**, en la página de configuración vaya a la opción **Payment Methods**:

![Configuration](https://raw.githubusercontent.com/gmatsuoka/cart-magento/master/README.img/wiki/config-01.gif)

2. Para configurar las credenciales acceda a la opción **Mercado Pago - Classic Checkout**, haga un clic en **Configure**. Aparecerá el campo **Client id** y el campo **Client Secret**. Puede obtener las credenciales en la url:

[https://www.mercadopago.com/mla/account/credentials?type=basic](https://www.mercadopago.com/mla/account/credentials?type=basic)

![Configuration](https://raw.githubusercontent.com/gmatsuoka/cart-magento/master/README.img/wiki/config-04.gif)

3. Con las credenciales llenadas, ahora es necesario habilitar el método de pago. Vaya a la opción **Enable** y marque como **Yes**. Aproveche y configure el Tipo de Checkout (**Type Checkout**) y si el usuario debe volver automáticamente a su tienda al finalizar el pago (**Auto Redirect**).

![Configuration](https://raw.githubusercontent.com/gmatsuoka/cart-magento/master/README.img/wiki/config-05.gif)

4. ¡Listo! El Checkout Básico ha sido configurado y habilitado con éxito!

![Configuration](https://raw.githubusercontent.com/gmatsuoka/cart-magento/master/README.img/wiki/save.png)