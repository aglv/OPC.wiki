container.c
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
opc/container.c
opc/container.h
opc/config.h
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
ensureGap
array\_
items\_
i
{\\ for (
opc\_uint32\_t
k=items\_;k\>i;k--) { \\ (array\_)[k]=(array\_)[k-1];\\ }\\
(items\_)++;\\
OPC\_ASSERT
(i\>=0 && i\<(items\_));\\
opc\_bzero\_mem
(&(array\_)[i], sizeof((array\_)[i]));\\ }
deleteItem
array\_
items\_
i
{\\ for(
opc\_uint32\_t
k=i+1;k\<items\_;k++) {\\ array\_[k-1]=array\_[k];\\ }\\ items\_--;\\ }
OPC\_MAX\_UINT16
65535
const xmlChar
const xmlChar OPC\_SEGMENT\_CONTENTTYPES[]
[]
OPC\_SEGMENT\_CONTENTTYPES
={'[', 'C', 'o', 'n', 't', 'e', 'n', 't', '\_', 'T', 'y', 'p', 'e', 's',
']', '.', 'x', 'm', 'l', 0}
const xmlChar
const xmlChar OPC\_SEGMENT\_ROOTRELS[]
[]
OPC\_SEGMENT\_ROOTRELS
={0}
void \*
static void\* ensureItem
(void \*\*array\_, puint32\_t items, puint32\_t item\_size)
ensureItem
void \*\*
array\_
puint32\_t
items
puint32\_t
item\_size
opcContainerPart
\*
static opcContainerPart\* ensurePart
(opcContainer \*container)
ensurePart
opcContainer
\*
container
opcContainerRelPrefix
\*
static opcContainerRelPrefix\* ensureRelPrefix
(opcContainer \*container)
ensureRelPrefix
opcContainer
\*
container
opcContainerType
\*
static opcContainerType\* ensureType
(opcContainer \*container)
ensureType
opcContainer
\*
container
opcContainerExtension
\*
static opcContainerExtension\* ensureExtension
(opcContainer \*container)
ensureExtension
opcContainer
\*
container
opcContainerRelationType
\*
static opcContainerRelationType\* ensureRelationType
(opcContainer \*container)
ensureRelationType
opcContainer
\*
container
opcContainerExternalRelation
\*
static opcContainerExternalRelation\* ensureExternalRelation
(opcContainer \*container)
ensureExternalRelation
opcContainer
\*
container
opc\_bool\_t
static opc\_bool\_t findItem
(void \*array\_, opc\_uint32\_t items, const void \*key1, opc\_uint32\_t
key2, int(\*cmp\_fct)(const void \*key1, opc\_uint32\_t key2, const void
\*array\_, opc\_uint32\_t item), opc\_uint32\_t \*pos)
findItem
void \*
array\_
opc\_uint32\_t
items
const void \*
key1
opc\_uint32\_t
key2
int(\*)(const void \*key1,
opc\_uint32\_t
key2, const void \*array\_,
opc\_uint32\_t
item)
cmp\_fct
opc\_uint32\_t
\*
pos
int
static int part\_cmp\_fct
(const void \*key, opc\_uint32\_t v, const void \*array\_,
opc\_uint32\_t item)
part\_cmp\_fct
const void \*
key
opc\_uint32\_t
v
const void \*
array\_
opc\_uint32\_t
item
opcContainerPart
\*
opcContainerPart\* opcContainerInsertPart
(opcContainer \*container, const xmlChar \*name, opc\_bool\_t insert)
opcContainerInsertPart
opcContainer
\*
container
const xmlChar \*
name
opc\_bool\_t
insert
opc\_error\_t
static opc\_error\_t opcContainerDeleteAllRelationsToPart
(opcContainer \*container, opcPart part, opcContainerRelation
\*\*relation\_array, opc\_uint32\_t \*relation\_items)
opcContainerDeleteAllRelationsToPart
opcContainer
\*
container
opcPart
part
opcContainerRelation
\*\*
relation\_array
opc\_uint32\_t
\*
relation\_items
opc\_error\_t
opc\_error\_t opcContainerDeletePart
(opcContainer \*container, const xmlChar \*name)
opcContainerDeletePart
opcContainer
\*
container
const xmlChar \*
name
opc\_uint32\_t
static opc\_uint32\_t insertRelPrefix
(opcContainer \*container, const xmlChar \*relPrefix)
insertRelPrefix
opcContainer
\*
container
const xmlChar \*
relPrefix
opc\_uint32\_t
static opc\_uint32\_t findRelPrefix
(opcContainer \*container, const xmlChar \*relPrefix, opc\_uint32\_t
relPrefixLen)
findRelPrefix
opcContainer
\*
container
const xmlChar \*
relPrefix
opc\_uint32\_t
relPrefixLen
opc\_uint32\_t
static opc\_uint32\_t splitRelPrefix
(opcContainer \*container, const xmlChar \*rel, opc\_uint32\_t
\*counter)
splitRelPrefix
opcContainer
\*
container
const xmlChar \*
rel
opc\_uint32\_t
\*
counter
opc\_uint32\_t
static opc\_uint32\_t assembleRelId
(opc\_uint32\_t prefix, opc\_uint16\_t relCounter)
assembleRelId
opc\_uint32\_t
prefix
opc\_uint16\_t
relCounter
opc\_uint32\_t
static opc\_uint32\_t createRelId
(opcContainer \*container, const xmlChar \*relPrefix, opc\_uint16\_t
relCounter)
createRelId
opcContainer
\*
container
const xmlChar \*
relPrefix
opc\_uint16\_t
relCounter
int
static int type\_cmp\_fct
(const void \*key, opc\_uint32\_t v, const void \*array\_,
opc\_uint32\_t item)
type\_cmp\_fct
const void \*
key
opc\_uint32\_t
v
const void \*
array\_
opc\_uint32\_t
item
opcContainerType
\*
opcContainerType\* insertType
(opcContainer \*container, const xmlChar \*type, opc\_bool\_t insert)
insertType
opcContainer
\*
container
const xmlChar \*
type
opc\_bool\_t
insert
int
static int extension\_cmp\_fct
(const void \*key, opc\_uint32\_t v, const void \*array\_,
opc\_uint32\_t item)
extension\_cmp\_fct
const void \*
key
opc\_uint32\_t
v
const void \*
array\_
opc\_uint32\_t
item
opcContainerExtension
\*
opcContainerExtension\* opcContainerInsertExtension
(opcContainer \*container, const xmlChar \*extension, opc\_bool\_t
insert)
opcContainerInsertExtension
opcContainer
\*
container
const xmlChar \*
extension
opc\_bool\_t
insert
int
static int relationtype\_cmp\_fct
(const void \*key, opc\_uint32\_t v, const void \*array\_,
opc\_uint32\_t item)
relationtype\_cmp\_fct
const void \*
key
opc\_uint32\_t
v
const void \*
array\_
opc\_uint32\_t
item
opcContainerRelationType
\*
opcContainerRelationType\* opcContainerInsertRelationType
(opcContainer \*container, const xmlChar \*type, opc\_bool\_t insert)
opcContainerInsertRelationType
opcContainer
\*
container
const xmlChar \*
type
opc\_bool\_t
insert
int
static int externalrelation\_cmp\_fct
(const void \*key, opc\_uint32\_t v, const void \*array\_,
opc\_uint32\_t item)
externalrelation\_cmp\_fct
const void \*
key
opc\_uint32\_t
v
const void \*
array\_
opc\_uint32\_t
item
opcContainerExternalRelation
\*
opcContainerExternalRelation\* insertExternalRelation
(opcContainer \*container, const xmlChar \*target, opc\_bool\_t insert)
insertExternalRelation
opcContainer
\*
container
const xmlChar \*
target
opc\_bool\_t
insert
int
static int relation\_cmp\_fct
(const void \*key, opc\_uint32\_t v, const void \*array\_,
opc\_uint32\_t item)
relation\_cmp\_fct
const void \*
key
opc\_uint32\_t
v
const void \*
array\_
opc\_uint32\_t
item
opcContainerRelation
\*
opcContainerRelation\* opcContainerInsertRelation
(opcContainerRelation \*\*relation\_array, opc\_uint32\_t
\*relation\_items, opc\_uint32\_t relation\_id, xmlChar
\*relation\_type, opc\_uint32\_t target\_mode, xmlChar \*target\_ptr)
opcContainerInsertRelation
opcContainerRelation
\*\*
relation\_array
opc\_uint32\_t
\*
relation\_items
opc\_uint32\_t
relation\_id
xmlChar \*
relation\_type
opc\_uint32\_t
target\_mode
xmlChar \*
target\_ptr
opcContainerRelation
\*
opcContainerRelation\* opcContainerFindRelation
(opcContainer \*container, opcContainerRelation \*relation\_array,
opc\_uint32\_t relation\_items, opcRelation relation)
opcContainerFindRelation
opcContainer
\*
container
opcContainerRelation
\*
relation\_array
opc\_uint32\_t
relation\_items
opcRelation
relation
opc\_error\_t
opc\_error\_t opcContainerDeleteRelation
(opcContainer \*container, opcContainerRelation \*\*relation\_array,
opc\_uint32\_t \*relation\_items, opcRelation relation)
opcContainerDeleteRelation
opcContainer
\*
container
opcContainerRelation
\*\*
relation\_array
opc\_uint32\_t
\*
relation\_items
opcRelation
relation
opcContainerRelation
\*
opcContainerRelation\* opcContainerFindRelationById
(opcContainer \*container, opcContainerRelation \*relation\_array,
opc\_uint32\_t relation\_items, const xmlChar \*relation\_id)
opcContainerFindRelationById
opcContainer
\*
container
opcContainerRelation
\*
relation\_array
opc\_uint32\_t
relation\_items
const xmlChar \*
relation\_id
void
static void opc\_container\_normalize\_part\_to\_helper\_buffer
(xmlChar \*buf, int buf\_len, const xmlChar \*base, const xmlChar
\*name)
opc\_container\_normalize\_part\_to\_helper\_buffer
xmlChar \*
buf
int
buf\_len
const xmlChar \*
base
const xmlChar \*
name
void
static void opcConstainerParseRels
(opcContainer \*c, const xmlChar \*partName, opcContainerRelation
\*\*relation\_array, opc\_uint32\_t \*relation\_items)
opcConstainerParseRels
opcContainer
\*
c
const xmlChar \*
partName
opcContainerRelation
\*\*
relation\_array
opc\_uint32\_t
\*
relation\_items
opc\_error\_t
static opc\_error\_t opcContainerFree
(opcContainer \*c)
opcContainerFree
opcContainer
\*
c
void
static void opcContainerDumpString
(FILE \*out, const xmlChar \*str, opc\_uint32\_t max\_len, opc\_bool\_t
new\_line)
opcContainerDumpString
FILE \*
out
const xmlChar \*
str
opc\_uint32\_t
max\_len
opc\_bool\_t
new\_line
void
static void opcContainerDumpLine
(FILE \*out, const xmlChar line\_char, opc\_uint32\_t max\_len,
opc\_bool\_t new\_line)
opcContainerDumpLine
FILE \*
out
const xmlChar
line\_char
opc\_uint32\_t
max\_len
opc\_bool\_t
new\_line
void
static void opcContainerRelCalcMax
(opcContainer \*c, const xmlChar \*part\_name, opcContainerRelation
\*relation\_array, opc\_uint32\_t relation\_items, opc\_uint32\_t
\*max\_rel\_src, opc\_uint32\_t \*max\_rel\_id, opc\_uint32\_t
\*max\_rel\_dest, opc\_uint32\_t \*max\_rel\_type)
opcContainerRelCalcMax
opcContainer
\*
c
const xmlChar \*
part\_name
opcContainerRelation
\*
relation\_array
opc\_uint32\_t
relation\_items
opc\_uint32\_t
\*
max\_rel\_src
opc\_uint32\_t
\*
max\_rel\_id
opc\_uint32\_t
\*
max\_rel\_dest
opc\_uint32\_t
\*
max\_rel\_type
void
static void opcContainerRelDump
(opcContainer \*c, FILE \*out, const xmlChar \*part\_name,
opcContainerRelation \*relation\_array, opc\_uint32\_t relation\_items,
opc\_uint32\_t max\_rel\_src, opc\_uint32\_t max\_rel\_id,
opc\_uint32\_t max\_rel\_dest, opc\_uint32\_t max\_rel\_type)
opcContainerRelDump
opcContainer
\*
c
FILE \*
out
const xmlChar \*
part\_name
opcContainerRelation
\*
relation\_array
opc\_uint32\_t
relation\_items
opc\_uint32\_t
max\_rel\_src
opc\_uint32\_t
max\_rel\_id
opc\_uint32\_t
max\_rel\_dest
opc\_uint32\_t
max\_rel\_type
opc\_error\_t
opc\_error\_t opcContainerDump
(opcContainer \*c, FILE \*out)
opcContainerDump
opcContainer
\*
c
FILE \*
out
List all types, relations and parts of the container *c* to *out*. /\*
DumpallinformationaboutanOPCcontainer. Ussage: opc\_dumpFILENAME Sample:
opc\_dumpOOXMLI1.docx \*/ \#include\<opc/opc.h\> \#include\<stdio.h\>
\#include\<time.h\> \#ifdefWIN32 \#include\<crtdbg.h\> \#endif
intmain(intargc,constchar\*argv[]) { \#ifdefWIN32
\_CrtSetDbgFlag(\_CRTDBG\_ALLOC\_MEM\_DF|\_CRTDBG\_LEAK\_CHECK\_DF);
\#endif time\_tstart\_time=time(NULL);
opc\_error\_terr=OPC\_ERROR\_NONE;
if(OPC\_ERROR\_NONE==opcInitLibrary()){ if(2==argc){
opcContainer\*c=NULL;
if(NULL!=(c=opcContainerOpen(\_X(argv[1]),OPC\_OPEN\_READ\_ONLY,NULL,NULL))){
opcContainerDump(c,stdout); opcContainerClose(c,OPC\_CLOSE\_NOW); }else{
printf("ERROR:\\"%s\\"couldnotbeopened.\\n",argv[1]);
err=OPC\_ERROR\_STREAM; } } opcFreeLibrary(); }elseif(2==argc){
printf("ERROR:initializationoflibopcfailed.\\n");
err=OPC\_ERROR\_STREAM; }else{ printf("opc\_dumpFILENAME.\\n\\n");
printf("Sample:opc\_dumptest.docx\\n"); } time\_tend\_time=time(NULL);
fprintf(stderr,"time%.2lfsec\\n",difftime(end\_time,start\_time));
\#ifdefWIN32 OPC\_ASSERT(!\_CrtDumpMemoryLeaks()); \#endif
return(OPC\_ERROR\_NONE==err?0:3); }

