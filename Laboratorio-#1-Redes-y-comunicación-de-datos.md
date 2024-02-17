# Wilson Santiago Bonilla, Luisa Fernanda Carpintero, Juan Pablo Vargas 

INTRODUCCIÓN

En la era digital actual, el acceso a plataformas de entretenimiento en línea han experimentado un cambio significativo, convirtiéndose en un elemento esencial en la vida diaria de las personas. La rápida evolución de la tecnología ha superado los límites, transformando la forma en que consumimos contenidos audiovisuales, esto ha llevado a plataformas como Netflix a tener un papel central en la sociedad actual, brindando acceso a un gran contenido de series y peliculas que pueden ser disfrutadas desde la comodidad de nuestros hogares. 

En este contexto, el objetivo principal es que Anita González y a sus familiares puedan explorar la página web de Netflix (netflix.com) desde la comodidad de su hogar, ya sea a través de sus computadoras personales o dispositivos móviles. Este desafío requiere implementar una red eficiente y sistemas de comunicación de datos que garanticen una experiencia fluida y sin contratiempos, permitiendo así disfrutar de la amplia gama de contenido que ofrece la plataforma. Es por esto que exploraremos las posibles soluciones para asegurar una conexión óptima y accesible para Anita y su familia. 

ELEMENTONS DE RED UTILIZADOS

-Laptop  

-Modulo WPC300N 

-PC 

-Smartphone 

-Wireless router 

-Cable modem 

-Cloud-PT 

-Server 

-Cable de cobre 

-Cable coaxial 

PROCEDIMIENTO

Empezamos colocando los dispositivos terminales, el Wireless router, el cable modem, la cloud y el servidor de Netflix.com en la simulación packet tracer. Con los nodos o dispositivos terminales realizaremos una topología de estrella, centrada en el Wireless router, la computadora de mesa es conectada al router mediante un cable de cobre directo que va desde un puerto fastEthernet de la PC a un puerto Ethernet del router, y dicho router lo conectamos con otro cable de cobre al modem, que a su vez fue conectado a la nube por cable coaxial. 

Posteriormente, en la interfaz gráfica de usuario del Wireless router configuramos la red doméstica, nos aseguramos de que el servidor DHCP este habilitado y le asignamos una DNS. Para la laptop, le colocamos el módulo WPC300N para poder conectarla de manera inalámbrica a la red doméstica. 

En la computadora de mesa, al acceder a la configuración ip de la interfaz del fastEthernet que usamos anteriormente para conectar al router, habilitamos la opción de DHCP para que se le asigne de manera automática la dirección ip, mascara de subred, Gateway y DNS (este paso es crucial para la solución del reto). En el servidor de Netflix activamos el server DHCP y lo configuramos, luego activamos el servicio DNS para terminar configurar el servidor de Netflix desde la pestaña de configuraciones donde le asignamos su DNS y Gateway, a su vez nos aseguramos de que este bien configurada la interfaz fastEthernet del servidor que permite su conectividad a la nube. 

Para terminar, verificamos la conectividad accediendo a la url de netflix.com desde la computadora de mesa y la laptop de la red doméstica, luego de tener éxito en este proceso añadimos a la red un smartphone que así como los otros nodos terminales, tambien pudo acceder al sitio web de netflix.com. 

PROTOCOLOS QUE EVIDENCIAMOS EN LA RED

IP: Esto significa "protocolo de Internet que es el conjunto de reglas que rigen el formato de los datos enviados a través de Internet o la red local."[1]. Una dirección IP es un identificador único asignado a cada dispositivo que está conectado a una red que utiliza el protocolo de Internet para la comunicación.

DNS:” El DNS (Sistema de Nombres de Dominio) es un sistema fundamental que asocia nombres de dominio a direcciones IP” [2].Esto en lugar de memorizar direcciones IP complicadas, simplemente usamos nombres de dominio más simples.

