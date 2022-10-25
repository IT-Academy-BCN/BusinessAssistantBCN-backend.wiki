# BusinessAssistantBCN Backend

BusinessAssistantBarcelona és un assistent de negoci per a emprenedors. Pretén facilitar la presa de decisions per a petits i mitjans emprenedors, i donar suport en la realització d'un estudi de mercat personalitzat pel mateix usuari dins la ciutat de Barcelona. 

A més a més el connecta amb fonts públiques de dades que donin suport a la seva idea, tals com subvencions, requeriments, fons disponibles i altra informació que li permeti canalitzar la seva informació per a dibuixar una perspectiva tan àmplia com sigui possible i avaluar la viabilitat del seu projecte. 

L'usuari pot guardar tota la informació que cerca en una àrea personal, així com descarregar-la en diversos formats per a la seva avaluació posterior. 

Finalment, en una segona fase, es necessitarà assessorament professional personalitzat per a elaborar un pla de viabilitat com a emprenedor (accessible des de la pàgina).


* [Aspectes funcionals](#aspectesfuncionals)
	- [Mapa de navegació opció 'El meu entorn'](#mapameuentorn)
	- [Interfície d'usuari](#interficie)
* [Aspectes tècnics](#aspectestecnics)
	- [Mecanisme d'autenticació](#mecanismeautenticacio)
	- [Detall de funcionament del microservei Opendata](#opendata)


## <a name="aspectesfuncionals">Aspectes funcionals</a>

L'usuari pot accedir a dues opcions des de la pàgina d'inici:

* El meu entorn. Permet executar cerques per gremi i zona per a localitzar possibles proveïdors i potencials competidors
* VirtualAssistant. Inicialitza la presa de dades per a proveir informació rellevant per a l'usuari. Dirigeix l'assistent per ajudar-lo en la presa de decisions prèvies a l'elaboració d'un pla de negoci

### <a name="mapameuentorn">Mapa de navegació 'El meu entorn'</a>

![MyEnvironmentDiagram](images/mapa_navegacion_miEntorno.png)

### <a name="interficie">Interfície d'usuari</a>

Per a una millor comprensió del flux de l'aplicatiu, incloem el flux de *FrontEnd* a l'article [Interfície d'usuari](/IT-Academy-BCN/BusinessAssistantBCN-backend/wiki/Interfaz-de-Usuario)


## <a name="aspectestecnics">Aspectes tècnics</a>

El backend de l'aplicatiu està construït amb Spring Framework en un entorn contenidoritzat amb múltiples serveis, la responsabilitat dels quals detallem a continuació:

* **BusinessAssistant-login**. Conté el mecanisme d'autenticació mitjançant JWT
* **BusinessAssistant-gencat**. Proveeix informació necessària per a l'emprenedor, basat en les API públiques de https://analisi.transparenciacatalunya.cat/
* **BusinessAssistant-opendata**. Subministra informació per a conèixer dades de l'entorn de la ciutat basat en l'API pública de https://opendata-ajuntament.barcelona.cat/data/es/dataset
* **BusinessAssistant-mydata**. Conté l'àrea privada de l'usuari
* **BusinessAssistant-usermanagement**. Manega la gestió de perfils per a l'accés a l'aplicatiu i les àrees privades

L'API conté els següents endpoints:
[endpoints.xlsx](https://github.com/IT-Academy-BCN/BusinessAssistantBCN-backend/files/9858297/endpoints.xlsx)





### <a name="mecanismeautenticacio">Mecanisme d'autenticació</a>
![login_diagram](https://user-images.githubusercontent.com/1706861/167585523-477c8b56-b8fa-4b45-ac94-e07dd3c02b65.png)

### <a name="opendata">Detall de funcionament del microservei Opendata</a>
![Arquitectura_Backend](https://user-images.githubusercontent.com/1706861/167586753-b466a822-f810-492a-9926-5d8d85ee11c5.png)