opc\_error\_t
static opc\_error\_t opcContainerZipLoaderLoadSegment
(void \*iocontext, void \*userctx, opcZipSegmentInfo\_t \*info,
opcZipLoaderOpenCallback \*open, opcZipLoaderReadCallback \*read,
opcZipLoaderCloseCallback \*close, opcZipLoaderSkipCallback \*skip)
opcContainerZipLoaderLoadSegment
void \*
iocontext
void \*
userctx
opcZipSegmentInfo\_t
\*
info
opcZipLoaderOpenCallback
\*
open
opcZipLoaderReadCallback
\*
read
opcZipLoaderCloseCallback
\*
close
opcZipLoaderSkipCallback
\*
skip
void
static void opcContainerGetOutputPartSegment
(opcContainer \*container, const xmlChar \*name, opc\_bool\_t
rels\_segment, opc\_uint32\_t \*\*first\_segment\_ref, opc\_uint32\_t
\*\*last\_segment\_ref)
opcContainerGetOutputPartSegment
opcContainer
\*
container
const xmlChar \*
name
opc\_bool\_t
rels\_segment
opc\_uint32\_t
\*\*
first\_segment\_ref
opc\_uint32\_t
\*\*
last\_segment\_ref
opcContainerInputStream
\*
opcContainerInputStream\* opcContainerOpenInputStreamEx
(opcContainer \*container, const xmlChar \*name, opc\_bool\_t
rels\_segment)
opcContainerOpenInputStreamEx
opcContainer
\*
container
const xmlChar \*
name
opc\_bool\_t
rels\_segment
opcContainerInputStream
\*
opcContainerInputStream\* opcContainerOpenInputStream
(opcContainer \*container, const xmlChar \*name)
opcContainerOpenInputStream
opcContainer
\*
container
const xmlChar \*
name
Opens the part `name` of the `container` for reading.

