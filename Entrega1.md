## 1. Justificación del Proyecto

El proyecto surge de la necesidad de organizar eventos que requieren de muchas tareas para su realización, debido a que siempre tiende a ser complicado la división y ejecución de las mismas. Las situaciones contempladas abarcan desde realizar un TP integrador, ir de pesca, vacaciones con amigos, hasta organizar un casamiento. 
Bajo esa problemática se pensó en una app web que proporcione a un usuario (organizador) la posibilidad de crear un evento, invitar a demás usuarios y poder ir detallando las tareas que se necesitan para ese evento y que cada tarea se distribuya lo más equitativamente posible así nadie queda sin hacer nada, propiciando la colaboración entre los participantes, permitiendo a los mismos ver en que estado se encuentran las tareas en tiempo real. Además si alguna tarea implicó el uso de dinero, con solo poner cuánto gastó el usuario en esa tarea, el sistema tendrá la capacidad de dividir gastos e informar cuanto tiene que pagar cada uno.

## 2. Análisis competitivo
Se llevo adelante un analisis de las alternativas que existen o existieron en el mercado y buscan tener una experiencia similar a la propuesta de nuestro proyecto.
Entre las encontradas, decidimos separar en tres grupos

Apps o webs especificas para la organizacion de eventos : 
   * Pro Party Planner.
      * Es la app mas completa que encontramos y quiza la competencia mas directa. Permite organizar un evento, dividir tareas y asignarlas a distintos invitados, crear recordatorios, lineas de tiempo y ademas tiene integración con Facebook.
      * Puntos positivos :
         * Integración con redes sociales.
         * Gran cantidad de features utiles para organizadores de eventos.
         * No se puede asignar multiples personas a una tarea
      * Puntos negativos :
         * Solo soporte en apps. No tiene experiencia en web/web-mobile.
         * Se creo en 2012 y luego no tuvo casi soporte. En la pagina de opiniones encontramos multiples malas opiniones en cuanto a crashes y bugs
         * Tiene un precio de U$D 4.99
         * Esta mas enfocada en planeadores de eventos con experiencia que en personas con un uso ocasional de la app.

   * Eventbrite
     * Eventbrite es una solucion para la organizacion de eventos tanto gratis como de pago. Es una plataforma que ofrece todo el soporte necesario para la organización de un evento.
     * Puntos positivos:
        * Posee soporte para la venta de tickets
        * Soporte multiplataforma
        * Equipo de soporte especializado
        * Gran cantidad de features interesantes para un organizador de eventos
     * Puntos negativos: 
        * No es colaborativa. Esta enfocada a que un perfil controle por completo la organizacion de un evento en la plataforma
        * Esta orientada mas al uso corporativo o de una ONG que al uso ocasional y social.
        * Es de pago.

Apps que pueden cumplir con el proposito de organizar un evento pero que no estan pensadas para ello  : 
* Trello
   * Es una solucion muy simple y poderosa para la gestion de cualquier proyecto. Inclusive eventos.
   * Puntos positivos:
     * Facilidad de uso.
     * Soporte multiplataforma
     * Multiproposito. Se puede adaptar a muchos proyectos
   * Puntos negativos:
     * Las features mas interesantes son de pago.
     * Esta pensada para la gestión de proyectos mas productivos por lo que carece de features importantes para organización de eventos.

* Apps de mensajería instantánea o correo electrónico (Whatsapp, Facebook, Messenger, Gmail, etc):
   * Es una solución adoptada por su cotidianeidad, su alta de utilización y el amplio alcance que tienen estas herramientas.
   * Puntos positivos:
     * Conocimiento de la plataforma por parte del usuario.
     * Fácil acceso.
   * Puntos negativos:
     * Problemas de desorganización derivada de su naturaleza tipo "chat".

Apps que pueden ayudar de manera parcial en la organizacion de un evento : 
   * Attendium      
      * Es un proyecto especializado en la gestion de invitados y control de acceso. Esta pensada para eventos masivos
      * Puntos positivos :
         * Integración con redes sociales.
         * Soporte para web/web-mobile, Android y iOS.
         * Soporte para analytics.
         * Interfaz de usuario muy clara y moderna.
         * Gratis ! 
      * Puntos negativos :
         * Completamente enfocada en resolver control de acceso e invitados.
         * No contempla la division de tareas o gastos.
         * Orientada a eventos masivos.
   * Splitwise
      * Es un proyecto especializado en la division de gastos. Permite cargar un gasto y luego dividirlo entre un grupo de personas. Sirve para cualquier gasto que sea grupal
      * Puntos positivos :
         * Integración con redes sociales.
         * Gran cantidad de opiniones positivas.
         * Interfaz limpia y sencilla de utilizar.
         * Gratis
      * Puntos negativos :
         * App de un solo proposito. Solo sirve para dividir y trackear gastos.
         * No tiene soporte web

