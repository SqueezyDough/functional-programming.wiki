## Reusable query
I wanted to execute the same query for every new value in the array. For example I can add "Kleding" and "Wapen" to the array. The function will transform it to an acceptable query output. 

```
'Kleding' 'kleding' 'Wapen' 'wapen'
```

I always add a first char uppercase value to the array because the Thesaurus is case-sensitive. 

#### Query
```
VALUES ?type `${types}`
```

#### Function
```
function createTypeString(types) {
    let string = "";

    types.forEach( type => {
        type = type.toLowerCase();

        string = string
               + `'${type}'`
               + `'${utils.capitaliseFirstCharacter(type)}'`
    });

    return string;
}
```

After experimenting with the query further Ivo and I decided to use uri's instead because they are more accurate. This means I had no use for this function anymore.