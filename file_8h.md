file.h
opc/config.h
opc/container.h
opc/zip.h
opc/file.c
assert.h
libxml/xmlstring.h
plib/plib.h
opc/config.h
opc/file.h
opc/properties.h
opc/zip.h
opc/internal.h
opc/container.h
opc/xmlreader.h
opc/file.h
opc/opc.h
mce/textreader.h
OPC\_FILERAWSTATE\_STRUCT
OPC\_IO\_STRUCT
OPC\_FILE\_READ
Flag for READ access.

OPC\_FILE\_WRITE
Flag for WRITE access.

OPC\_FILE\_TRUNC
Flag indicates that file will be truncated when opened.

OPC\_FILESEEKMODE\_ENUM
opcFileSeekSet
= SEEK\_SET
opcFileSeekCur
= SEEK\_CUR
opcFileSeekEnd
= SEEK\_END
Abstraction for see modes.

enum
OPC\_FILESEEKMODE\_ENUM
typedef enum OPC\_FILESEEKMODE\_ENUM opcFileSeekMode
opcFileSeekMode
Abstraction for see modes.

int
typedef int opcFileReadCallback(void \*iocontext, char \*buffer, int
len)
(void \*iocontext, char \*buffer, int len)
opcFileReadCallback
Callback to read a file. E.g. for a FILE \* context this can be
implemented as


int
typedef int opcFileWriteCallback(void \*iocontext, const char \*buffer,
int len)
(void \*iocontext, const char \*buffer, int len)
opcFileWriteCallback
Callback to write a file. E.g. for a FILE \* context this can be
implemented as


int
typedef int opcFileCloseCallback(void \*iocontext)
(void \*iocontext)
opcFileCloseCallback
Callback to close a file. E.g. for a FILE \* context this can be
implemented as


opc\_ofs\_t
typedef opc\_ofs\_t opcFileSeekCallback(void \*iocontext, opc\_ofs\_t
ofs)
(void \*iocontext, opc\_ofs\_t ofs)
opcFileSeekCallback
Callback to seek a file. E.g. for a FILE \* context this can be
implemented as







int
typedef int opcFileTrimCallback(void \*iocontext, opc\_ofs\_t new\_size)
(void \*iocontext, opc\_ofs\_t new\_size)
opcFileTrimCallback
Callback to trim a file. E.g. for a FILE \* context this can be
implemented as






int
typedef int opcFileFlushCallback(void \*iocontext)
(void \*iocontext)
opcFileFlushCallback
Callback to flush a file. E.g. for a FILE \* context this can be
implemented as


struct
OPC\_FILERAWSTATE\_STRUCT
typedef struct OPC\_FILERAWSTATE\_STRUCT opcFileRawState
opcFileRawState
Represents a state of a file, i.e. file position (buf\_pos) and error
status (err).

struct
OPC\_IO\_STRUCT
typedef struct OPC\_IO\_STRUCT opcIO\_t
opcIO\_t
File IO context.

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

The opc module contains the file library functions.
