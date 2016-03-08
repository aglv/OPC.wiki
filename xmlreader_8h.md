xmlreader.h
opc/config.h
libxml/xmlreader.h
mce/textreader.h
opc/opc.h
opc/properties.c
libxml/xmlwriter.h
assert.h
mce/helper.h
opc/properties.h
libxml/xmlstring.h
opc/xmlwriter.h
opc/zip.h
opc/inputstream.h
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
opc/opc.h
stdio.h
mce/textreader.h
opc/internal.h
opc/xmlreader.h
opc/opc.h
mce/textreader.h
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