opc\_uint32\_t
opc\_uint32\_t opcContainerReadInputStream
(opcContainerInputStream \*stream, opc\_uint8\_t \*buffer,
opc\_uint32\_t buffer\_len)
opcContainerReadInputStream
opcContainerInputStream
\*
stream
opc\_uint8\_t
\*
buffer
opc\_uint32\_t
buffer\_len
Reads maximal `buffer_len` bytes from the input `stream` to `buffer`.
The number of byes read or "0" in case of an error or end-of-stream.

opc\_error\_t
opc\_error\_t opcContainerCloseInputStream
(opcContainerInputStream \*stream)
opcContainerCloseInputStream
opcContainerInputStream
\*
stream
Closes the input stream and releases all system resources.

opcCompressionOption\_t
opcCompressionOption\_t opcContainerGetInputStreamCompressionOption
(opcContainerInputStream \*stream)
opcContainerGetInputStreamCompressionOption
opcContainerInputStream
\*
stream
Returns the type of compression used for the stream.

opcContainerOutputStream
\*
opcContainerOutputStream\* opcContainerCreateOutputStreamEx
(opcContainer \*container, const xmlChar \*name, opc\_bool\_t
rels\_segment, opcCompressionOption\_t compression\_option)
opcContainerCreateOutputStreamEx
opcContainer
\*
container
const xmlChar \*
name
opc\_bool\_t
rels\_segment
opcCompressionOption\_t
compression\_option
opcContainerOutputStream
\*
opcContainerOutputStream\* opcContainerCreateOutputStream
(opcContainer \*container, const xmlChar \*name, opcCompressionOption\_t
compression\_option)
opcContainerCreateOutputStream
opcContainer
\*
container
const xmlChar \*
name
opcCompressionOption\_t
compression\_option
Open the part `name` or writing in `container` with compression
`compression_option`. Make sure the part exists! opcPartCreate.

