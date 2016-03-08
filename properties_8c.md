properties.c
opc/properties.h
libxml/xmlmemory.h
opc/xmlreader.h
mce/textreader.h
mce/textwriter.h
libxml/xmlwriter.h
assert.h
mce/helper.h
opc/properties.c
opc/properties.h
libxml/xmlstring.h
opc/xmlwriter.h
opc/zip.h
opc/inputstream.h
libxml/xmlmemory.h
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
const char
const char cp\_ns[]
[]
cp\_ns
="http://schemas.openxmlformats.org/package/2006/metadata/core-properties"
const char
const char dc\_ns[]
[]
dc\_ns
="http://purl.org/dc/elements/1.1/"
const char
const char dcterms\_ns[]
[]
dcterms\_ns
="http://purl.org/dc/terms/"
const char
const char xml\_ns[]
[]
xml\_ns
="http://www.w3.org/XML/1998/namespace"
const char
const char xsi\_ns[]
[]
xsi\_ns
="http://www.w3.org/2001/XMLSchema-instance"
opc\_error\_t
opc\_error\_t opcCorePropertiesInit
(opcProperties\_t \*cp)
opcCorePropertiesInit
opcProperties\_t
\*
cp
Initialize the core properties `cp`. opcCorePropertiesSetString

void
static void opcDCSimpleTypeFree
(opcDCSimpleType\_t \*v)
opcDCSimpleTypeFree
opcDCSimpleType\_t
\*
v
opc\_error\_t
opc\_error\_t opcCorePropertiesCleanup
(opcProperties\_t \*cp)
opcCorePropertiesCleanup
opcProperties\_t
\*
cp
Cleanup the core properties `cp`, i.e. release all resources.
opcCorePropertiesSetString

opc\_error\_t
opc\_error\_t opcCorePropertiesSetString
(xmlChar \*\*prop, const xmlChar \*str)
opcCorePropertiesSetString
xmlChar \*\*
prop
const xmlChar \*
str
Update a string in the core properties the right way.




opc\_error\_t
opc\_error\_t opcCorePropertiesSetStringLang
(opcDCSimpleType\_t \*prop, const xmlChar \*str, const xmlChar \*lang)
opcCorePropertiesSetStringLang
opcDCSimpleType\_t
\*
prop
const xmlChar \*
str
const xmlChar \*
lang
Update a core properties the right way. opcCorePropertiesSetString

void
static void \_opcCorePropertiesAddKeywords
(opcProperties\_t \*cp, const xmlChar \*keywords, const xmlChar \*lang)
\_opcCorePropertiesAddKeywords
opcProperties\_t
\*
cp
const xmlChar \*
keywords
const xmlChar \*
lang
void
static void \_opcCorePropertiesReadString
(mceTextReader\_t \*r, xmlChar \*\*v)
\_opcCorePropertiesReadString
mceTextReader\_t
\*
r
xmlChar \*\*
v
void
static void \_opcCorePropertiesReadSimpleType
(mceTextReader\_t \*r, opcDCSimpleType\_t \*v)
\_opcCorePropertiesReadSimpleType
mceTextReader\_t
\*
r
opcDCSimpleType\_t
\*
v
opc\_error\_t
opc\_error\_t opcCorePropertiesRead
(opcProperties\_t \*cp, opcContainer \*c)
opcCorePropertiesRead
opcProperties\_t
\*
cp
opcContainer
\*
c
Rease the core properties `cp` from the container ``.

void
static void \_opcCorePropertiesWriteString
(mceTextWriter \*w, const xmlChar \*ns, const xmlChar \*name, const
xmlChar \*value, const xmlChar \*type)
\_opcCorePropertiesWriteString
mceTextWriter
\*
w
const xmlChar \*
ns
const xmlChar \*
name
const xmlChar \*
value
const xmlChar \*
type
void
static void \_opcCorePropertiesWriteSimpleType
(mceTextWriter \*w, const xmlChar \*ns, const xmlChar \*name, const
opcDCSimpleType\_t \*value)
\_opcCorePropertiesWriteSimpleType
mceTextWriter
\*
w
const xmlChar \*
ns
const xmlChar \*
name
const
opcDCSimpleType\_t
\*
value
opc\_error\_t
opc\_error\_t opcCorePropertiesWrite
(opcProperties\_t \*cp, opcContainer \*c)
opcCorePropertiesWrite
opcProperties\_t
\*
cp
opcContainer
\*
c
Write/Update the core properties `cp` in the container ``.
