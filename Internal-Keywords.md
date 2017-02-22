Three keyword structures `from Settings.py import *` help butterfly layers share the same keywords when modifying `INPUT` requests, loading tiles at `RUNTIME` and serving text `OUTPUT`. 

### Writing Request Parsers and Queries

The `RequestParser.py` and `Query.py` subclasses have instances of these `INPUT`,`RUNTIME`, and `OUTPUT` classes. As shown below, you can read the image format from the `INPUT` attribute of any `InfoQuery` as quickly as: 
```python
fmt = InfoQuery().INPUT.IMAGE.FORMAT
print fmt.NAME , 'is', fmt.VALUE
'''
format is json
'''
```
- Here is the `VALUE` structure with all default `VALUE`:
```
INPUT:                    | RUNTIME:                  | OUTPUT:                  
  DEPTH:                  |   DEPTH:                  |   INFO:                  
    NAME: depth           |     NAME: depth           |     CHANNEL:             
  HEIGHT:                 |   HEIGHT:                 |       NAME: name         
    NAME: height          |     NAME: height          |     LIST:                
  IMAGE:                  |   IMAGE:                  |     - path               
    FORMAT:               |     BLOCK:                |     - data-type          
      LIST:               |       NAME: block-size    |     - list               
      - png               |     LIST:                 |     - name               
      - jpg               |     - source-type         |     - dimensions         
      - tif               |     - block-size          |     NAMES:               
      - bmp               |     SOURCE:               |       NAME: list         
      - zip               |       LIST:               |     PATH:                
      NAME: format        |       - hdf5              |       NAME: path         
      VALUE: png          |       - tilespecs         |     SIZE:                
    LIST:                 |       - mojo              |       LIST:              
    - view                |       - regularimagestack |       - y                
    - format              |       NAME: source-type   |       - x                
    VIEW:                 |       VALUE: hdf5         |       - z                
      LIST:               |   TILE:                   |       NAME: dimensions   
      - grayscale         |     I:                    |       X:                 
      - colormap          |       NAME: i             |         NAME: x          
      - rgb               |     J:                    |       Y:                 
      NAME: view          |       NAME: j             |         NAME: y          
      VALUE: grayscale    |     K:                    |       Z:                 
  INFO:                   |       NAME: k             |         NAME: z          
    FORMAT:               |     LIST:                 |     TYPE:                
      LIST:               |     - i                   |       NAME: data-type    
      - json              |     - k                   |                          
      - yaml              |     - j                   |                          
      NAME: format        |     - sk                  |                          
      VALUE: json         |     - sj                  |                          
    ID:                   |     - si                  |                          
      NAME: id            |     SI:                   |                          
    LIST:                 |       NAME: si            |                          
    - id                  |     SJ:                   |                          
    - format              |       NAME: sj            |                          
  RESOLUTION:             |     SK:                   |                          
    LIST:                 |       NAME: sk            |                          
    - y-res               |   WIDTH:                  |                          
    - x-res               |     NAME: width           |                          
    - z-res               |   X:                      |                          
    - resolution          |     NAME: x               |                          
    X:                    |   Y:                      |                          
      NAME: x-res         |     NAME: y               |                          
    XY:                   |   Z:                      |                          
      NAME: resolution    |     NAME: z               |                          
    Y:                    |                           |                          
      NAME: y-res         |                           |                          
    Z:                    |                           |                          
      NAME: z-res         |                           |                          
  WIDTH:                  |                           |                          
    NAME: width           |                           |                          
  X:                      |                           |                          
    NAME: x               |                           |                          
  Y:                      |                           |                          
    NAME: y               |                           |                          
  Z:                      |                           |                          
    NAME: z               |                           |                          
                          |                           |                  
```        
## NOTES
**On x, y, and z**
- The `NAMES` of `x`, `y`, and `z` are overloaded
    - In `INPUT`, they define the origin of the full request in source voxels.
    - In `RUNTIME`, they set a number of `block-size` offsets of a tile from the origin.
    - In `OUTPUT`, they give the full-size source dimensions in source voxels.

**On block-size, and resolution**
- The `block-size` defines the maximum output voxels for a given tile.
- The concept of `resolution`, scale, or zoom-level takes two forms here.
    - `INPUT.RESOLUTION.XY` should apply to x and y, but not to z
        - Other members of `INPUT.RESOLUTION` overrule `INPUT.RESOLUTION.XY`
        - These give a number of times to halve the image resolution along an axis.
    - `RUNTIME.TILE` has `SI`,`SJ`,and `SK` such that:
        - `RUNTIME.TILE.SI == 2**INPUT.RESOLUTION.X `
        - `RUNTIME.TILE.SJ == 2**INPUT.RESOLUTION.Y `
        - `RUNTIME.TILE.SK == 2**INPUT.RESOLUTION.Z `
