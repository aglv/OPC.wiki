part.h
opc/config.h
opc/opc.h
assert.h
libxml/xmlstring.h
plib/plib.h
opc/config.h
opc/part.h
opc/internal.h
opc/xmlreader.h
opc/part.h
opc/opc.h
mce/textreader.h
OPC\_PART\_INVALID
Represents an invalid (resp. NULL) part. In releations
OPC\_PART\_INVALID also represents the root part.

xmlChar \*
typedef xmlChar\* opcPart
opcPart
Handle to an OPC part created by opcPartOpen. opcPartOpen.

opcPart
opcPart opcPartFind
(opcContainer \*container, const xmlChar \*absolutePath, const xmlChar
\*type, int flags)
opcPartFind
opcContainer
\*
container
const xmlChar \*
absolutePath
const xmlChar \*
type
int
flags
Find a part in a \\ container by `absolutePath` and/or `type`. Currently
no flags are supported.

opcPart
opcPart opcPartCreate
(opcContainer \*container, const xmlChar \*absolutePath, const xmlChar
\*type, int flags)
opcPartCreate
opcContainer
\*
container
const xmlChar \*
absolutePath
const xmlChar \*
type
int
flags
Creates a part in a \\ container with `absolutePath` and `type`.
Currently no flags are supported.

const xmlChar \*
const xmlChar\* opcPartGetType
(opcContainer \*c, opcPart part)
opcPartGetType
opcContainer
\*
c
opcPart
part
Returns the type of the container. The string is interned and must not
be freed.

const xmlChar \*
const xmlChar\* opcPartGetTypeEx
(opcContainer \*c, opcPart part, opc\_bool\_t override\_only)
opcPartGetTypeEx
opcContainer
\*
c
opcPart
part
opc\_bool\_t
override\_only
Returns the type of the container. If `override_only` then the return
value will be NULL for parts not having an override type. The string is
interned and must not be freed.

opc\_error\_t
opc\_error\_t opcPartDelete
(opcContainer \*container, const xmlChar \*absolutePath)
opcPartDelete
opcContainer
\*
container
const xmlChar \*
absolutePath
Deleted that part `absolutePath` in the `container`.

opcPart
opcPart opcPartGetFirst
(opcContainer \*container)
opcPartGetFirst
opcContainer
\*
container
Get the first part.


opcPart
opcPart opcPartGetNext
(opcContainer \*container, opcPart part)
opcPartGetNext
opcContainer
\*
container
opcPart
part
Get the next part. opcPartGetFirst

opc\_ofs\_t
opc\_ofs\_t opcPartGetSize
(opcContainer \*c, opcPart part)
opcPartGetSize
opcContainer
\*
c
opcPart
part
Returns the size in bytes of the `part`.
