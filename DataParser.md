# _DataParser_ class

_DataParser_ est la classe central de ce paquets, elle sert a transformer des valeurs en trame et inversement.

## Comportement

    namespace Parser;
    public static class DataParser {}

## Fonctionnement de la classe:

Utilisation de cette classe est très simple, pour pouvoir formater une variable, on va utiliser les méthodes _Parse()_, il existe plusieurs surcharge de cette méthode. Pour restituer les variables depuis leurs forme formaté, on utilise _Decode()_ ou _DecodeArray()_

### Parse



    // Retourne la chaîne formatée,
    // name: le nom de la variable, value: sa valeur
    public static string Parse (string name, object value);

    // Retourne la chaîne formatée,
    // data: représentela variable avec une instance de ParseData
    public static string Parse (ParseData data);

    // Retourne la chaîne formatée,
    // array: toutes les variables à formaté sous forme d'un tableau de ParseData
    public static string Parse (ParseData[] array);

    // Retourne la chaîne formatée,
    // list: toutes les variables à formaté sous forme d'une liste de ParseData
    public static string Parse (List<ParseData> list);

### Decode

    // Retourne une instance de la structure ParseData
    // parsedData: la chaîne de caractères formattés
    // public static ParseData Decode (string parsedData);
    
    // Retourne une liste d'instance de la structure ParseData
    // parsedData: la chaîne de caractère formattés
    public static List<ParsedData> DecodeArray (string parsedData);