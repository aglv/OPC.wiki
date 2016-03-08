file.c
opc/file.h
stdio.h
libxml/xmlmemory.h
libxml/globals.h
plib/plib.h
assert.h
libxml/xmlstring.h
libxml/xmlmemory.h
plib/plib.h
opc/config.h
libxml/globals.h
opc/file.c
opc/file.h
stdio.h
\_\_opcZipMemContext
void \*
static void\* opcFileOpen
(const xmlChar \*filename, int flags)
opcFileOpen
const xmlChar \*
filename
int
flags
int
static int opcFileClose
(void \*iocontext)
opcFileClose
void \*
iocontext
int
static int opcFileRead
(void \*iocontext, char \*buffer, int len)
opcFileRead
void \*
iocontext
char \*
buffer
int
len
int
static int opcFileWrite
(void \*iocontext, const char \*buffer, int len)
opcFileWrite
void \*
iocontext
const char \*
buffer
int
len
opc\_ofs\_t
static opc\_ofs\_t opcFileSeek
(void \*iocontext, opc\_ofs\_t ofs)
opcFileSeek
void \*
iocontext
opc\_ofs\_t
ofs
int
static int opcFileTrim
(void \*iocontext, opc\_ofs\_t new\_size)
opcFileTrim
void \*
iocontext
opc\_ofs\_t
new\_size
int
static int opcFileFlush
(void \*iocontext)
opcFileFlush
void \*
iocontext
opc\_uint32\_t
static opc\_uint32\_t opcFileLength
(void \*iocontext)
opcFileLength
void \*
iocontext
void \*
static void\* opcMemOpen
(const opc\_uint8\_t \*data, opc\_uint32\_t data\_len)
opcMemOpen
const
opc\_uint8\_t
\*
data
opc\_uint32\_t
data\_len
int
static int opcMemClose
(void \*iocontext)
opcMemClose
void \*
iocontext
int
static int opcMemRead
(void \*iocontext, char \*buffer, int len)
opcMemRead
void \*
iocontext
char \*
buffer
int
len
int
static int opcMemWrite
(void \*iocontext, const char \*buffer, int len)
opcMemWrite
void \*
iocontext
const char \*
buffer
int
len
opc\_ofs\_t
static opc\_ofs\_t opcMemSeek
(void \*iocontext, opc\_ofs\_t ofs)
opcMemSeek
void \*
iocontext
opc\_ofs\_t
ofs
int
static int opcMemTrim
(void \*iocontext, opc\_ofs\_t new\_size)
opcMemTrim
void \*
iocontext
opc\_ofs\_t
new\_size
int
static int opcMemFlush
(void \*iocontext)
opcMemFlush
void \*
iocontext
opc\_error\_t
opc\_error\_t opcFileInitIO
(opcIO\_t \*io, opcFileReadCallback \*ioread, opcFileWriteCallback
\*iowrite, opcFileCloseCallback \*ioclose, opcFileSeekCallback \*ioseek,
opcFileTrimCallback \*iotrim, opcFileFlushCallback \*ioflush, void
\*iocontext, pofs\_t file\_size, int flags)
opcFileInitIO
opcIO\_t
\*
io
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
int
flags
Initialize an IO context.

opc\_error\_t
opc\_error\_t opcFileInitIOFile
(opcIO\_t \*io, const xmlChar \*filename, int flags)
opcFileInitIOFile
opcIO\_t
\*
io
const xmlChar \*
filename
int
flags
Initialize an IO context for a file.

opc\_error\_t
opc\_error\_t opcFileInitIOMemory
(opcIO\_t \*io, const opc\_uint8\_t \*data, opc\_uint32\_t data\_len,
int flags)
opcFileInitIOMemory
opcIO\_t
\*
io
const
opc\_uint8\_t
\*
data
opc\_uint32\_t
data\_len
int
flags
Initialize an IO for memory. Currently supports READ-ONLY file access.

opc\_error\_t
opc\_error\_t opcFileCleanupIO
(opcIO\_t \*io)
opcFileCleanupIO
opcIO\_t
\*
io
Cleanup an IO context, i.e. release all system resources.
