# _DataWrapper_ struct

_DataWrapper_ est une structure servant à représenter une variable et un nom pour cette variable comme un dictionnaire ou un tableau associatif. 

## Définition

    namespace Parser;    
    public struct DataWrapper {}

## Propriétés

Cette structure comporte deux propriété:
* Name: _string_ représentant le nom de la variable
* Value: _object_ représentant la valeur de variable

## Méthodes

    // Constructeur de la structure ParsedData
    // name: représente le nom de la variable
    // value: représente la valeur de la variable
    public DataWrapper (string name, object value);
