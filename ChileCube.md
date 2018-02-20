This is a global class, and connect with DataChile website data.

### ChileCube.get_cubes()
Get list of cubes availables in DataChile

### ChileCube.get_cube(cube_id)

### ChileCube.get_drilldowns(cube_id) | _List_

### ChileCube.get_comunas() | _List_

### ChileCube.get_regiones() | _List_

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