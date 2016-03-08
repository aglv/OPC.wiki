container.h
opc/config.h
opc/file.h
opc/opc.h
opc/zip.h
opc/properties.h
opc/internal.h
assert.h
libxml/xmlstring.h
plib/plib.h
opc/container.h
opc/config.h
opc/file.h
opc/properties.h
opc/zip.h
opc/internal.h
opc/container.h
opc/xmlreader.h
opc/opc.h
mce/textreader.h
opcContainerOpenMode
OPC\_OPEN\_READ\_ONLY
=0
Opens the OPC container denoted by *fileName* in READ-ONLY mode. The
*destName* parameter must be *NULL*.

OPC\_OPEN\_WRITE\_ONLY
=1
Opens the OPC container denoted by *fileName* in WRITE-ONLY mode. The
*destName* parameter must be *NULL*.

OPC\_OPEN\_READ\_WRITE
=2
Opens the OPC container denoted by *fileName* in READ/WRITE mode. The
*destName* parameter must be *NULL*.

OPC\_OPEN\_TEMPLATE
=3
This mode will open the container denoted by *fileName* in READ-ONLY
mode and the container denoted by *destName* in write-only mode. Any
modifications will be written to the container denoted by *destName* and
the unmodified streams from *fileName* will be written to *destName* on
closing. Currently not implemented.

OPC\_OPEN\_TRANSITION
=4
Like the OPC\_OPEN\_TEMPLATE mode, but the *destName* will be renamed to
the *fileName* on closing. If *destName* is *NULL*, then the name of the
temporary file will be generated automatically. Currently not
implemented.

Modes for opcContainerOpen(); opcContainerOpen

opcContainerCloseMode
OPC\_CLOSE\_NOW
= 0
Close the OPC container without any further postprocessing.

OPC\_CLOSE\_TRIM
= 1
Close the OPC container and trim the file by removing unused fragments
like e.g. deleted parts.

OPC\_CLOSE\_DEFRAG
= 2
Close the OPC container like in *OPC\_CLOSE\_TRIM* mode, but
additionally remove any "interleaved" parts by reordering them.
Currently not implemented. Same semantic as OPC\_CLOSE\_TRIM.

Modes for opcContainerClose. opcContainerClose.

struct
OPC\_CONTAINER\_STRUCT
typedef struct OPC\_CONTAINER\_STRUCT opcContainer
opcContainer
Handle to an OPC container created by opcContainerOpen.
opcContainerOpen.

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

void \*
void\* opcContainerGetUserContext
(opcContainer \*c)
opcContainerGetUserContext
opcContainer
\*
c
Returns the unmodified user context passed to opcContainerOpen.
opcContainerOpen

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

int
int opcContainerFlatExport
(opcContainer \*c, const xmlChar \*fileName)
opcContainerFlatExport
opcContainer
\*
c
const xmlChar \*
fileName
Exports the OPC container to "Flat OPC"
(<http://blogs.msdn.com/b/ericwhite/archive/2008/09/29/the-flat-opc-format.aspx>).
The flat versions of an OPC file are very important when dealing with
e.g XSL(T)-based or Javascript-based transformations.
opcContainerFlatImport. TodoImplementation needed.

int
int opcContainerFlatImport
(opcContainer \*c, const xmlChar \*fileName)
opcContainerFlatImport
opcContainer
\*
c
const xmlChar \*
fileName
Imports the flat version of an OPC container. opcContainerFlatExport.
TodoImplementation needed.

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

The container.h module has the fundamental methods for dealing with
ZIP-based OPC container.

OPC container can be opened in READ-ONLY mode, WRITE-ONLY mode,
READ/WRITE mode, TEMPLATE mode and TRANSITION mode. The most notable
mode is the READ/WRITE mode, which gives you concurrent stream-based
READ and WRITE access to a single ZIP-based OPC container. This is
achieved without the use of temporary files by taking advantage of the
OPC specific “interleave” mode.
<http://standards.iso.org/ittf/PubliclyAvailableStandards/c051459_ISOIEC_29500-2_2008(E).zip>
The TEMPLATE mode allows very fast customized "cloning" of ZIP-based OPC
container by using "RAW access" to the ZIP streams. The TRANSITION mode
is a special version of the TEMPLATE mode, which allows transition-based
READ/WRITE access to the ZIP-based OPC container using a temporary file.
