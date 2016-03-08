internal.h
opc/config.h
opc/container.h
opc/zip.h
zlib.h
mce/textreader.h
opc/container.c
opc/inputstream.c
opc/part.c
opc/relation.c
opc/xmlreader.c
opc/zip.c
libxml/xmlwriter.h
assert.h
mce/helper.h
opc/properties.h
libxml/xmlstring.h
opc/xmlwriter.h
opc/zip.h
opc/inputstream.h
opc/internal.h
plib/plib.h
opc/relation.h
opc/container.h
opc/config.h
opc/xmlreader.h
opc/file.h
mce/textwriter.h
opc/outputstream.h
libxml/xmlreader.h
opc/part.h
mce/config.h
zlib.h
opc/opc.h
stdio.h
mce/textreader.h
OPC\_FILERAWBUFFER\_STRUCT
OPC\_ZIPSEGMENT\_STRUCT
OPC\_ZIP\_STRUCT
OPC\_ZIPINFLATESTATE\_STRUCT
OPC\_ZIPOUTPUTSTREAM\_STRUCT
OPC\_ZIPINPUTSTREAM\_STRUCT
OPC\_QNAME\_LEVEL
OPC\_CONTAINER\_INPUTSTREAM\_STRUCT
OPC\_CONTAINER\_OUTPUTSTREAM\_STRUCT
OPC\_CONTAINER\_RELATION\_TYPE\_STRUCT
OPC\_CONTAINER\_EXTERNAL\_RELATION\_STRUCT
OPC\_RELATION\_STRUCT
OPC\_CONTAINER\_RELATION\_STRUCT
OPC\_CONTAINER\_PART\_STRUCT
OPC\_CONTAINER\_PART\_PREFIX\_STRUCT
OPC\_CONTAINER\_TYPE\_STRUCT
OPC\_CONTAINER\_EXTENSION\_STRUCT
OPC\_CONTAINER\_STRUCT
OPC\_CONTAINER\_RELID\_COUNTER\_NONE
0xFFFF
OPC\_CONTAINER\_RELID\_COUNTER
rel
((rel)&0xFFFF)
OPC\_CONTAINER\_RELID\_PREFIX
rel
(((rel)\>\>16)&0xFFFF)
struct
OPC\_FILERAWBUFFER\_STRUCT
typedef struct OPC\_FILERAWBUFFER\_STRUCT opcFileRawBuffer
opcFileRawBuffer
struct
OPC\_ZIPSEGMENT\_STRUCT
typedef struct OPC\_ZIPSEGMENT\_STRUCT opcZipSegment
opcZipSegment
struct
OPC\_ZIPINFLATESTATE\_STRUCT
typedef struct OPC\_ZIPINFLATESTATE\_STRUCT opcZipInflateState
opcZipInflateState
struct
OPC\_QNAME\_LEVEL
typedef struct OPC\_QNAME\_LEVEL opcQNameLevel\_t
opcQNameLevel\_t
struct
OPC\_CONTAINER\_RELATION\_TYPE\_STRUCT
typedef struct OPC\_CONTAINER\_RELATION\_TYPE\_STRUCT
opcContainerRelationType
opcContainerRelationType
struct
OPC\_CONTAINER\_EXTERNAL\_RELATION\_STRUCT
typedef struct OPC\_CONTAINER\_EXTERNAL\_RELATION\_STRUCT
opcContainerExternalRelation
opcContainerExternalRelation
struct
OPC\_CONTAINER\_RELATION\_STRUCT
typedef struct OPC\_CONTAINER\_RELATION\_STRUCT opcContainerRelation
opcContainerRelation
struct
OPC\_CONTAINER\_PART\_STRUCT
typedef struct OPC\_CONTAINER\_PART\_STRUCT opcContainerPart
opcContainerPart
struct
OPC\_CONTAINER\_PART\_PREFIX\_STRUCT
typedef struct OPC\_CONTAINER\_PART\_PREFIX\_STRUCT
opcContainerRelPrefix
opcContainerRelPrefix
struct
OPC\_CONTAINER\_TYPE\_STRUCT
typedef struct OPC\_CONTAINER\_TYPE\_STRUCT opcContainerType
opcContainerType
struct
OPC\_CONTAINER\_EXTENSION\_STRUCT
typedef struct OPC\_CONTAINER\_EXTENSION\_STRUCT opcContainerExtension
opcContainerExtension
opc\_error\_t
opc\_error\_t opcXmlReaderOpenEx
(opcContainer \*container, mceTextReader\_t \*mceTextReader, const
xmlChar \*partName, opc\_bool\_t rels\_segment, const char \*URL, const
char \*encoding, int options)
opcXmlReaderOpenEx
opcContainer
\*
container
mceTextReader\_t
\*
mceTextReader
const xmlChar \*
partName
opc\_bool\_t
rels\_segment
const char \*
URL
const char \*
encoding
int
options
opcContainerInputStream
\*
opcContainerInputStream\* opcContainerOpenInputStreamEx
(opcContainer \*container, const xmlChar \*name, opc\_bool\_t
rels\_segment)
opcContainerOpenInputStreamEx
opcContainer
\*
container
const xmlChar \*
name
opc\_bool\_t
rels\_segment
opcContainerOutputStream
\*
opcContainerOutputStream\* opcContainerCreateOutputStreamEx
(opcContainer \*container, const xmlChar \*name, opc\_bool\_t
rels\_segment, opcCompressionOption\_t compression\_option)
opcContainerCreateOutputStreamEx
opcContainer
\*
container
const xmlChar \*
name
opc\_bool\_t
rels\_segment
opcCompressionOption\_t
compression\_option
opcContainerExtension
\*
opcContainerExtension\* opcContainerInsertExtension
(opcContainer \*container, const xmlChar \*extension, opc\_bool\_t
insert)
opcContainerInsertExtension
opcContainer
\*
container
const xmlChar \*
extension
opc\_bool\_t
insert
opcContainerPart
\*
opcContainerPart\* opcContainerInsertPart
(opcContainer \*container, const xmlChar \*name, opc\_bool\_t insert)
opcContainerInsertPart
opcContainer
\*
container
const xmlChar \*
name
opc\_bool\_t
insert
opc\_error\_t
opc\_error\_t opcContainerDeletePart
(opcContainer \*container, const xmlChar \*name)
opcContainerDeletePart
opcContainer
\*
container
const xmlChar \*
name
opcContainerRelation
\*
opcContainerRelation\* opcContainerFindRelation
(opcContainer \*container, opcContainerRelation \*relation\_array,
opc\_uint32\_t relation\_items, opcRelation relation)
opcContainerFindRelation
opcContainer
\*
container
opcContainerRelation
\*
relation\_array
opc\_uint32\_t
relation\_items
opcRelation
relation
opc\_error\_t
opc\_error\_t opcContainerDeleteRelation
(opcContainer \*container, opcContainerRelation \*\*relation\_array,
opc\_uint32\_t \*relation\_items, opcRelation relation)
opcContainerDeleteRelation
opcContainer
\*
container
opcContainerRelation
\*\*
relation\_array
opc\_uint32\_t
\*
relation\_items
opcRelation
relation
opcContainerRelation
\*
opcContainerRelation\* opcContainerInsertRelation
(opcContainerRelation \*\*relation\_array, opc\_uint32\_t
\*relation\_items, opc\_uint32\_t relation\_id, xmlChar
\*relation\_type, opc\_uint32\_t target\_mode, xmlChar \*target\_ptr)
opcContainerInsertRelation
opcContainerRelation
\*\*
relation\_array
opc\_uint32\_t
\*
relation\_items
opc\_uint32\_t
relation\_id
xmlChar \*
relation\_type
opc\_uint32\_t
target\_mode
xmlChar \*
target\_ptr
opcContainerExternalRelation
\*
opcContainerExternalRelation\* insertExternalRelation
(opcContainer \*container, const xmlChar \*target, opc\_bool\_t insert)
insertExternalRelation
opcContainer
\*
container
const xmlChar \*
target
opc\_bool\_t
insert
opcContainerRelationType
\*
opcContainerRelationType\* opcContainerInsertRelationType
(opcContainer \*container, const xmlChar \*type, opc\_bool\_t insert)
opcContainerInsertRelationType
opcContainer
\*
container
const xmlChar \*
type
opc\_bool\_t
insert
opcContainerType
\*
opcContainerType\* insertType
(opcContainer \*container, const xmlChar \*type, opc\_bool\_t insert)
insertType
opcContainer
\*
container
const xmlChar \*
type
opc\_bool\_t
insert
opc\_bool\_t
opc\_bool\_t opcContainerDeletePartEx
(opcContainer \*container, const xmlChar \*partName, opc\_bool\_t
rels\_segment)
opcContainerDeletePartEx
opcContainer
\*
container
const xmlChar \*
partName
opc\_bool\_t
rels\_segment
opcContainerRelation
\*
opcContainerRelation\* opcContainerFindRelationById
(opcContainer \*container, opcContainerRelation \*relation\_array,
opc\_uint32\_t relation\_items, const xmlChar \*relation\_id)
opcContainerFindRelationById
opcContainer
\*
container
opcContainerRelation
\*
relation\_array
opc\_uint32\_t
relation\_items
const xmlChar \*
relation\_id
opc\_error\_t
opc\_error\_t opcQNameLevelAdd
(opcQNameLevel\_t \*\*list\_array, opc\_uint32\_t \*list\_items,
opcQNameLevel\_t \*item)
opcQNameLevelAdd
opcQNameLevel\_t
\*\*
list\_array
opc\_uint32\_t
\*
list\_items
opcQNameLevel\_t
\*
item
opcQNameLevel\_t
\*
opcQNameLevel\_t\* opcQNameLevelLookup
(opcQNameLevel\_t \*list\_array, opc\_uint32\_t list\_items, const
xmlChar \*ns, const xmlChar \*ln)
opcQNameLevelLookup
opcQNameLevel\_t
\*
list\_array
opc\_uint32\_t
list\_items
const xmlChar \*
ns
const xmlChar \*
ln
opc\_error\_t
opc\_error\_t opcQNameLevelCleanup
(opcQNameLevel\_t \*list\_array, opc\_uint32\_t \*list\_items,
opc\_uint32\_t level, opc\_uint32\_t \*max\_level)
opcQNameLevelCleanup
opcQNameLevel\_t
\*
list\_array
opc\_uint32\_t
\*
list\_items
opc\_uint32\_t
level
opc\_uint32\_t
\*
max\_level
opc\_error\_t
opc\_error\_t opcQNameLevelPush
(opcQNameLevel\_t \*\*list\_array, opc\_uint32\_t \*list\_items,
opcQNameLevel\_t \*item)
opcQNameLevelPush
opcQNameLevel\_t
\*\*
list\_array
opc\_uint32\_t
\*
list\_items
opcQNameLevel\_t
\*
item
opc\_bool\_t
opc\_bool\_t opcQNameLevelPopIfMatch
(opcQNameLevel\_t \*list\_array, opc\_uint32\_t \*list\_items, const
xmlChar \*ns, const xmlChar \*ln, opc\_uint32\_t level)
opcQNameLevelPopIfMatch
opcQNameLevel\_t
\*
list\_array
opc\_uint32\_t
\*
list\_items
const xmlChar \*
ns
const xmlChar \*
ln
opc\_uint32\_t
level
