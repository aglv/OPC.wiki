textwriter.h
mce/config.h
libxml/xmlwriter.h
mce/helper.h
opc/xmlwriter.h
opc/properties.c
mce/textwriter.c
libxml/xmlwriter.h
assert.h
mce/helper.h
libxml/xmlstring.h
plib/plib.h
mce/textwriter.h
mce/config.h
stdio.h
opc/xmlwriter.h
opc/internal.h
opc/xmlreader.h
mce/textwriter.h
opc/opc.h
mce/textreader.h
MCE\_DEFAULT
0x0
Default flags for an MCE namespace declaration.

MCE\_IGNORABLE
0x1
Flags MCE namespace declaration "ignorable".

MCE\_MUSTUNDERSTAND
0x2
Flags MCE namespace declaration "must understand".

struct
MCE\_TEXTWRITER\_STRUCT
typedef struct MCE\_TEXTWRITER\_STRUCT mceTextWriter
mceTextWriter
The MCE text writer context.

mceTextWriter
\*
mceTextWriter\* mceTextWriterCreateIO
(xmlOutputWriteCallback iowrite, xmlOutputCloseCallback ioclose, void
\*ioctx, xmlCharEncodingHandlerPtr encoder)
mceTextWriterCreateIO
xmlOutputWriteCallback
iowrite
xmlOutputCloseCallback
ioclose
void \*
ioctx
xmlCharEncodingHandlerPtr
encoder
Create a new MCE text writer.
<http://xmlsoft.org/html/libxml-xmlIO.html#xmlOutputBufferCreateIO>
<http://xmlsoft.org/html/libxml-xmlwriter.html#xmlNewTextWriter>

mceTextWriter
\*
mceTextWriter\* mceNewTextWriterFile
(FILE \*file)
mceNewTextWriterFile
FILE \*
file
Helper which create a new MCE text writer for a FILE handle.

int
int mceTextWriterFree
(mceTextWriter \*w)
mceTextWriterFree
mceTextWriter
\*
w
Free all resources for .

int
int mceTextWriterStartDocument
(mceTextWriter \*w)
mceTextWriterStartDocument
mceTextWriter
\*
w
<http://xmlsoft.org/html/libxml-xmlwriter.html#xmlTextWriterStartDocument>

int
int mceTextWriterEndDocument
(mceTextWriter \*w)
mceTextWriterEndDocument
mceTextWriter
\*
w
<http://xmlsoft.org/html/libxml-xmlwriter.html#xmlTextWriterEndDocument>

int
int mceTextWriterStartElement
(mceTextWriter \*w, const xmlChar \*ns, const xmlChar \*ln)
mceTextWriterStartElement
mceTextWriter
\*
w
const xmlChar \*
ns
const xmlChar \*
ln
Start a new XML element. If ns==NULL then there is no namespace and
""==ns means the default namespace.
<http://xmlsoft.org/html/libxml-xmlwriter.html#xmlTextWriterStartElement>
<http://xmlsoft.org/html/libxml-xmlwriter.html#xmlTextWriterStartElementNS>

int
int mceTextWriterEndElement
(mceTextWriter \*w, const xmlChar \*ns, const xmlChar \*ln)
mceTextWriterEndElement
mceTextWriter
\*
w
const xmlChar \*
ns
const xmlChar \*
ln
<http://xmlsoft.org/html/libxml-xmlwriter.html#xmlTextWriterEndElement>

int
int mceTextWriterWriteString
(mceTextWriter \*w, const xmlChar \*content)
mceTextWriterWriteString
mceTextWriter
\*
w
const xmlChar \*
content
<http://xmlsoft.org/html/libxml-xmlwriter.html#xmlTextWriterWriteString>

const xmlChar \*
const xmlChar\* mceTextWriterRegisterNamespace
(mceTextWriter \*w, const xmlChar \*ns, const xmlChar \*prefix, int
flags)
mceTextWriterRegisterNamespace
mceTextWriter
\*
w
const xmlChar \*
ns
const xmlChar \*
prefix
int
flags
Register a namespace. Must be called before mceTextWriterStartElement.
MCE\_DEFAULT MCE\_IGNORABLE MCE\_MUSTUNDERSTAND

int
int mceTextWriterProcessContent
(mceTextWriter \*w, const xmlChar \*ns, const xmlChar \*ln)
mceTextWriterProcessContent
mceTextWriter
\*
w
const xmlChar \*
ns
const xmlChar \*
ln
Register qname (ns, ln) as a "process content" element wrt. MCE. Must be
called before mceTextWriterStartElement.

int
int mceTextWriterAttributeF
(mceTextWriter \*w, const xmlChar \*ns, const xmlChar \*ln, const char
\*value,...)
mceTextWriterAttributeF
mceTextWriter
\*
w
const xmlChar \*
ns
const xmlChar \*
ln
const char \*
value
...
Writes a formatted attribute.
<http://xmlsoft.org/html/libxml-xmlwriter.html#xmlTextWriterWriteFormatAttribute>

int
int mceTextWriterStartAlternateContent
(mceTextWriter \*w)
mceTextWriterStartAlternateContent
mceTextWriter
\*
w
Starts an MCE alternate content section.

int
int mceTextWriterEndAlternateContent
(mceTextWriter \*w)
mceTextWriterEndAlternateContent
mceTextWriter
\*
w
Ends an MCE alternate content section.

int
int mceTextWriterStartChoice
(mceTextWriter \*w, const xmlChar \*ns)
mceTextWriterStartChoice
mceTextWriter
\*
w
const xmlChar \*
ns
Start an MCE choice.

int
int mceTextWriterEndChoice
(mceTextWriter \*w)
mceTextWriterEndChoice
mceTextWriter
\*
w
Ends an MCE choice.

int
int mceTextWriterStartFallback
(mceTextWriter \*w)
mceTextWriterStartFallback
mceTextWriter
\*
w
Start an MCE fallback.

int
int mceTextWriterEndFallback
(mceTextWriter \*w)
mceTextWriterEndFallback
mceTextWriter
\*
w
Ends an MCE fallback.

xmlTextWriterPtr
xmlTextWriterPtr mceTextWriterIntern
(mceTextWriter \*w)
mceTextWriterIntern
mceTextWriter
\*
w
Returns the underlying xmlTextWriter.

xmlTextWriterPtr
xmlTextWriterPtr xmlNewTextWriterFile
(FILE \*file)
xmlNewTextWriterFile
FILE \*
file
Helper which create a new xmlTextWriterPtr for a FILE handle.
