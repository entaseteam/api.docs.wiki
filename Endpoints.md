# Productions
## Production Object
The Production object contains all information about the nature of the events.

**PROPERTIES**
* ``id`` (string)
* ``title`` (string)
* ``story`` (markup string)
* ``tags`` (array) - Tags extracted from the story.
* ``tags.name`` (string) - Tag name.
* ``tags.type`` (int) - TagType enumeration. ``0`` for Hashtag, ``1`` for Persontag.
* ``length`` (int) - Length in minutes.
* ``minAgeRestriction`` (int) - Age restriction.
* ``dateCreated`` (timestamp)
<br><br><br>

## Production Endpoints
### ``GET`` /v2/productions

**INPUT / SORT**
* ``sort`` - Sort by field. 
> > Fields: ``id``.<br>
> > Directions: ``asc`` | ``desc``. Default: `desc`.<br>
> > Example: sort[id] = `asc`.

**INPUT / PAGING**
* ``after`` - Server after object ID.
* ``limit`` - Limit the response. Min: ``1``. Max: ``100``. Default: ``30``.

**CURL EXAMPLE**
```console
$ curl -G https://api.entase.bg/v2/productions \
       -u your_api_key: \
       -d limit=10
       -d "sort[id]"=asc
```
<br><br><br>

### ``GET`` /v2/productions/{id}

**CURL EXAMPLE**
```console
$ curl -G https://api.entase.bg/v2/productions/{id} \
       -u your_api_key:
```
<br><br><br>