opc\_uint32\_t
opc\_uint32\_t opcContainerWriteOutputStream
(opcContainerOutputStream \*stream, const opc\_uint8\_t \*buffer,
opc\_uint32\_t buffer\_len)
opcContainerWriteOutputStream
opcContainerOutputStream
\*
stream
const
opc\_uint8\_t
\*
buffer
opc\_uint32\_t
buffer\_len
Write `buffer_len` bytes from `buffer` to `stream`. Returns the number
of bytes written.

opc\_error\_t
opc\_error\_t opcContainerCloseOutputStream
(opcContainerOutputStream \*stream)
opcContainerCloseOutputStream
opcContainerOutputStream
\*
stream
Close the `stream` and free all associated resources.

opc\_error\_t
static opc\_error\_t opcContainerInit
(opcContainer \*c, opcContainerOpenMode mode, void \*userContext)
opcContainerInit
opcContainer
\*
c
opcContainerOpenMode
mode
void \*
userContext
opcContainer
\*
static opcContainer\* opcContainerLoadFromZip
(opcContainer \*c)
opcContainerLoadFromZip
opcContainer
\*
c
opc\_uint32\_t
static opc\_uint32\_t opcContainerGenerateFileFlags
(opcContainerOpenMode mode)
opcContainerGenerateFileFlags
opcContainerOpenMode
mode
opcContainer
\*
opcContainer\* opcContainerOpen
(const xmlChar \*fileName, opcContainerOpenMode mode, void
\*userContext, const xmlChar \*destName)
opcContainerOpen
const xmlChar \*
fileName
opcContainerOpenMode
mode
void \*
userContext
const xmlChar \*
destName
Opens a ZIP-based OPC container. fileName. For more details see
opcContainerOpenMode. mode. For more details see opcContainerOpenMode.
userContext. Will not be modified by libopc. Can be used to e.g. store
the "this" pointer for C++ bindings. destName. For more details see
opcContainerOpenMode. *NULL* if failed. opcContainerOpenMode
opcContainerDump