DHCP:” El Protocolo de configuración dinámica de host (DHCP) es un protocolo cliente-servidor que proporciona automáticamente un host de protocolo de Internet (IP) con su dirección IP y otra información de configuración relacionada, como la máscara de subred y la puerta de enlace de predeterminada.” [3]. En otras palabras mas sencillas es un protocolo de red que se utiliza para asignar automáticamente direcciones IP a dispositivos en una red, como computadoras, teléfonos inteligentes, impresoras, y otros dispositivos.

HTTP:” En el vasto e interconectado universo de internet, el Protocolo de Transferencia de Hipertexto, más conocido como HTTP, se erige como el lenguaje común que permite la comunicación entre navegadores web y servidores” [4]. En términos más simples, HTTP es el protocolo que permite la comunicación entre tu navegador web y los servidores que alojan los sitios web que visitas.

DISEÑO LÓGICO

![image](https://github.com/jpvj2005/ProyectoRedes/assets/140413945/b6e72738-7405-43dc-bae2-1141e94dec08)


DESAFIOS

A pesar de que nuestro equipo de trabajo ya tenía una idea clara de las conexiones y topología que usaríamos, nos topamos con muchas dificultades a lo largo del desarrollo las cuales pudimos superar probando con gran variedad de cosas. Al principio teníamos una idea errónea de que tener las conexiones echas con los cables correctos era suficiente para completar este desafío, pero nos topamos con que los dispositivos terminales no podían acceder al sitio web, entonces decidimos configurar el servidor y los nodos terminales para la conectividad, de nuevo pensamos que ya teníamos gran parte del reto completado, pero no era así, ya que aún no podiamos acceder al sitio web y no entendíamos bien el porqué. 

Realizando pruebas sin usar la nube, conectando directamente el servidor con la red domestica pudimos acceder al sitio web, pero nos enfrentábamos a otro reto a la hora de implementar la nube a la simulación, esto se debía a que ignorábamos las configuraciones que se debían hacer en el Wireless router y en la nube, este fue el mayor obstáculo al que nos enfrentamos debido a que estuvimos cierta cantidad de tiempo sin poder solucionarlo, pero apoyándonos en ejemplos y tutoriales pudimos deducir y superar dicho obstáculo y completar así el reto. 

CONCLUSIÓN

De este laboratorio podemos concluir que las redes juegan un papel fundamental en diversos ámbitos, ya sea en un ámbito profesional o cotidiano, su importancia radica en su capacidad para facilitar la comunicación, el intercambio de información y la relación entre dispositivos y usuarios. Además, este laboratorio nos permitió comprender la complejidad de las redes, desde su diseño y configuración hasta su funcionamiento en entornos reales. A través de este ejercicio pudimos profundizar en nuestros conocimientos y aclarar dudas que presentábamos acerca de este tema. 

 
REFERENCIAS

[1] Kaspersky, (s/f), “Qué es una dirección IP: definición y explicación”, Kaspersky. Disponible en: https://latam.kaspersky.com/resource-center/definitions/what-is-an-ip-address  

[2] Arsys, (2023), “Servidor DNS: ¿Qué es y para que sirve?”, Arsys. Disponible en: https://www.arsys.es/blog/dns-domain-name-system  

[3] Microsoft Learn, (2023), ”Protocolo de configuración dinámica de host (DHCP)”, Microsoft Learn. Disponible en: [https://learn.microsoft.com/eses/windowsserver/networking/technologies/dhcp/dhcp-top](https://learn.microsoft.com/es-es/windows-server/networking/technologies/dhcp/dhcp-top)  

[4] KeepCoding, (2023), “¿Qué es el protocolo HTTP?”, KeepCoding. Disponible en: https://keepcoding.io/blog/que-es-el-protocolo-http/

(Para poder solucionar el laboratorio nos apoyamos en el siguiente video )C.Flores, "CREAR UNA RED SIMPLE CON PACKET TRACER", YouTube, 2020. [En línea]. Disponible en: https://www.youtube.com/watch?v=FA0D6bQjPg4