# Weekly reports

<details>
<summary> Weekly report 1 </summary>

## Client challenge
Create a data visualisation that covers the entire collection

## Angles of approach
- Create a map that shows type variety
- Focus on expeditions (data available?)
- Let them create their own graph

## Chosen angle: Type variety
A visualisation that shows all the different type of items. It starts as a single sphere but can be transformed to show different categorical layouts/ordering like a map, materials, size?. Clicking on a type shows all items of that type (+ chosen filter).

<details>
<summary> Data </summary>

### Required data
* Type
* Long/lat
* Image
* Description

### Optional data
* Culture
* Material
* Size

### Categories
* Clothes
* Jewellery
* Gear
* Weapons
* Photo's
* Pots
* Maskers
* Beelden

</details>

### Explorative Sparql query
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?typeLabel (COUNT(?cho) AS ?choAmount)
WHERE {
 ?cho edm:object ?type .
 ?type skos:broader/skos:broader/skos:broader ?typeBT .
 ?typeBT skos:prefLabel ?typeLabel .
}
GROUP BY ?typeLabel
ORDER BY DESC(?choAmount)
```

I've created a simple Sparql query to explore the types that are most common in the database. The query counts the objects with the same type.

#### Troubles 
I've discovered that it is very difficult to fetch all items from a specific level. Some items have more subtypes than others which makes it so that the types depth isn't the same for all fetched types.


### Refactor cleanArray
As mentioned previously the cleannArray function did 2 different things. If you ook at this more closely, it actually did the same thing, but in a slightly different way. A strict mode and a non-strict mode. I refactored the function to make it more functional.

I now call the filterString() function and pass the filters/library and a boolean.
```
function cleanArray (array, filterOptions, library) {
    return array.map (item => {
        item = item.toLowerCase();

        // check if item is in library
        if (library) {
            item = filterString(item, library, false);
        }

        // filter other crap
        item = filterString(item, filterOptions, true);

        // capatalize the first character
        item = capitaliseFirstCharacter(item)

        return item;
    })
}
```

When its strict, it will exactly replace the first item from the array with the last.
When not strict, it will look if the string contains the string and replace it with the last
```
function filterString(string, filters, strict) {
    filters.forEach ( filter => {
        let oldString, newString = "";

        if (!strict && arrayIncludes(string, filter)) {
            oldString = string;

        } else {
            oldString = filter[0];
        }

        newString = filter[filter.length - 1]

        string = string.replace(oldString, newString);
    })

    return string;
}
```

</details>

<details>
<summary> Weekly report 2 </summary>

</details>






