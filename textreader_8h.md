textreader.h
mce/config.h
opc/opc.h
mce/helper.h
libxml/xmlwriter.h
opc/xmlreader.h
opc/internal.h
opc/properties.c
opc/xmlwriter.c
mce/textreader.c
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
MCE\_TEXTREADER
mce\_start\_document
\_reader\_
Helper macro to declare a start/end document block in a declarative way:

mce\_end\_document
\_reader\_
mce\_start\_document.

mce\_start\_choice
\_reader\_
Container for mce\_start\_element and mce\_start\_attribute
declarations. mce\_match\_element mce\_match\_attribute

mce\_end\_choice
\_reader\_
mce\_start\_choice

mce\_skip\_attributes
\_reader\_
Skips the attributes. mce\_match\_element.

mce\_skip\_children
\_reader\_
Skips the attributes. mce\_match\_attribute.

mce\_start\_children
\_reader\_
mce\_start\_element.

mce\_end\_children
\_reader\_
mce\_start\_element.

mce\_match\_element
\_reader\_
ns
ln
Helper macro to match an element. Usefull for calling code in a seperate
function:



















mce\_start\_element
\_reader\_
ns
ln
Helper macro to declare a element block in a declarative way:




















mce\_end\_element
\_reader\_
mce\_start\_element.

mce\_match\_text
\_reader\_
Matches \#TEXT without consuming it.

mce\_start\_text
\_reader\_
mce\_start\_element.

mce\_end\_text
\_reader\_
mce\_start\_element.

mce\_start\_attributes
\_reader\_
mce\_start\_element.

mce\_end\_attributes
\_reader\_
mce\_start\_element.

mce\_match\_attribute
\_reader\_
ns
ln
Helper macro to match an attribute. Usefull for calling code in a
seperate function:



















mce\_start\_attribute
\_reader\_
ns
ln
mce\_start\_element.

mce\_end\_attribute
\_reader\_
mce\_start\_element.

mce\_error\_guard\_start
\_reader\_
Error handling for MCE parsers.






















mce\_error\_guard\_end
\_reader\_
mce\_error\_guard\_start

mce\_error
\_reader\_
guard
err
msg
Signal an error if guard if false.

mce\_errorf
\_reader\_
guard
err
msg
...
Signal an error if guard if false.

mce\_error\_strict
Only issues the error when in "strict mode".

mce\_error\_strictf
mce\_error\_strict

mce\_def
Marker for a MCE defintion.

mce\_ref
r
Marker for a MCE reference.

struct
MCE\_TEXTREADER
typedef struct MCE\_TEXTREADER mceTextReader\_t
mceTextReader\_t
A handle to an MCE-aware libxml2 xmlTextReader.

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
