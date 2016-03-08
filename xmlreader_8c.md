xmlreader.c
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
opc/xmlreader.c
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
opc\_error\_t
opc\_error\_t opcXmlReaderOpen
(opcContainer \*container, mceTextReader\_t \*mceTextReader, const
xmlChar \*partName, const char \*URL, const char \*encoding, int
options)
opcXmlReaderOpen
opcContainer
\*
container
mceTextReader\_t
\*
mceTextReader
const xmlChar \*
partName
const char \*
URL
const char \*
encoding
int
options
Open an MCE reader for `partName`. Parameters `URL`, `encoding` and
`options` will be passed unmodified to
<http://xmlsoft.org/html/libxml-xmlreader.html#xmlReaderForIO> and they
can we NULL, NULL, 0. Make sure the part exists. opcPartFind

xmlDocPtr
xmlDocPtr opcXmlReaderReadDoc
(opcContainer \*container, const xmlChar \*partName, const char \*URL,
const char \*encoding, int options)
opcXmlReaderReadDoc
opcContainer
\*
container
const xmlChar \*
partName
const char \*
URL
const char \*
encoding
int
options
Returns an libxml DOM document. Parameters `URL`, `encoding` and
`options` will be passed unmodified to
<http://xmlsoft.org/html/libxml-parser.html#xmlReadIO> and they can we
NULL, NULL, 0. Make sure the part exists. opcPartFind
