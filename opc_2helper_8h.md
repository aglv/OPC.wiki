helper.h
opc/config.h
opc/helper.c
opc/zip.c
opc/helper.h
assert.h
libxml/xmlstring.h
plib/plib.h
opc/config.h
opc\_uint16\_t
opc\_uint16\_t opcHelperAssembleSegmentName
(char \*out, opc\_uint16\_t out\_size, const xmlChar \*name,
opc\_uint32\_t segment\_number, opc\_uint32\_t next\_segment\_id,
opc\_bool\_t rels\_segment, opc\_uint16\_t \*out\_max)
opcHelperAssembleSegmentName
char \*
out
opc\_uint16\_t
out\_size
const xmlChar \*
name
opc\_uint32\_t
segment\_number
opc\_uint32\_t
next\_segment\_id
opc\_bool\_t
rels\_segment
opc\_uint16\_t
\*
out\_max
Constructs a segment name.

opc\_error\_t
opc\_error\_t opcHelperSplitFilename
(opc\_uint8\_t \*filename, opc\_uint32\_t filename\_length,
opc\_uint32\_t \*segment\_number, opc\_bool\_t \*last\_segment,
opc\_bool\_t \*rel\_segment)
opcHelperSplitFilename
opc\_uint8\_t
\*
filename
opc\_uint32\_t
filename\_length
opc\_uint32\_t
\*
segment\_number
opc\_bool\_t
\*
last\_segment
opc\_bool\_t
\*
rel\_segment
Splits a filename into the segment informations.

Contains helper functions for the opc module.
