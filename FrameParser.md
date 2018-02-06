# _FrameParser_ class

_FrameParser_ est la classe central de ce paquets, elle sert a transformer des valeurs en trame et inversement.

## Définition

    namespace VPackage.Parser;
    public static class FrameParser {}

## Propriété
    // Renseigne le symbole utilisé entre le nom et la valeur
    public static char NameValueSeparatore = '=';
    // Renseigne le symbole utilisé entre les trames
    public static char FrameSeparator = ';';

## Fonctionnement de la classe:

Utilisation de cette classe est très simple, pour pouvoir formater une variable, on va utiliser les méthodes _Encode()_, il existe plusieurs surcharge de cette méthode. Pour restituer les variables depuis leurs forme formaté, on utilise _Decode()_ ou _DecodeArray()_

### Encode

    // Retourne la chaîne formatée,
    // name: le nom de la variable, value: sa valeur
    public static string Encode (string name, object value);

    // Retourne la chaîne formatée,
    // data: représentela variable avec une instance de ParseData
    public static string Encode (DataWrapper data);

    // Retourne la chaîne formatée,
    // array: toutes les variables à formaté sous forme d'un tableau de ParseData
    public static string Encode (DataWrapper[] array);

    // Retourne la chaîne formatée,
    // list: toutes les variables à formaté sous forme d'une liste de ParseData
    public static string Encode (List<DataWrapper> list);

### Decode

    // Retourne une instance de la structure ParseData
    // parsedData: la chaîne de caractères formattés
    public static DataWrapperDecode (string parsedData);
    
    // Retourne une liste d'instance de la structure ParseData
    // parsedData: la chaîne de caractère formattés
    public static List<DataWrapper> DecodeArray (string parsedData);

### Merge

    // Ressemble deux chaînes de caractères déjà encodée
    // s0: la première chaîne de caractère
    // s1: la seconde chaîne de caractère
    public static string Merge (string s0, string s1);