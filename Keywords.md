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
    - is_synapse             |       NAME: block-size       |       NAME: name            
    - is_neuron              |     LIST:                    |     LIST:                   
    LABEL_LIST:              |     - source-type            |     - path                  
    - synapse_ids            |     - block-size             |     - data-type             
    - neuron_ids             |     SOURCE:                  |     - list                  
    LINK_LIST:               |       LIST:                  |     - name                  
    - synapse_parent         |       - hdf5                 |     - dimensions            
    - neuron_children        |       - tilespecs            |     NAMES:                  
    LIST:                    |       - mojo                 |       NAME: list            
    - synapse_ids            |       - regularimagestack    |     PATH:                   
    - neuron_ids             |       NAME: source-type      |       NAME: path            
    - is_synapse             |       VALUE: hdf5            |     SIZE:                   
    - is_neuron              |   TILE:                      |       LIST:                 
    - synapse_keypoint       |     INSIDE:                  |       - y                   
    - neuron_keypoint        |       I:                     |       - x                   
    - synapse_parent         |         NAME: i              |       - z                   
    - neuron_children        |       J:                     |       NAME: dimensions      
    - voxel_list             |         NAME: j              |       X:                    
    NAME: feature            |       K:                     |         NAME: x             
    POINT_LIST:              |         NAME: k              |       Y:                    
    - synapse_keypoint       |       LIST:                  |         NAME: y             
    - neuron_keypoint        |       - i                    |       Z:                    
    VOXEL_LIST:              |       - k                    |         NAME: z             
    - voxel_list             |       - j                    |     TYPE:                   
  GROUP:                     |       - sk                   |       ID_LIST:              
    LIST:                    |       - sj                   |       - uint16              
    - experiment             |       - si                   |       - uint32              
    - sample                 |       SI:                    |       LIST:                 
    - dataset                |         NAME: si             |       - uint16              
    - channel                |       SJ:                    |       - uint32              
    NAME: name               |         NAME: sj             |       - uint8               
  IMAGE:                     |       SK:                    |       - float32             
    FORMAT:                  |         NAME: sk             |       NAME: data-type       
      COLOR_LIST:            |     OUTSIDE:                 |       RAW_LIST:             
      - png                  |       LIST:                  |       - uint8               
      - jpg                  |       - y                    |       - float32             
      - bmp                  |       - x                    |       VALUE: uint8          
      LIST:                  |       - z                    |                             
      - zip                  |       X:                     |                             
      - png                  |         NAME: x              |                             
      - jpg                  |       Y:                     |                             
      - bmp                  |         NAME: y              |                             
      - tif                  |       Z:                     |                             
      - tiff                 |         NAME: z              |                             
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
