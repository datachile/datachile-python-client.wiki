This is a global class, and connect with DataChile website data.

### ChileCube.get_cubes()
Get list of cubes availables in DataChile

### ChileCube.get_cube(cube_id)

### ChileCube.get_drilldowns(cube_id) | _List_
Devuelve un listado de objetos de todas las combinaciones de consultas que se pueden realizar en el cubo. Además, `drilldown` property return a list with `[ dimension, hierarchy, level ]` that is used in `.get()`.

```
[
    {
	"dimension": "Date",
	"hierarchy": "Date",
	"level": "Year",
	"drilldown": ["Date", "Date", "Year"]
    },
    ...
    {
	"dimension": "Tax Geography",
	"hierarchy": "Geography",
	"level": "Region",
	"drilldown": ["Tax Geography", "Geography", "Region"]
    },
    {
	"dimension": "Tax Geography",
	"hierarchy": "Geography",
	"level": "Comuna",
	"drilldown": ["Tax Geography", "Geography", "Comuna"]
    }
]
```

### ChileCube.get_comunas() | _List_
Return list of _comunas_ availables in DataChile.
```
[
    {
        "comuna_id": 1,
        "comuna": "Concepción",
        "region_id": 1,
        "region": "Biobío"
    }
]
```

### ChileCube.get_regiones() | _List_
Return list of regions availables in DataChile.

### ChileCube.get_members(cube_id, dimension, level)

### ChileCube.get(cube_id, params={}, lang="en", sort=False, fm="json"):

### ChileCube.get_measures(cube_id) | _List_
Get list of measures availables in a certain cube
```
[
  {
    "name": "Output",
    "caption": "Output",
    "annotations": {},
    "full_name": "[Measures].[Output]",
    "aggregator": "SUM"
  },
  ...
  {
    "name": "Investment",
    "caption": "Investment",
    "annotations": {},
    "full_name": "[Measures].[Investment]",
    "aggregator": "SUM"
  }
]
```