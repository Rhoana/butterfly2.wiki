Three keyword structures `from Settings.py import *` help butterfly layers share the same keywords when modifying `INPUT` requests, loading tiles at `RUNTIME` and serving text `OUTPUT`. 

### Writing Request Parsers and Queries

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
INPUT:                    | OUTPUT:                   | RUNTIME:                 
  DEPTH:                  |   INFO:                   |   DEPTH:                 
    NAME: depth           |     ALL_LIST: []          |     NAME: depth          
  HEIGHT:                 |     LIST:                 |   HEIGHT:                
    NAME: height          |       NAME: list          |     NAME: height         
  IMAGE:                  |     NAME:                 |   IMAGE:                 
    ALL_LIST: []          |       NAME: name          |     ALL_LIST: []         
    FORMAT:               |     PATH:                 |     BLOCK:               
      ALL_LIST:           |       NAME: path          |       NAME: block-size   
      - png               |     SIZE:                 |     PATH:                
      - jpg               |       ALL_LIST: []        |       NAME: path         
      - tif               |       NAME: dimensions    |     SOURCE:              
      - bmp               |       X:                  |       ALL_LIST:          
      - zip               |         NAME: x           |       - hdf5             
      LIST:               |       Y:                  |       - tilespecs        
      - png               |         NAME: y           |       - mojo             
      - jpg               |       Z:                  |       - regularimagestack
      - tif               |         NAME: z           |       LIST:              
      - bmp               |     TYPE:                 |       - hdf5             
      - zip               |       NAME: data-type     |       - tilespecs        
      NAME: format        |                           |       - mojo             
      VALUE: png          |                           |       - regularimagestack
    VIEW:                 |                           |       NAME: source-type  
      ALL_LIST:           |                           |       VALUE: hdf5        
      - grayscale         |                           |   TILE:                  
      - colormap          |                           |     ALL_LIST: []         
      - rgb               |                           |     I:                   
      LIST:               |                           |       NAME: i            
      - grayscale         |                           |     J:                   
      - colormap          |                           |       NAME: j            
      - rgb               |                           |     K:                   
      NAME: view          |                           |       NAME: k            
      VALUE: grayscale    |                           |     SI:                  
  INFO:                   |                           |       NAME: si           
    ALL_LIST: []          |                           |     SJ:                  
    FORMAT:               |                           |       NAME: sj           
      ALL_LIST:           |                           |     SK:                  
      - json              |                           |       NAME: sk           
      - yaml              |                           |   WIDTH:                 
      LIST:               |                           |     NAME: width          
      - json              |                           |   X:                     
      - yaml              |                           |     NAME: x              
      NAME: format        |                           |   Y:                     
      VALUE: json         |                           |     NAME: y              
    ID:                   |                           |   Z:                     
      NAME: id            |                           |     NAME: z              
  RESOLUTION:             |                           |                          
    ALL_LIST: []          |                           |                          
    X:                    |                           |                          
      NAME: x-res         |                           |                          
    XY:                   |                           |                          
      NAME: resolution    |                           |                          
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