opcContainer
\*
opcContainer\* opcContainerOpenMem
(const opc\_uint8\_t \*data, opc\_uint32\_t data\_len,
opcContainerOpenMode mode, void \*userContext)
opcContainerOpenMem
const
opc\_uint8\_t
\*
data
opc\_uint32\_t
data\_len
opcContainerOpenMode
mode
void \*
userContext
Opens a ZIP-based OPC container from memory. data. data\_len.
userContext. Will not be modified by libopc. Can be used to e.g. store
the "this" pointer for C++ bindings. mode. For more details see
opcContainerOpenMode. *NULL* if failed.

opcContainer
\*
opcContainer\* opcContainerOpenIO
(opcFileReadCallback \*ioread, opcFileWriteCallback \*iowrite,
opcFileCloseCallback \*ioclose, opcFileSeekCallback \*ioseek,
opcFileTrimCallback \*iotrim, opcFileFlushCallback \*ioflush, void
\*iocontext, pofs\_t file\_size, opcContainerOpenMode mode, void
\*userContext)
opcContainerOpenIO
opcFileReadCallback
\*
ioread
opcFileWriteCallback
\*
iowrite
opcFileCloseCallback
\*
ioclose
opcFileSeekCallback
\*
ioseek
opcFileTrimCallback
\*
iotrim
opcFileFlushCallback
\*
ioflush
void \*
iocontext
pofs\_t
file\_size
opcContainerOpenMode
mode
void \*
userContext
Opens a ZIP-based OPC container from memory. ioread. iowrite. ioclose.
ioseek. iotrim. ioflush. iocontext. file\_size. userContext. Will not be
modified by libopc. Can be used to e.g. store the "this" pointer for C++
bindings. mode. For more details see opcContainerOpenMode. *NULL* if
failed.

