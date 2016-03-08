part.c
opc/opc.h
internal.h
libxml/xmlwriter.h
assert.h
mce/helper.h
opc/properties.h
libxml/xmlstring.h
opc/xmlwriter.h
opc/zip.h
opc/inputstream.h
internal.h
plib/plib.h
opc/relation.h
opc/container.h
opc/config.h
opc/xmlreader.h
opc/file.h
mce/textwriter.h
opc/outputstream.h
libxml/xmlreader.h
opc/part.c
opc/part.h
mce/config.h
zlib.h
opc/opc.h
stdio.h
mce/textreader.h
opcPart
static opcPart opcPartOpenEx
(opcContainer \*container, const xmlChar \*absolutePath, const xmlChar
\*type, int flags, opc\_bool\_t create\_part)
opcPartOpenEx
opcContainer
\*
container
const xmlChar \*
absolutePath
const xmlChar \*
type
int
flags
opc\_bool\_t
create\_part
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