Alteranativa offline: 
   * Charla entre participantes y/o organización tipo "boca en boca".      
      * Puntos positivos :
         * Simpleza.
         * Practicidad para eventos inmediatos o que requieren poca organización.
      * Puntos negativos :
         * Comunicaciones del tipo "teléfono descompuesto".
         * Desconocimiento de la división de tareas entre participantes.
         * Imposibilidad de organización de eventos masivos.

## 3. Identificación de usuarios:

* Clases de usuario:

   * Usuario organizador/participante: este tipo de usuario podrá adoptar uno o ambos roles a la vez. Si toma el rol de organizador estará habilitado para crear, eliminar y modificar cualquier evento del cual sea organizador, agregando tareas a realizar, personas invitadas y  otros administradores. Si toma el rol de participante, podrá confirmar su asistencia al mismo, seleccionar tareas a realizar disponibles, agregarles información, marcarlas como completadas o sugerir nuevas, invitar gente, entre otras.

   * Moderador: este tipo de usuario se encarga principalmente de administrar la correcta utilización de la plataforma, teniendo como objetivo controlar la índole de los eventos organizados en el sistema. 

* Perfiles de usuario:

   * Matias, 18 años, estudiante secundario. Está interesado en organizar su viaje de egresados luego de un año de pandemia. Le interesa poder dividir tareas entre sus compañeros de curso. Necesita que las tareas puedan asignarse de forma privada en un evento cerrado y que cada uno de los responsables de las mismas puedan cargar cuanto dinero gastaron al realizar cada una de ellas, para luego poder hacer un recuento final y división de gastos. Le gustan las páginas web modernas y llamativas.

   * Marta, 65 años, presidente del centro de jubilados de la ciudad de Rafaela. Quiere organizar un evento abierto para todos los jubilados de la zona. Necesita poder explicitar que es necesario llevar, asi como tambien lugar, fecha y hora del acontecimiento. Tiene problemas de vista por lo que prefiere navegar en plataformas web simples, con funcionalidades intuitivas e interfaz con colores llamativos e indicativos que guien al usuario.

   * Jorge, 45 años, pescador aficionado. Se encuentra interesado en asistir a algún evento de pesca por la zona para estrenar la caña que se ganó en un sorteo la semana pasada. Para eso necesita poder buscar en alguna página eventos organizados por algún tercero. Dispone de vehículo por lo que está abierto a participar de la organización del mismo si existiera alguna tarea que pueda realizar. Tiene pocos conocimientos de informática por lo que quiere navegar por una página simple y que la opción de búsqueda sea fácil de utilizar.

## 4. Escenarios de uso:

* Escenario 1:

Un usuario necesita organizar un viaje de pesca. Para facilitar la división de tareas, habiendo ingresado al sistema, hace click en el botón "Crear evento" y crea un evento "Pesca", al cual le añade ciertos datos necesarios y comienza a añadir tareas al evento. Luego agrega a todos los participantes, los cuales van tomando tareas o se les asignan de manera aleatoria. Las tareas quedan en pendiente hasta que el usuario asignado las resuelve.

* Escenario 2:

Un usuario necesita crear un evento de una colecta solidaria entre amigos. Para esto se registra en el sistema, crea el evento haciendo click en "Crear evento", completa los datos del mismo y envía solicitudes para unirse a los posibles ingresantes. Estos últimos, al recibir esa solicitud, pueden rechazarla o aceptarla. Por un lado, en caso de que se rechace la invitación, el invitado no aparece en la lista de integrantes, mientras que por el otro, si el invitado acepta la solicitud, va a aparecer en la lista de integrantes del evento y, por lo tanto, va a poder participar de las tareas pendientes.

* Escenario 3:

Siendo un usuario registrado en la plataforma, éste puede ver los eventos disponibles o utilizar un link publico que vió compartido en redes u otras plataformas, para así unirse al mismo sin que el creador le envíe directamente la invitación. Esto lo hace logueandose/registrándose en el sistema y haciendo click en "Ingresar link" y luego "Ir al evento!" para unirse de tres formas posibles: directamente en caso de que sea un evento publico, unirse con una clave de un solo uso o enviar la solicitud en caso de necesitar aceptación del creador del evento.

