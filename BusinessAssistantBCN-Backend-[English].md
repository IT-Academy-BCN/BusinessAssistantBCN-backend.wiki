# BusinessAssistantBCN Backend

BusinessAssistantBarcelona is a business assistant wizard to entrepreneurs. It aims to facilitate the decision-making of small and medium-sized entrepreneurs and to accompany them in carrying out a personalized market research in the city of Barcelona. The wizard also connects these users with public sources of data that support their idea, such as grants, requirements, available funds and any other information that could be useful for having a broad perspective and for assessing the viability of their business. The collected information can be stored by users in a personal area or downloaded in different formats for further evaluation. At a later stage, customized professional advice will be needed to develop a sustainability plan as an entrepreneur (this service is also available from the page).

* [Functional aspects](#functionalaspects)
	- [Navigation map option 'My Enviroment'](#myenviromentmap)
	- [User interface](#interface)
* [Technical aspects](#technicalaspects)
	- [Authentication mechanism](#authenticationmechanism)
	- [Opendata microservice operation detail](#opendata)


## <a name="functionalaspects">Functional aspects</a>

User can access two options from the home page:
* My Enviroment. Allows gremiale and zone searches to find possible suppliers and potential competitors.
* VirtualAssistant. Initiates data gathering to provide meaningful information to the user. Lead the wizard to help user make decisions before developing a business plan.

### <a name="myenviromentmap">Navigation map 'My Enviroment'</a>

![MyEnvironmentDiagram](images/mapa_navegacion_miEntorno.png)

### <a name="interface">User interface</a>

Front-end workflow is included in this article for a better understanding of the application workflow. [User interface](/IT-Academy-BCN/BusinessAssistantBCN-backend/wiki/Interfaz-De-Usuario)


## <a name="technicalaspects">Technical aspects</a>

The back-end of the application is built with the spring frame in a containerised environment with a multitude of micro-services, whose responsibility we detail below:

* **BusinessAssistant-login**. Contains JWT authentication mechanism
* **BusinessAssistant-gencat**. Provides the information needed for the entrepreneur, based on the public APIs on https://analisi.transparenciacatalunya.cat/
* **BusinessAssistant-opendata**. Provides information on the city's environmental data according to the public API on https://opendata-ajuntament.barcelona.cat/data/es/dataset
* **BusinessAssistant-mydata**. Hosts the users's private area
* **BusinessAssistant-usermanagement**. Manages profile management for accessing the application and private areas. 

The API contains the following endpoints:
[endpoints.xlsx](https://github.com/IT-Academy-BCN/BusinessAssistantBCN-backend/files/10433337/endpoints.xlsx)

### <a name="authenticationmechanism">Authentication mechanism</a>
![login_diagram](https://user-images.githubusercontent.com/1706861/167585523-477c8b56-b8fa-4b45-ac94-e07dd3c02b65.png)

### <a name="opendata">Opendata microservice operation detail</a>
![Arquitectura_Backend](https://user-images.githubusercontent.com/1706861/167586753-b466a822-f810-492a-9926-5d8d85ee11c5.png)

