# BusinessAssistantBCN - backend

BusinessAssistantBarcelona es un asistente de negocio para emprendedores. Pretente facilitar la toma de decisiones para pequeños y medianos emprendedores y dar soporte en la realización de un estudio de mercado personalizado por el mismo usuario dentro de la ciudad de Barcelona. Además, le conecta con fuentes públicas de datos que apoyen su idea, tales como subvenciones, requerimientos, fondos disponibles y otra información que le permita canalizar su información para dibujar una perspectiva lo más amplia posible y evaluar la viabilidad de su proyecto. El usuario puede guardar toda la información que recabe en un área personal, así como descargarla en diversos formatos para su evaluación posterior.
Finalmente, en una segunda fase se necesitará asesoramiento profesional personalizado para elaborar un plan de viabilidad como emprendedor (accesible desde la página).

* [Aspectos funcionales](#aspectosfuncionales)
	- [Mapa de navegación opción 'Mi Entorno'](#mapamientorno)
	- [Interfaz de usuario](#interfaz)
* [Aspectos técnicos](#aspectostecnicos)


## <a name="aspectosfuncionales">Aspectos funcionales</a>

El usuario puede acceder a dos opciones desde la página de inicio:
* Mi Entorno. Permite ejecutar búsquedas por gremio y zona para localizar posibles proveedores y potenciales competidores
* VirtualAssistant. Inicializa la toma de datos para proveer información relevante para el usuario. Dirige el asistente para ayudarle en la toma de decisiones previas a la elaboración de un plan de negocio

### <a name="mapamientorno">Mapa de navegación 'Mi Entorno'</a>

![MyEnvironmentDiagram](images/mapa_navegacion_miEntorno.png)

### <a name="interfaz">Interfaz de usuario</a>

1-Index-Top
![1](images/1-Index-Top.png)

2-Index-Scroll.png
3-Index-LeftMenuNotLogged.png
4-Index-LeftMenuLogged.png
5-LoginPage.png
6-MyEnvironment-Menu.png
7-LargeStablishments-Index.png
8-LargeStablishments-Detail.png
9-LargeStablishments-SaveSearchLogIn.png
9-LargeStablishments-SaveSearchRegister.png
10-SaveSearch.png
11-SavedSearches.png
12-BusinessAssistant-Paso1.png
13-BusinessAssistant-Paso1a.png
14-BusinessAssistant-Paso1b.png
15-BusinessAssistant-VerResumen.png




## <a name="aspectostecnicos">Aspectos técnicos</a>

El backend del aplicativo está construido con Spring Framework en un entorno containerizado con multitud de microservicios, cuya responsabilidad detallamos a continuación:

* BusinessAssistant-login. Contiene mecanismo de autenticación mediante JWT
* BusinessAssistant-getcat. Provee información necesaria para el emprendedor, basada en las API públicas de https://datos.gob.es/es/catalogo/
* BusinessAssistant-opendata. Suministra información para conocer datos del entorno de la ciudad basada en la API pública de https://opendata-ajuntament.barcelona.cat/data/es/dataset
* BusinessAssistant-mydata. Alberga el área privada del usuario
* BusinessAssistant-usermanagement. Maneja la gestión de perfiles para el acceso al aplicativo y áreas privadas 
