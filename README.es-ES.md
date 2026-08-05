

# Conector NinjaTrader Bybit

[NinjaTrader](https://ninjatrader.com/trading-platform/ "NinjaTrader") es la plataforma principal de escritorio para el comercio de futuros; incluye soporte para múltiples monitores y acceso a miles de aplicaciones y complementos de trading para una experiencia totalmente personalizable. 

El conector NinjaTrader [Bybit](https://www.bybit.com) proporciona datos en tiempo real e históricos desde la plataforma de Bybit. Actualmente, este adaptador puede proporcionar datos para futuros perpetuos e instrumentos spot. 
Lamentablemente, la enrutación de órdenes no está soportada y va en contra de los términos y condiciones de NinjaTrader. Sin embargo, puede usar [Network Bridge](https://mtapi.pro/shop/nt8-to-mt-network-bridge/) o software similar para copiar operaciones desde NinjaTrader al MT5 del exchange Bybit.

# Instalación

> Se requiere NinjaTrader 8.1.3.

+ Cierre NinjaTrader si se está ejecutando.
+ Descargue NinjaTrader.Bybit.Install.1.1.0.exe desde este repositorio y ejecute el instalador. O copie los archivos necesarios del repositorio a la carpeta Documents\NinjaTrader 8\bin\Custom\.
+ Ejecute NinjaTrader.
+ Abra el menú "Tools" y haga clic en el elemento "Options".
+ Marque la casilla "Multi-provider" en la ventana de configuración.
  
![image](https://github.com/user-attachments/assets/15088b44-efec-4307-b91c-1fb6f14c848c)

+ Haga clic en el botón "OK" y reinicie NinjaTrader.
+ Abra el menú "Connection" y haga clic en el elemento "configure".
+ Seleccione la conexión "Bybit" y haga clic en el botón "add".
  
![image](https://github.com/user-attachments/assets/f29548c9-6a2e-4d69-83c3-dacf31a2e93c)

+ Haga clic en el botón "OK".
+ Ahora podrá conectarse a la plataforma de Bybit.

![image](https://github.com/user-attachments/assets/cb1572c9-0426-47d6-93f9-1ada4b0b9feb)

Después de una conexión exitosa, verá dos nuevas carpetas con instrumentos Futures y Spot en la lista de instrumentos.

![image](https://github.com/user-attachments/assets/3d484e0c-fd88-4c3c-80e6-4ff8c53c151d)

# Notas Importantes

Dado que el tipo de instrumento Cryptocurrency no está disponible para su uso por desarrolladores de terceros, y algunos instrumentos cripto tienen un volumen mínimo inferior a 1, para instrumentos como BTCUSDT o ETHUSDT, el volumen se redondea a un entero desplazando el separador hacia la derecha. Es decir, un volumen de 1,623 BTC se mostrará como 1623. Deberá tener esto en cuenta en sus indicadores y estrategias.

Por ejemplo, en la figura a continuación, el volumen real de Ask es 1,665 y el volumen real de Bid es 0,391. El volumen de la posición abierta debe recalcularse como 0,001.

![image](https://github.com/user-attachments/assets/7fbb07b4-04b4-4507-9462-8fa2f988b776)

# Soporte

[Chat de Discord](https://discord.gg/VKTtZzAatm "Chat de Discord")

# Notas de versión

**v 1.1.1**
+ Corrección en la carga de historial.

**v 1.1.2**
+ Microsoft.Extensions.Logging.dll está incluido en el archivo de instalación.
