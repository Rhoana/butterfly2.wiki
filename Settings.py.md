Three keyword structures `from Settings.py import *` help butterfly layers share the same keywords when modifying `INPUT` requests, loading tiles at `RUNTIME` and serving text `OUTPUT`. 

** Writing Request Parsers and Queries **
The `RequestParser.py` and `Query.py` subclasses have instances of these `INPUT`,`RUNTIME`, and `OUTPUT` classes. As shown below, you can read the image format from the `INPUT` attribute of any `InfoQuery` as quickly as: 
```python
fmt = InfoQuery().INPUT.IMAGE.FORMAT
print fmt.NAME , ' is ', fmt.VALUE
'''
format is json
'''
```
- Keep in mind all `VALUE` initialize to 0 from `Settings.py`. 
- Each structure also has several useful `NAME` lists.
    - Examples:
        - `INPUT.METHODS.IMAGE_LIST == ['data','mask']`
        - `RUNTIME.SCALE_LIST == ['x','y','z']`
        - `OUTPUT.INFO_LIST == ['name','list','path']`
- Here is the `VALUE` structure with examples for each `VALUE` in the keywords:
```
INPUT:                   | RUNTIME:                  | OUTPUT:               
  DEPTH:                 |   DEPTH:                  |   INFO:               
    NAME: depth          |     NAME: depth           |     LIST:             
    VALUE: 1             |     VALUE: 1              |       NAME: list      
  HEIGHT:                |   HEIGHT:                 |       VALUE: [raw, synapse]
    NAME: height         |     NAME: height          |     NAME: 
    VALUE: 100           |     VALUE: 100            |       NAME: name
  IMAGE:                 |   IMAGE:                  |       VALUE: synapse     
    FORMAT:              |     BLOCK:                |     PATH: 
      DEFAULT: png       |       NAME: block-size    |       NAME: path
      LIST:              |       VALUE: [512,512,1]  |       VALUE: /home/data
      - png              |     PATH:                 |     SIZE: 
      - jpg              |       NAME: path          |       NAME: dimensions
      - tif              |       VALUE: /home/data   |       VALUE: [1024,1024,1024]
      - bmp              |     SOURCE:               |       X: 
      - zip              |       DEFAULT: hdf5       |         NAME: x
      NAME: format       |       LIST:               |         VALUE: 1024
      VALUE: zip         |       - hdf5              |       Y: 
    VIEW:                |       - tilespecs         |         NAME: y
      DEFAULT: grayscale |       - mojo              |         VALUE: 1024
      LIST:              |       - regularimagestack |       Z: 
      - grayscale        |       NAME: source-type   |         NAME: z
      - colormap         |       VALUE: mojo         |         VALUE: 1024
      - rgb              |   TILE:                   |     TYPE: 
      NAME: view         |     I:                    |       NAME: data-type
      VALUE: rgb         |       NAME: i             |       VALUE: uint32   
  INFO:                  |       VALUE: [0,100]      |
    FORMAT:              |     J:                    |
      DEFAULT: json      |       NAME: j             |
      LIST:              |       VALUE: [0,100]      |
      - json             |     K:                    |
      - yaml             |       NAME: k             |
      NAME: format       |       VALUE: [0,1]        |
      VALUE: yaml        |     SI:                   |
    ID:                  |       NAME: si            |
      NAME: id           |       VALUE: 2            |
      VALUE: 0           |     SJ:                   |
  RESOLUTION:            |       NAME: sj            |
    ALL:                 |       VALUE: 2            |
      NAME: resolution   |     SK:                   |
      VALUE: 1           |       NAME: sk            |
    X:                   |       VALUE: 1            |
      NAME: x-res        |   WIDTH:                  |
      VALUE: 0           |     NAME: width           |
    Y:                   |     VALUE: 100            |
      NAME: y-res        |   X:                      |
      VALUE: 0           |     NAME: x               |
    Z:                   |     VALUE: 0              |
      NAME: z-res        |   Y:                      |
      VALUE: 0           |     NAME: y               |
  WIDTH:                 |     VALUE: 0              |
    NAME: width          |   Z:                      |
    VALUE: 100           |     NAME: z               |
  X:                     |     VALUE: 0              |
    NAME: x              
    VALUE: 0             
  Y:                     
    NAME: y              
    VALUE: 0             
  Z:                     
    NAME: z              
    VALUE: 0             
                         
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
    - `INPUT.RESOLUTION.ALL` should apply to x and y, but not to z
        - Other members of `INPUT.RESOLUTION` overrule `INPUT.RESOLUTION.ALL`
        - These give a number of times to halve the image resolution along an axis.
    - `RUNTIME.TILE` has `SI`,`SJ`,and `SK` such that:
        - `RUNTIME.TILE.SI == 2**INPUT.RESOLUTION.X `
        - `RUNTIME.TILE.SJ == 2**INPUT.RESOLUTION.Y `
        - `RUNTIME.TILE.SK == 2**INPUT.RESOLUTION.Z `
