# _DataParser_ class

_DataParser_ est la classe central de ce paquets, elle sert a transformer des valeurs en trame et inversement.

## Comportement

    Namespace Parser;
    public static class DataParser {}

## Fonctionnement de la classe:

### Parse

Utilisation de cette classe est très simple, pour pouvoir formater une variable, on va utiliser les méthodes _Parse()_, il existe plusieurs surcharge de cette méthode.


    public static string Parse (string name, string value);

### Decode