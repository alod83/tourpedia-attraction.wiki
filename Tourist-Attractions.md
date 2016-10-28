This project has the purpose of define an **ontology** of tourist attractions and collect the **Italian tourist attractions** using **OPEN DATA** as source.

***


##  Ontology
The file "TouristAttraction.owl" is an ontology of tourist attraction created with _Protégé_ using some existing examples like _TripAdvisor_, _Gogobot_ and _ParisInfo_.

### Schema.org proposed extension
We are also working to a **proposed extension** for the _Schema.org_ project in order to involve the web semantic annotation of tourism.
The _schemaorg_extension_ dir contains an _owl_ version of the extension created with _Protégé_, that is "schemaorgTouristAttraction.org".

The whole extension has been published [here](http://tourism.sdo-touristattr-extension.appspot.com/TouristAttraction).

For better understanding it, the explanation of the extension is committed to three schemes.

The first scheme shows that the extension provides the addition of **a new property** and **three new Classes**:
* the **new** _freeEntrance_ **property** for the _TouristAttraction_ Class, that indicates if the entrance in a place is free or not and is described by a boolean or by the string "Yes" or "No";
* the **new** _ArtificialCulturalAttraction_ Class as a **Subclass** of _TouristAttraction_, that indicates a man-made tourist attraction;
* the **new** _NaturalAttraction_ Class as a **Subclass** of _TouristAttraction_, that indicates a natural tourist attraction such as a lake or a mountain;
* the **new** _OwnershipType_ Class as a **Subclass** of _Enumeration_, that is a legal designation for the ownership of an item and can be private or public.
[[/images/path/to/schemaorg_tourist_attraction_pt1.pdf|ALT TEXT]]

