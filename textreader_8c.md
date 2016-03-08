textreader.c
mce/textreader.h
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
mce/textreader.c
mce/textreader.h
char
char ns\_mce[]
[]
ns\_mce
="http://schemas.openxmlformats.org/markup-compatibility/2006"
const char
const char ns\_xml[]
[]
ns\_xml
="http://www.w3.org/2000/xmlns/"
const char
const char \_xmlns[]
[]
\_xmlns
="xmlns"
int
int mceTextReaderInit
(mceTextReader\_t \*mceTextReader, xmlTextReaderPtr reader)
mceTextReaderInit
mceTextReader\_t
\*
mceTextReader
xmlTextReaderPtr
reader
Creates an mceTextReader from an XmlTextReader.



<http://xmlsoft.org/html/libxml-xmlreader.html#xmlNewTextReaderFilename>

int
int mceTextReaderCleanup
(mceTextReader\_t \*mceTextReader)
mceTextReaderCleanup
mceTextReader\_t
\*
mceTextReader
Cleanup MCE reader, i.e. free all resources. Also calls
xmlTextReaderClose and xmlFreeTextReader.
<http://xmlsoft.org/html/libxml-xmlreader.html#xmlTextReaderClose>
<http://xmlsoft.org/html/libxml-xmlreader.html#xmlFreeTextReader>

xmlChar \*
static xmlChar\* xmlStrDupArray
(const xmlChar \*value)
xmlStrDupArray
const xmlChar \*
value
xmlChar \*
static xmlChar\* xmlStrArrayFirst
(xmlChar \*a, int \*entry\_len)
xmlStrArrayFirst
xmlChar \*
a
int \*
entry\_len
pbool\_t
static pbool\_t xmlStrArrayValid
(const xmlChar \*e)
xmlStrArrayValid
const xmlChar \*
e
xmlChar \*
static xmlChar\* xmlStrArrayNext
(xmlChar \*e, int \*entry\_len)
xmlStrArrayNext
xmlChar \*
e
int \*
entry\_len
void
void mceRaiseError
(xmlTextReader \*reader, mceCtx\_t \*ctx, mceError\_t error, const
xmlChar \*str,...)
mceRaiseError
xmlTextReader \*
reader
mceCtx\_t
\*
ctx
mceError\_t
error
const xmlChar \*
str
...
Signal an error to the MCE processor.

void
static void mceTextReaderProcessAttributes
(xmlTextReader \*reader, mceCtx\_t \*ctx, puint32\_t level)
mceTextReaderProcessAttributes
xmlTextReader \*
reader
mceCtx\_t
\*
ctx
puint32\_t
level
pbool\_t
static pbool\_t mceTextReaderProcessStartElement
(xmlTextReader \*reader, mceCtx\_t \*ctx, puint32\_t level, const
xmlChar \*ns, const xmlChar \*ln)
mceTextReaderProcessStartElement
xmlTextReader \*
reader
mceCtx\_t
\*
ctx
puint32\_t
level
const xmlChar \*
ns
const xmlChar \*
ln
pbool\_t
static pbool\_t mceTextReaderProcessEndElement
(xmlTextReader \*reader, mceCtx\_t \*ctx, puint32\_t level, const
xmlChar \*ns, const xmlChar \*ln)
mceTextReaderProcessEndElement
xmlTextReader \*
reader
mceCtx\_t
\*
ctx
puint32\_t
level
const xmlChar \*
ns
const xmlChar \*
ln
int
int mceTextReaderPostprocess
(xmlTextReader \*reader, mceCtx\_t \*ctx, int ret)
mceTextReaderPostprocess
xmlTextReader \*
reader
mceCtx\_t
\*
ctx
int
ret
Internal function which does the MCE postprocessing. E.g.
mceTextReaderRead() is implemented as

This function is exposed to make existing libxm2 xmlTextReader MCE
aware.

mceError\_t
mceError\_t mceTextReaderGetError
(mceTextReader\_t \*mceTextReader)
mceTextReaderGetError
mceTextReader\_t
\*
mceTextReader
Get the error code.

int
int mceTextReaderRead
(mceTextReader\_t \*mceTextReader)
mceTextReaderRead
mceTextReader\_t
\*
mceTextReader
Wrapper around an libxml2 xmlTextReaderRead function.
<http://xmlsoft.org/html/libxml-xmlreader.html#xmlTextReaderRead>

int
int mceTextReaderNext
(mceTextReader\_t \*mceTextReader)
mceTextReaderNext
mceTextReader\_t
\*
mceTextReader
Wrapper around a libxml2 xmlTextReaderNext function.
<http://xmlsoft.org/html/libxml-xmlreader.html#xmlTextReaderNext>

int
int mceTextReaderDump
(mceTextReader\_t \*mceTextReader, xmlTextWriter \*writer, pbool\_t
fragment)
mceTextReaderDump
mceTextReader\_t
\*
mceTextReader
xmlTextWriter \*
writer
pbool\_t
fragment
Reads all events `mceTextReader` and pipes them to .






int
int mceTextReaderUnderstandsNamespace
(mceTextReader\_t \*mceTextReader, const xmlChar \*ns)
mceTextReaderUnderstandsNamespace
mceTextReader\_t
\*
mceTextReader
const xmlChar \*
ns
Registers an MCE namespace. mceTextReaderDump()

pbool\_t
pbool\_t mceTextReaderDisableMCE
(mceTextReader\_t \*mceTextReader, pbool\_t flag)
mceTextReaderDisableMCE
mceTextReader\_t
\*
mceTextReader
pbool\_t
flag
Disable MCE processing. Returns old value.
