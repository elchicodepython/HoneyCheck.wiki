# Bienvenido a la Wiki de HoneyCheck!

HoneyCheck es una utilidad similar a arpwatch en el sentido de que vigila el tráfico de la red y en caso de detectar una ataque ejecuta una medida pero en lugar de sobre las tablas arp sobre DHCP.

HoneyCheck trabaja principalmente en capa 2 dada la naturaleza del protocolo DHCP por lo que requiere de una interfaz bridge sobre la que aplicar las normas en caso de que se deseen aplicar filtros.

Los requísitos para funcionar son:
1. python3
2. python3-virtualenv
3. virtualenv

Se pueden instalar en debian con la Orden

`apt-get update -y && apt-get install python3 python3-virtualenv virtualenv`

Para instalarlo simplemente debes ejecutar el script de instalación:

`chmod +x install_honeycheck`
`./install_honeycheck`
