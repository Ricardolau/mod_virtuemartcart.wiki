El objetivo es hacer una copia del mod_virtuemart_cart que trae virtuemart, porque me genera un error al navegar  en la web, es decir muestra bien el total compra , mientras estas utilizando navegando por la tienda virtuemart, pero por fuera de ella no.
Si estamos en una pagina de la web fuera de virtuemart, no muestra el modulo la constante:
COM_VIRTUEMART_CART_TOTALP
Este es el motivo de la creacion de una copia del modulo.

Aunque buscando información creo que estaría resuelto si creo la contanste en el fichero language.
COM_VIRTUEMART_CART_TOTALP="Total <strong>%s</strong>" …
