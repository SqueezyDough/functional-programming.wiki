## Nieuw object maken

```
dataController.fetchData = function(req, res) {
    const queryTypes = ["kleding"];

    dataController.fetchTypes(queryTypes).then( (data) => {
        let items = data.map (item => {
            const obj = {
                Name : item.countryLabel.value,
                Amount : parseInt(item.choCount.value),
            }
            return obj;
        })

        res.write(JSON.stringify(items) );
        res.end();
    })
}
```