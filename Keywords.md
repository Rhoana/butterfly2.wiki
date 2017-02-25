Three keyword structures `from Settings.py import *` help butterfly layers share the same keywords when modifying `INPUT` requests, loading tiles at `RUNTIME` and serving text `OUTPUT`. 

### Writing Request Parsers and Queries

The `RequestParser.py` and `Query.py` subclasses have each have their own set of these `INPUT`,`RUNTIME`, and `OUTPUT` structures. You'll get and set them in a `DataQuery` like this: 
```python
from QueryLayer import *
query = DataQuery(**terms)
dtype = query.OUTPUT.INFO.TYPE
img = query.INPUT.IMAGE

# For printing in a single line such as any of the four examples in block quote below
def show(c):
    print c, img.VIEW.NAME,'the', dtype.VALUE, img.FORMAT.VALUE, 'with', img.VIEW.VALUE

# A FORMAT.VALUE that needs color uses COLOR.NAME to view TYPE.VALUE of large IDs
if img.FORMAT.VALUE in img.FORMAT.COLOR_LIST and dtype.VALUE in dtype.ID_LIST:
    img.VIEW.VALUE = img.VIEW.COLOR.NAME
    show('Changed:')
else:
    show('')

'''
view the uint8 png with grayscale
view the uint32 tif with grayscale
Changed: view the uint16 jpg with colormap
Changed: view the uint32 png with colormap
'''
```
- For the needed `terms` for `DataQuery`, please see [the DataQuery page](DataQuery)
- You can always get static `NAME` and `LIST` keywords from `DataQuery`
    - You should only set or get `VALUE` keywords from `query = DataQuery(**terms)`
    - The `VALUE` keywords from `DataQuery` will always be a global default `VALUE`
- `InfoQuery` and `TileQuery` work in much the same way

