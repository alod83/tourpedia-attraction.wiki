This project has the purpose of define an **ontology** of tourist attractions and collect the **Italian tourist attractions** using **OPEN DATA** as source.

***


#   Ontology
The file "TouristAttraction.owl" is an ontology of tourist attraction created with _Protégé_ using some existing examples like _TripAdvisor_, _Gogobot_ and _ParisInfo_.

##  Schema.org proposed extension
We are also working to a **proposed extension** for the _Schema.org_ project in order to involve the web semantic annotation of tourism.

The _schemaorg_extension_ dir contains an _owl_ version of the extension created with _Protégé_, that is "schemaorgTouristAttraction.owl".

The whole extension has been published [here](http://tourism.sdo-touristattr-extension.appspot.com/TouristAttraction).

### Artificial and natural attractions

The **image below** shows that the extension provides the addition of **a new property** and **three new Classes**:
* the **new** _freeEntrance_ **property** for the _TouristAttraction_ Class, that indicates if the entrance in a place is free or not and is described by a boolean or by the string "Yes" or "No";
* the **new** _ArtificialCulturalAttraction_ Class as a **Subclass** of _TouristAttraction_, that indicates a man-made tourist attraction;
* the **new** _NaturalAttraction_ Class as a **Subclass** of _TouristAttraction_, that indicates a natural tourist attraction such as a lake or a mountain;
* the **new** _OwnershipType_ Class as a **Subclass** of _Enumeration_, that is a legal designation for the ownership of an item and can be private or public.

[[/images/schemaorg_tourist_attraction_pt11.jpg|first scheme]]

### The artificial and cultural attractions
The **image below** explains the architecture of the new _ArtificialCulturalAttraction_ Class. The new Class has **seven Subclasses**:
* the **new** _HistoricOrPrehistoricSite_, _Monument_ and _ShoppingLocation_ Classes;
* the **existing** Schema.org Classes _EntertainmentBusiness_, _SportsActivityLocation_, _HealthAndBeautyBusiness_ and _Museum_, with their Subclasses.

The _HistoricOrPrehistoricSite_ Class has:
* **two new property** that are _artisticalMovement_ and _historicalPeriod_;
* the **two new object property** _ownership_, that has _OwnershipType_ Class as range, and _builder_ that has Schema.org Classes _Person_ or _Organization_ as range;
* **five new Subclasses** that are _ArchaeologicalSite_, _Fort_, _Castle_, _AntiqueTemple_, _AncientRuin_.

The _Monument_ Class has:
* **two new property** that are _artisticalMovement_ and _historicalPeriod_;
* **a new object property** that is _builder_ and has Schema.org Classes _Person_ or _Organization_ as range;
* **seven Subclasses** of which **five new** Classes that are _Statue_, _Tower_, _Mountain_, _MonumentalCemetery_ and _Palace_, and **two** Schema.org already **existing** Classes that are _GovernmentBuilding_ and _PlaceOfWorship_, with their Subclasses.

The _ShoppingLocation_ Class has **six Subclasses**:
* the **two new** Classes _AntiqueStore_ and _Market_;
* the **three** Schema.org already **existing** Classes that are _DepartmentStore_, _OutletStore_ and _ShoppingCenter_.

To the _AmusementPark_ Subclass of _EntertainmentBusiness_ the extension adds **three new Subclasses** that are _ThemePark_, _FunFair_ and _WaterPark_.

To _HealthAndBeautyBusiness_ Class the extension adds the **new Subclass** _ThermalBath_.

To the **Museum** Class the extension adds:
* **two new property** that are _collectionsArtisticalMovement_ and _collectionsTemporalCoverage_ and refer respectively to the artistical movement and the historical period of the collection of the museum;
* a **new object property** that is _ownership_ and has _OwnershipType_ Class as range;
* **eleven Subclasses**, of which **ten new** Classes that are _ScienceMuseum_, _SectorMuseum_, _ObservatoryOrPlanetarium_, _HistoricMuseum_, _NaturalHistoryMuseum_, _EthonographicMuseum_, _ChildrensMuseum_, _ArtMuseum_, _ArchitecturalMuseum_ and _ArchaeologicalMuseum_, and **an existing** Schema.org Classes that is _ArtGallery_.

[[/images/schemaorg_tourist_attraction_pt21.jpg|second scheme]]

### The natural attractions
The **image below** explains the architecture of the new _NaturalAttraction_ Class.
The new Class has **seven Subclasses**:
* the **new** _Garden_ Class;
* **six** already **existing** Schema.org Classes that are _Park_, _Zoo_, _Aquarium_, _Beach_, _BodyOfWater_ and _Mountain_.

The extension adds to the _Park_ Class **three new Subclasses** that are _NatureReserve_, _RegionalPark_ and _NationalPark_.

The extension provides for the _Garden_ Class **a new property** that is _historicalPeriod_, and the **two new object property** _ownership_, that has _OwnershipType_ as range, and _builder_ that has Schema.org Classes _Person_ or _Organization_ as range.

[[/images/schemaorg_tourist_attraction_pt31.jpg|third scheme]]






