# Pathing

Generate optimal paths. 

`interface MapLocation2D {`
  `x: float,`
  `y: float`
`}`

`type GetPathsConfig = {`
  `source: MapLocation2D,`
  `targets: List<MapLocation2D>,`
`}`
  
`type Path = List<MapLocation2D>`

`public GetPaths(config: GetPathsConfig): List<Path>`

