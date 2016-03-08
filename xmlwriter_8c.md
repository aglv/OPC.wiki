xmlwriter.c
opc/opc.h
mce/textreader.h
libxml/xmlwriter.h
assert.h
mce/helper.h
opc/properties.h
libxml/xmlstring.h
opc/xmlwriter.c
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
int
static int opcTextWriterWrite
(void \*context, const char \*buffer, int len)
opcTextWriterWrite
void \*
context
const char \*
buffer
int
len
int
static int opcTextWriterClose
(void \*context)
opcTextWriterClose
void \*
context
mceTextWriter
\*
mceTextWriter\* mceTextWriterOpen
(opcContainer \*c, opcPart part, opcCompressionOption\_t
compression\_option)
mceTextWriterOpen
opcContainer
\*
c
opcPart
part
opcCompressionOption\_t
compression\_option
Create an MCE text writer for `part` in `container` with compression
`compression_option`. Make sure the part exists. opcPartFind
