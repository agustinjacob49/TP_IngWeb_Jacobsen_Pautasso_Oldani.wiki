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

* Perfiles de usuario: (situación ejemplo: organización de una previa)

   * Organizador/es de la previa: la persona encargada de la organización podrá acceder al sistema y realizar el alta de su evento. Para la misma agregar una fecha, una ubicación, tareas a realizar, personas a quienes se las asigna, personas invitadas y demás datos que sean necesarios para el correcto desenvolvimiento del evento. 
Se encuentra motivado por la facilidad que este desarrollo web plantea, ya que ahorra tiempo y agrega transparencia y facilidad de acceso a la información del evento a todos los involucrados en el mismo.

   * Asistente a la previa (invitado con tareas a cargo): la persona la cual haya sido invitada por un administrador obtendrá la información completa del evento y podrá tomar o rechazar tareas que resten realizar, las cuales pueden haber sido asignadas o estar disponibles para su realización. Estas tareas incluyen desde comprar hielo hasta disponer de lugar para realizar el evento. Podrá marcar cuales realizará, cuales ya realizó y agregarles información adicional a las mismas en caso de ser necesario (gastos incurridos, modificaciones a la tarea original, etc). 
Su motivación consiste en la practicidad que esto sugiere, pudiendo estar al tanto de que tareas debe realizar y en que estado se encuentra o que modificaciones sufrió el evento al cual fue invitado.

   * Asistente a la previa (invitado sin tareas a cargo): este usuario representa aquel que ha sido invitado al evento pero no forma parte de la organización del mismo. Obtendrá por medio de un link de invitación la información necesaria del evento, como lugar, fecha y hora, descripción de la actividad, quienes estarán allí, quienes son sus organizadores, entre otros datos.
La motivación de este usuario para utilizar el sistema se basa en que encuentra en un mismo lugar toda la información necesaria del evento al que fue invitado a asistir.


## 4. Escenarios de uso:

* Escenario 1:

Un usuario necesita organizar un viaje de pesca. Para facilitar la división de tareas, habiendo ingresado al sistema, hace click en el botón "Crear evento" y crea un evento "Pesca", al cual le añade ciertos datos necesarios y comienza a añadir tareas al evento. Luego agrega a todos los participantes, los cuales van tomando tareas o se les asignan de manera aleatoria. Las tareas quedan en pendiente hasta que el usuario asignado las resuelve.

* Escenario 2:

Un usuario necesita crear un evento de una colecta solidaria entre amigos. Para esto se registra en el sistema, crea el evento haciendo click en "Crear evento", completa los datos del mismo y envía solicitudes para unirse a los posibles ingresantes. Estos últimos, al recibir esa solicitud, pueden rechazarla o aceptarla. Por un lado, en caso de que se rechace la invitación, el invitado no aparece en la lista de integrantes, mientras que por el otro, si el invitado acepta la solicitud, va a aparecer en la lista de integrantes del evento y, por lo tanto, va a poder participar de las tareas pendientes.

* Escenario 3:

Siendo un usuario registrado en la plataforma, éste puede ver los eventos disponibles o utilizar un link publico que vió compartido en redes u otras plataformas, para así unirse al mismo sin que el creador le envíe directamente la invitación. Esto lo hace logueandose/registrándose en el sistema y haciendo click en "Ingresar link" y luego "Ir al evento!" para unirse de tres formas posibles: directamente en caso de que sea un evento publico, unirse con una clave de un solo uso o enviar la solicitud en caso de necesitar aceptación del creador del evento.

