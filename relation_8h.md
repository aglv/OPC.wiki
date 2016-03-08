relation.h
opc/config.h
opc/opc.h
assert.h
libxml/xmlstring.h
plib/plib.h
opc/relation.h
opc/config.h
opc/internal.h
opc/relation.h
opc/xmlreader.h
opc/opc.h
mce/textreader.h
OPC\_RELATION\_INVALID
(-1)
Constant which represents an invalid relation.

opc\_uint32\_t
typedef opc\_uint32\_t opcRelation
opcRelation
Indentifier for an OPC relation.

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

const xmlChar \*
const xmlChar\* opcRelationGetType
(opcContainer \*container, opcPart part, opcRelation relation)
opcRelationGetType
opcContainer
\*
container
opcPart
part
opcRelation
relation
Returns the relations type. The string is interned. Must not be freed.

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

opc\_uint32\_t
opc\_uint32\_t opcRelationAdd
(opcContainer \*container, opcPart src, const xmlChar \*rid, opcPart
dest, const xmlChar \*type)
opcRelationAdd
opcContainer
\*
container
opcPart
src
const xmlChar \*
rid
opcPart
dest
const xmlChar \*
type
Add a relation to `container` from `src` part to `dest` part with id
`rid` and type `type`.

opc\_uint32\_t
opc\_uint32\_t opcRelationAddExternal
(opcContainer \*container, opcPart src, const xmlChar \*rid, const
xmlChar \*target, const xmlChar \*type)
opcRelationAddExternal
opcContainer
\*
container
opcPart
src
const xmlChar \*
rid
const xmlChar \*
target
const xmlChar \*
type
Add an external relation to `container` from `src` part to `target` URL
with id `rid` and type `type`.
