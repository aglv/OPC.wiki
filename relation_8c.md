relation.c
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
opc/relation.c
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
opcContainerRelation
\*
opcContainerRelation\* opcContainerFindRelationByType
(opcContainer \*container, opcContainerRelation \*relation\_array,
opc\_uint32\_t relation\_items, const xmlChar \*mimeType)
opcContainerFindRelationByType
opcContainer
\*
container
opcContainerRelation
\*
relation\_array
opc\_uint32\_t
relation\_items
const xmlChar \*
mimeType
opcContainerRelation
\*
static opcContainerRelation\* \_opcRelationFind
(opcContainer \*container, opcPart part, opcRelation relation)
\_opcRelationFind
opcContainer
\*
container
opcPart
part
opcRelation
relation
opcRelation
opcRelation opcRelationFind
(opcContainer \*container, opcPart part, const xmlChar \*relationId,
const xmlChar \*mimeType)
opcRelationFind
opcContainer
\*
container
opcPart
part
const xmlChar \*
relationId
const xmlChar \*
mimeType
Find a relation originating from `part` in `container` with `relationId`
and/or `mimeType`. If `part` is OPC\_PART\_INVALID then part represents
the root part. relationId The relationId (e.g. "rId1") or NULL. mimeType
The mimeType or NULL.

opcPart
opcPart opcRelationGetInternalTarget
(opcContainer \*container, opcPart part, opcRelation relation)
opcRelationGetInternalTarget
opcContainer
\*
container
opcPart
part
opcRelation
relation
Returns the internal target. To test for an external target use
opcRelationGetExternalTarget. opcRelationGetExternalTarget

const xmlChar \*
const xmlChar\* opcRelationGetExternalTarget
(opcContainer \*container, opcPart part, opcRelation relation)
opcRelationGetExternalTarget
opcContainer
\*
container
opcPart
part
opcRelation
relation
Returns the external target or NULL if it is an internal target. The
string is interned. Must not be freed. opcRelationGetExternalTarget

opcRelation
opcRelation opcRelationFirst
(opcContainer \*container, opcPart part)
opcRelationFirst
opcContainer
\*
container
opcPart
part
Returns the first relation. The following code will dump all relations:

















opcRelation
opcRelation opcRelationNext
(opcContainer \*container, opcPart part, opcRelation relation)
opcRelationNext
opcContainer
\*
container
opcPart
part
opcRelation
relation
opcRelationFirst

void
void opcRelationGetInformation
(opcContainer \*container, opcPart part, opcRelation relation, const
xmlChar \*\*prefix, opc\_uint32\_t \*counter, const xmlChar \*\*type)
opcRelationGetInformation
opcContainer
\*
container
opcPart
part
opcRelation
relation
const xmlChar \*\*
prefix
opc\_uint32\_t
\*
counter
const xmlChar \*\*
type
Get information about a relation. opcRelationFirst

opc\_error\_t
opc\_error\_t opcRelationDelete
(opcContainer \*container, opcPart part, const xmlChar \*relationId,
const xmlChar \*mimeType)
opcRelationDelete
opcContainer
\*
container
opcPart
part
const xmlChar \*
relationId
const xmlChar \*
mimeType
Deleted the relation from the container. opcRelationFind.
