properties.h
opc/config.h
opc/container.h
opc/opc.h
opc/properties.c
assert.h
opc/properties.h
libxml/xmlstring.h
plib/plib.h
opc/container.h
opc/config.h
opc/file.h
opc/properties.h
opc/internal.h
opc/xmlreader.h
opc/opc.h
mce/textreader.h
OPC\_DC\_SIMPLE\_TYPE
OPC\_PROPERTIES\_STRUCT
struct
OPC\_DC\_SIMPLE\_TYPE
typedef struct OPC\_DC\_SIMPLE\_TYPE opcDCSimpleType\_t
opcDCSimpleType\_t
Represents a simple Dublin Core type.

struct
OPC\_PROPERTIES\_STRUCT
typedef struct OPC\_PROPERTIES\_STRUCT opcProperties\_t
opcProperties\_t
Represents the core properties of an OPC container.

opc\_error\_t
opc\_error\_t opcCorePropertiesInit
(opcProperties\_t \*cp)
opcCorePropertiesInit
opcProperties\_t
\*
cp
Initialize the core properties `cp`. opcCorePropertiesSetString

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
