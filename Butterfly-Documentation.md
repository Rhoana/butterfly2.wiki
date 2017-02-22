## For Clients of the Server

    - The [API for images and info is outlined here][0]
    - Check this page again after 2017-03-15 for examples

## For Developers of the Server

    - You'll first want to see [Keywords page](https://github.com/Rhoana/butterfly2/wiki/Keywords)
        - The Keyword Structures show which `NAMES` and `VALUES` all modules can get and set.
    - For a layout of the `RequestHandler` subclasses, check back by the end of March.
        - `API` This fully-featured handler can prepare `InfoQuery` and `DataQuery`. 
        - `OCP` This more standard handler will prepare `DataQuery` like the API.
    - To get started check out the guides to each of the three `QueryLayer subclasses
        - `InfoQuery` (This takes dictionary requests. It's ready for a `DataQuery`)
        - `DataQuery` ([This takes volume requests][1]. It's ready for many `TileQuery`)
        - `TileQuery` (This takes small requests. It's ready for the `ImageLayer`)
    - For a layout of the `ImageLayer` subclasses, check back by the end of March.
    - For a layout of the `DataBaseLayer` subclasses, check back by 2017-03-15.
    - For a layout of the `CoreLayer`, check back by the end of March.

[0]: https://github.com/microns-ariadne/ariadne-nda/blob/master/specs/finished.md#readme
[1]: https://github.com/Rhoana/butterfly2/wiki/DataQuery