void
static void opcContainerWriteUtf8Raw
(opcContainerOutputStream \*out, const xmlChar \*str)
opcContainerWriteUtf8Raw
opcContainerOutputStream
\*
out
const xmlChar \*
str
void
static void opcContainerWriteUtf8
(opcContainerOutputStream \*out, const xmlChar \*str)
opcContainerWriteUtf8
opcContainerOutputStream
\*
out
const xmlChar \*
str
void
static void opcContainerWriteContentTypes
(opcContainer \*c)
opcContainerWriteContentTypes
opcContainer
\*
c
void
static void opcHelperCalcRelPath
(xmlChar \*rel\_path, opc\_uint32\_t rel\_path\_max, const xmlChar
\*base, const xmlChar \*path)
opcHelperCalcRelPath
xmlChar \*
rel\_path
opc\_uint32\_t
rel\_path\_max
const xmlChar \*
base
const xmlChar \*
path
void
static void opcContainerWriteRels
(opcContainer \*c, const xmlChar \*part\_name, opcContainerRelation
\*relation\_array, opc\_uint32\_t relation\_items)
opcContainerWriteRels
opcContainer
\*
c
const xmlChar \*
part\_name
opcContainerRelation
\*
relation\_array
opc\_uint32\_t
relation\_items
void
static void opcContainerWriteAllRels
(opcContainer \*c)
opcContainerWriteAllRels
opcContainer
\*
c
opc\_error\_t
opc\_error\_t opcContainerCommit
(opcContainer \*c, opc\_bool\_t trim)
opcContainerCommit
opcContainer
\*
c
opc\_bool\_t
trim
opc\_error\_t
opc\_error\_t opcContainerClose
(opcContainer \*c, opcContainerCloseMode mode)
opcContainerClose
opcContainer
\*
c
opcContainerCloseMode
mode
Close an OPC container. c. opcContainer openered by opcContainerOpen.
mode. For more information see opcContainerCloseMode. Non-zero if
successful. opcContainerOpen opcContainerCloseMode

opc\_bool\_t
opc\_bool\_t opcContainerDeletePartEx
(opcContainer \*container, const xmlChar \*partName, opc\_bool\_t
rels\_segment)
opcContainerDeletePartEx
opcContainer
\*
container
const xmlChar \*
partName
opc\_bool\_t
rels\_segment
const xmlChar \*
const xmlChar\* opcContentTypeFirst
(opcContainer \*container)
opcContentTypeFirst
opcContainer
\*
container
Iterate all types.




const xmlChar \*
const xmlChar\* opcContentTypeNext
(opcContainer \*container, const xmlChar \*type)
opcContentTypeNext
opcContainer
\*
container
const xmlChar \*
type
opcContentTypeNext()