## All Keyword Structures
- Here are all three keywords structures with all default `VALUE`:
```
INPUT:                       | RUNTIME:                     | OUTPUT:                     
  FEATURES:                  |   IMAGE:                     |   INFO:                     
    BOOL_LIST:               |     BLOCK:                   |     CHANNEL:                
    - is_synapse             |       LIST:                  |       NAME: name            
    - is_neuron              |       - 1                    |     LIST:                   
    LABEL_LIST:              |       - 512                  |     - path                  
    - synapse_ids            |       NAME: block-size       |     - data-type             
    - neuron_ids             |       VALUE:                 |     - list                  
    LINK_LIST:               |       - 1                    |     - name                  
    - synapse_parent         |       - 512                  |     - dimensions            
    - neuron_children        |       - 512                  |     NAMES:                  
    LIST:                    |     LIST:                    |       NAME: list            
    - synapse_ids            |     - source-type            |     PATH:                   
    - neuron_ids             |     - block-size             |       NAME: path            
    - is_synapse             |     SOURCE:                  |     SIZE:                   
    - is_neuron              |       LIST:                  |       LIST:                 
    - synapse_keypoint       |       - hdf5                 |       - y                   
    - neuron_keypoint        |       - tilespecs            |       - x                   
    - synapse_parent         |       - mojo                 |       - z                   
    - neuron_children        |       - regularimagestack    |       NAME: dimensions      
    - voxel_list             |       NAME: source-type      |       X:                    
    NAME: feature            |       VALUE: hdf5            |         NAME: x             
    POINT_LIST:              |   TILE:                      |       Y:                    
    - synapse_keypoint       |     KJI:                     |         NAME: y             
    - neuron_keypoint        |       NAME: kji              |       Z:                    
    VOXEL_LIST:              |     LIST:                    |         NAME: z             
    - voxel_list             |     - kji                    |     TYPE:                   
  GROUP:                     |     - zyx                    |       ID_LIST:              
    LIST:                    |     - scales                 |       - uint16              
    - experiment             |     SCALES:                  |       - uint32              
    - sample                 |       NAME: scales           |       LIST:                 
    - dataset                |     ZYX:                     |       - uint16              
    - channel                |       NAME: zyx              |       - uint32              
    NAME: name               |                              |       - uint8               
  IMAGE:                     |                              |       - float32             
    FORMAT:                  |                              |       NAME: data-type       
      COLOR_LIST:            |                              |       RAW_LIST:             
      - png                  |                              |       - uint8               
      - jpg                  |                              |       - float32             
      - bmp                  |                              |       VALUE: uint8          
      LIST:                  |                              |                             
      - zip                  |                              |                             
      - png                  |                              |                             
      - jpg                  |                              |                             
      - bmp                  |                              |                             
      - tif                  |                              |                             
      - tiff                 |                              |                             
      NAME: format           |                              |                             
      TIF_LIST:              |                              |                             
      - tif                  |                              |                             
      - tiff                 |                              |                             
      VALUE: png             |                              |                             
      ZIP_LIST:              |                              |                             
      - zip                  |                              |                             
    LIST:                    |                              |                             
    - view                   |                              |                             
    - format                 |                              |                             
    VIEW:                    |                              |                             
      COLOR:                 |                              |                             
        NAME: colormap       |                              |                             
      GRAY:                  |                              |                             
        NAME: grayscale      |                              |                             
      LIST:                  |                              |                             
      - colormap             |                              |                             
      - grayscale            |                              |                             
      - rgb                  |                              |                             
      NAME: view             |                              |                             
      RGB:                   |                              |                             
        NAME: rgb            |                              |                             
      VALUE: grayscale       |                              |                             
  INFO:                      |                              |                             
    FORMAT:                  |                              |                             
      LIST:                  |                              |                             
      - json                 |                              |                             
      - yaml                 |                              |                             
      NAME: format           |                              |                             
      VALUE: json            |                              |                             
    ID:                      |                              |                             
      NAME: id               |                              |                             
    LIST:                    |                              |                             
    - id                     |                              |                             
    - format                 |                              |                             
  METHODS:                   |                              |                             
    FEAT:                    |                              |                             
      NAME: entity_feature   |                              |                             
    GROUP_LIST:              |                              |                             
    - experiments            |                              |                             
    - samples                |                              |                             
    - datasets               |                              |                             
    - channels               |                              |                             
    IMAGE_LIST:              |                              |                             
    - data                   |                              |                             
    - mask                   |                              |                             
    INFO_LIST:               |                              |                             
    - channel_metadata       |                              |                             
    - entity_feature         |                              |                             
    LIST:                    |                              |                             
    - entity_feature         |                              |                             
    - channel_metadata       |                              |                             
    - data                   |                              |                             
    - mask                   |                              |                             
    - experiments            |                              |                             
    - samples                |                              |                             
    - datasets               |                              |                             
    - channels               |                              |                             
    META:                    |                              |                             
      NAME: channel_metadata |                              |                             
    NAME: method             |                              |                             
  POSITION:                  |                              |                             
    DEPTH:                   |                              |                             
      NAME: depth            |                              |                             
      VALUE: 1               |                              |                             
    HEIGHT:                  |                              |                             
      NAME: height           |                              |                             
    LIST:                    |                              |                             
    - height                 |                              |                             
    - width                  |                              |                             
    - depth                  |                              |                             
    - y                      |                              |                             
    - x                      |                              |                             
    - z                      |                              |                             
    WIDTH:                   |                              |                             
      NAME: width            |                              |                             
    X:                       |                              |                             
      NAME: x                |                              |                             
    Y:                       |                              |                             
      NAME: y                |                              |                             
    Z:                       |                              |                             
      NAME: z                |                              |                             
  RESOLUTION:                |                              |                             
    LIST:                    |                              |                             
    - y-res                  |                              |                             
    - x-res                  |                              |                             
    - z-res                  |                              |                             
    - resolution             |                              |                             
    X:                       |                              |                             
      NAME: x-res            |                              |                             
    XY:                      |                              |                             
      NAME: resolution       |                              |                             
      VALUE: 0               |                              |                             
    Y:                       |                              |                             
      NAME: y-res            |                              |                             
    Z:                       |                              |                             
      NAME: z-res            |                              |                             
                             |                              |                                                                                       
```        
## NOTES
**On x, y, and z**
- The `NAMES` of `x`, `y`, and `z` are overloaded
    - In `INPUT.POSITION`, they define the origin of the full request in source voxels.
    - In `RUNTIME.TILE.OUTSIDE`, they count `block-size` offsets of a tile from the origin.
    - In `OUTPUT.SIZE`, they give the full-size source dimensions in source voxels.

**On block-size and resolution**
- The `block-size` defines the maximum output voxels for a given tile.
    - For all in `RUNTIME.SOURCE` except `mojo`, block size is arbitrary
         - The `block-size` for all but `mojo` is the shape of one image or slice.
- **The concept of `resolution`, scale, or zoom-level takes two forms here.**
    - `INPUT.RESOLUTION.XY` should apply to x and y, but not to z
        - Other members of `INPUT.RESOLUTION` overrule `INPUT.RESOLUTION.XY`
        - These give a number of times to halve the image resolution along an axis.
    - `RUNTIME.TILE.INSIDE` has `SI`,`SJ`,and `SK` such that:
        - `RUNTIME.TILE.INSIDE.SI == 2**INPUT.RESOLUTION.X `
        - `RUNTIME.TILE.INSIDE.SJ == 2**INPUT.RESOLUTION.Y `
        - `RUNTIME.TILE.INSIDE.SK == 2**INPUT.RESOLUTION.Z `
