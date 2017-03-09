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
INPUT:                                 | RUNTIME:                               | OUTPUT:                               
  FEATURES:                            |   CACHE:                               |   INFO:                               
    BOOL_LIST:                         |     LIST:                              |     CHANNEL:                          
    - is_synapse                       |     - max-cache-size                   |       NAME: name                      
    - is_neuron                        |     - meta-size                        |     LIST:                             
    LABEL_LIST:                        |     MAX:                               |     - path                            
    - synapse_ids                      |       NAME: max-cache-size             |     - data-type                       
    - neuron_ids                       |       VALUE: 1073741824                |     - list                            
    LINK_LIST:                         |     META:                              |     - name                            
    - synapse_parent                   |       NAME: meta-size                  |     - dimensions                      
    - neuron_children                  |       VALUE: 567                       |     NAMES:                            
    LIST:                              |   DB:                                  |       NAME: list                      
    - neuron_children                  |     FILE:                              |     PATH:                             
    - synapse_ids                      |       LIST:                            |       NAME: path                      
    - neuron_ids                       |       - synapse-connections.json       |     SIZE:                             
    - neuron_keypoint                  |       - synapse_center                 |       LIST:                           
    - is_neuron                        |       POINT:                           |       - y                             
    - voxel_list                       |         LIST:                          |       - x                             
    - synapse_keypoint                 |         - y                            |       - z                             
    - synapse_parent                   |         - x                            |       NAME: dimensions                
    - is_synapse                       |         - z                            |       X:                              
    NAME: feature                      |         NAME: synapse_center           |         NAME: x                       
    NEURON_CHILDREN:                   |         X:                             |       Y:                              
      NAME: neuron_children            |           NAME: x                      |         NAME: y                       
    NEURON_LIST:                       |         Y:                             |       Z:                              
    - neuron_keypoint                  |           NAME: y                      |         NAME: z                       
    - neuron_ids                       |         Z:                             |     TYPE:                             
    - is_neuron                        |           NAME: z                      |       ID_LIST:                        
    POINT_LIST:                        |       SYNAPSE:                         |       - uint16                        
    - synapse_keypoint                 |         LIST:                          |       - uint32                        
    - neuron_keypoint                  |         - neuron_1                     |       LIST:                           
    SYNAPSE_LINKS:                     |         - neuron_2                     |       - uint16                        
      NAME: synapse_parent             |         NAME: synapse-connections.json |       - uint32                        
    SYNAPSE_LIST:                      |         NEURON_LIST:                   |       - uint8                         
    - synapse_keypoint                 |         - neuron_1                     |       - float32                       
    - neuron_children                  |         - neuron_2                     |       NAME: data-type                 
    - synapse_parent                   |     JOIN:                              |       RAW_LIST:                       
    - synapse_ids                      |       NAME: '{}://{}'                  |       - uint8                         
    - is_synapse                       |     LIST:                              |       - float32                       
    VOXEL_LIST:                        |     - '{}://{}'                        |       VALUE: uint8                    
    - voxel_list                       |     TABLE:                             |                                       
  GROUP:                               |       LIST:                            |                                       
    LIST:                              |       - neuron                         |                                       
    - experiment                       |       - synapse                        |                                       
    - sample                           |       NEURON:                          |                                       
    - dataset                          |         KEY:                           |                                       
    - channel                          |           NAME: neuron                 |                                       
    NAME: name                         |         KEY_LIST:                      |                                       
  IMAGE:                               |         - neuron                       |                                       
    FORMAT:                            |         LIST:                          |                                       
      COLOR_LIST:                      |         - neuron                       |                                       
      - png                            |         NAME: neuron                   |                                       
      - jpg                            |       SYNAPSE:                         |                                       
      - bmp                            |         KEY:                           |                                       
      LIST:                            |           NAME: __id                   |                                       
      - zip                            |         KEY_LIST:                      |                                       
      - png                            |         - n1                           |                                       
      - jpg                            |         - n2                           |                                       
      - bmp                            |         LIST:                          |                                       
      - tif                            |         - n1                           |                                       
      - tiff                           |         - n2                           |                                       
      NAME: format                     |         - __id                         |                                       
      TIF_LIST:                        |         NAME: synapse                  |                                       
      - tif                            |         NEURON_LIST:                   |                                       
      - tiff                           |         - n1                           |                                       
      VALUE: png                       |         - n2                           |                                       
      ZIP_LIST:                        |   ERROR:                               |                                       
      - zip                            |     CHECK:                             |                                       
    LIST:                              |       NAME: check                      |                                       
    - view                             |     LIST:                              |                                       
    - format                           |     - term                             |                                       
    VIEW:                              |     - check                            |                                       
      COLOR:                           |     - value                            |                                       
        NAME: colormap                 |     OUT:                               |                                       
      GRAY:                            |       NAME: value                      |                                       
        NAME: grayscale                |     TERM:                              |                                       
      LIST:                            |       NAME: term                       |                                       
      - colormap                       |   IMAGE:                               |                                       
      - grayscale                      |     BLOCK:                             |                                       
      - rgb                            |       LIST:                            |                                       
      NAME: view                       |       - 1                              |                                       
      RGB:                             |       - 512                            |                                       
        NAME: rgb                      |       NAME: block-size                 |                                       
      VALUE: grayscale                 |       VALUE:                           |                                       
  INFO:                                |       - 1                              |                                       
    FORMAT:                            |       - 512                            |                                       
      LIST:                            |       - 512                            |                                       
      - json                           |     LIST:                              |                                       
      - yaml                           |     - source-type                      |                                       
      NAME: format                     |     - block-size                       |                                       
      VALUE: json                      |     SOURCE:                            |                                       
    ID:                                |       HDF5:                            |                                       
      NAME: id                         |         INNER:                         |                                       
    LIST:                              |           NAME: dataset-path           |                                       
    - id                               |           VALUE: main                  |                                       
    - format                           |         LIST:                          |                                       
  METHODS:                             |         - filename                     |                                       
    FEAT:                              |         - dataset-path                 |                                       
      NAME: entity_feature             |         NAME: hdf5                     |                                       
    GROUP_LIST:                        |         OUTER:                         |                                       
    - experiments                      |           NAME: filename               |                                       
    - samples                          |       LIST:                            |                                       
    - datasets                         |       - hdf5                           |                                       
    - channels                         |       - tilespecs                      |                                       
    IMAGE_LIST:                        |       - mojo                           |                                       
    - data                             |       - regularimagestack              |                                       
    - mask                             |       NAME: source-type                |                                       
    INFO_LIST:                         |       VALUE: regularimagestack         |                                       
    - channel_metadata                 |   TILE:                                |                                       
    - entity_feature                   |     KJI:                               |                                       
    LIST:                              |       NAME: kji                        |                                       
    - entity_feature                   |     LIST:                              |                                       
    - channel_metadata                 |     - kji                              |                                       
    - data                             |     - zyx                              |                                       
    - mask                             |     - scales                           |                                       
    - experiments                      |     SCALES:                            |                                       
    - samples                          |       NAME: scales                     |                                       
    - datasets                         |     ZYX:                               |                                       
    - channels                         |       NAME: zyx                        |                                       
    META:                              |                                        |                                       
      NAME: channel_metadata           |                                        |                                       
    NAME: method                       |                                        |                                       
  POSITION:                            |                                        |                                       
    DEPTH:                             |                                        |                                       
      NAME: depth                      |                                        |                                       
      VALUE: 1                         |                                        |                                       
    HEIGHT:                            |                                        |                                       
      NAME: height                     |                                        |                                       
    LIST:                              |                                        |                                       
    - height                           |                                        |                                       
    - width                            |                                        |                                       
    - depth                            |                                        |                                       
    - y                                |                                        |                                       
    - x                                |                                        |                                       
    - z                                |                                        |                                       
    WIDTH:                             |                                        |                                       
      NAME: width                      |                                        |                                       
    X:                                 |                                        |                                       
      NAME: x                          |                                        |                                       
    Y:                                 |                                        |                                       
      NAME: y                          |                                        |                                       
    Z:                                 |                                        |                                       
      NAME: z                          |                                        |                                       
  RESOLUTION:                          |                                        |                                       
    LIST:                              |                                        |                                       
    - y-res                            |                                        |                                       
    - x-res                            |                                        |                                       
    - z-res                            |                                        |                                       
    - resolution                       |                                        |                                       
    X:                                 |                                        |                                       
      NAME: x-res                      |                                        |                                       
    XY:                                |                                        |                                       
      NAME: resolution                 |                                        |                                       
      VALUE: 0                         |                                        |                                       
    Y:                                 |                                        |                                       
      NAME: y-res                      |                                        |                                       
    Z:                                 |                                        |                                       
      NAME: z-res                      |                                        |                                       
                                       |                                        |                                                                                                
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
    - `RUNTIME.TILE` has `SCALES` such that:
        - `RUNTIME.TILE.SCALES.VALUE == map(lambda r: 2**getattr(INPUT.RESOLUTION,r).VALUE,'ZYX')`
        - Or, in pseudocode `RUNTIME.TILE.SCALES = 2**INPUT.RESOLUTION`