const xmlChar \*
const xmlChar\* opcExtensionFirst
(opcContainer \*container)
opcExtensionFirst
opcContainer
\*
container
Iterate extensions.




const xmlChar \*
const xmlChar\* opcExtensionNext
(opcContainer \*container, const xmlChar \*ext)
opcExtensionNext
opcContainer
\*
container
const xmlChar \*
ext
opcExtensionFirst()

const xmlChar \*
const xmlChar\* opcExtensionGetType
(opcContainer \*container, const xmlChar \*ext)
opcExtensionGetType
opcContainer
\*
container
const xmlChar \*
ext
Get registered type for extension. opcExtensionRegister()

const xmlChar \*
const xmlChar\* opcExtensionRegister
(opcContainer \*container, const xmlChar \*ext, const xmlChar \*type)
opcExtensionRegister
opcContainer
\*
container
const xmlChar \*
ext
const xmlChar \*
type
Register a mime-type and and extension. opcExtensionGetType()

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

int
static int qname\_level\_cmp\_fct
(const void \*key, opc\_uint32\_t v, const void \*array\_,
opc\_uint32\_t item)
qname\_level\_cmp\_fct
const void \*
key
opc\_uint32\_t
v
const void \*
array\_
opc\_uint32\_t
item
opc\_error\_t
opc\_error\_t opcQNameLevelAdd
(opcQNameLevel\_t \*\*list\_array, opc\_uint32\_t \*list\_items,
opcQNameLevel\_t \*item)
opcQNameLevelAdd
opcQNameLevel\_t
\*\*
list\_array
opc\_uint32\_t
\*
list\_items
opcQNameLevel\_t
\*
item
opcQNameLevel\_t
\*
opcQNameLevel\_t\* opcQNameLevelLookup
(opcQNameLevel\_t \*list\_array, opc\_uint32\_t list\_items, const
xmlChar \*ns, const xmlChar \*ln)
opcQNameLevelLookup
opcQNameLevel\_t
\*
list\_array
opc\_uint32\_t
list\_items
const xmlChar \*
ns
const xmlChar \*
ln
opc\_error\_t
opc\_error\_t opcQNameLevelCleanup
(opcQNameLevel\_t \*list\_array, opc\_uint32\_t \*list\_items,
opc\_uint32\_t level, opc\_uint32\_t \*max\_level)
opcQNameLevelCleanup
opcQNameLevel\_t
\*
list\_array
opc\_uint32\_t
\*
list\_items
opc\_uint32\_t
level
opc\_uint32\_t
\*
max\_level
opc\_error\_t
opc\_error\_t opcQNameLevelPush
(opcQNameLevel\_t \*\*list\_array, opc\_uint32\_t \*list\_items,
opcQNameLevel\_t \*item)
opcQNameLevelPush
opcQNameLevel\_t
\*\*
list\_array
opc\_uint32\_t
\*
list\_items
opcQNameLevel\_t
\*
item
opc\_bool\_t
opc\_bool\_t opcQNameLevelPopIfMatch
(opcQNameLevel\_t \*list\_array, opc\_uint32\_t \*list\_items, const
xmlChar \*ns, const xmlChar \*ln, opc\_uint32\_t level)
opcQNameLevelPopIfMatch
opcQNameLevel\_t
\*
list\_array
opc\_uint32\_t
\*
list\_items
const xmlChar \*
ns
const xmlChar \*
ln
opc\_uint32\_t
level
const xmlChar \*
const xmlChar\* opcRelationTypeFirst
(opcContainer \*container)
opcRelationTypeFirst
opcContainer
\*
container
Iterator through all relation types of the container:




const xmlChar \*
const xmlChar\* opcRelationTypeNext
(opcContainer \*container, const xmlChar \*type)
opcRelationTypeNext
opcContainer
\*
container
const xmlChar \*
type
opcRelationTypeFirst()

const xmlChar \*
const xmlChar\* opcExternalTargetFirst
(opcContainer \*container)
opcExternalTargetFirst
opcContainer
\*
container
Iterator through all relation types of the container:




const xmlChar \*
const xmlChar\* opcExternalTargetNext
(opcContainer \*container, const xmlChar \*target)
opcExternalTargetNext
opcContainer
\*
container
const xmlChar \*
target
opcExternalTargetFirst()
