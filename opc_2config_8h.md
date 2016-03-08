config.h
libxml/xmlstring.h
plib/plib.h
assert.h
opc/opc.h
opc/container.h
opc/file.h
opc/part.h
opc/relation.h
opc/inputstream.h
opc/outputstream.h
opc/zip.h
opc/xmlreader.h
opc/xmlwriter.h
opc/properties.h
opc/internal.h
opc/helper.h
assert.h
libxml/xmlstring.h
plib/plib.h
config/opc/config.h
opc/helper.h
opc/properties.h
opc/xmlwriter.h
opc/zip.h
opc/inputstream.h
opc/internal.h
opc/relation.h
opc/container.h
config/opc/config.h
opc/xmlreader.h
opc/file.h
opc/outputstream.h
opc/part.h
opc/opc.h
mce/textreader.h
OPC\_ASSERT
e
Assert expression e is true. Will be removed entirely in release mode.

OPC\_ENSURE
e
Assert expression e is true. Expression will be executed in release mode
too.

OPC\_TRUE
Constant for boolean true.

OPC\_FALSE
Constant for boolean false.

OPC\_DEFLATE\_BUFFER\_SIZE
4096
Default size fo the deflate buffer used by zlib.

OPC\_MAX\_PATH
512
Max system path len.

opc\_logf
Helper for debug logs.

opc\_bzero\_mem
m
s
Abstraction for memset(m, 0, s).

OPC\_ERROR\_ENUM
OPC\_ERROR\_NONE
OPC\_ERROR\_STREAM
OPC\_ERROR\_SEEK
OPC\_ERROR\_UNSUPPORTED\_DATA\_DESCRIPTOR
OPC\_ERROR\_UNSUPPORTED\_COMPRESSION
OPC\_ERROR\_DEFLATE
OPC\_ERROR\_HEADER
OPC\_ERROR\_MEMORY
OPC\_ERROR\_XML
OPC\_ERROR\_USER
Error codes for the OPC module.

OPC\_COMPRESSIONOPTION\_ENUM
OPC\_COMPRESSIONOPTION\_NONE
OPC\_COMPRESSIONOPTION\_NORMAL
OPC\_COMPRESSIONOPTION\_MAXIMUM
OPC\_COMPRESSIONOPTION\_FAST
OPC\_COMPRESSIONOPTION\_SUPERFAST
Compression options for OPC streams.

pbool\_t
typedef pbool\_t opc\_bool\_t
opc\_bool\_t
Boolean type.

pofs\_t
typedef pofs\_t opc\_ofs\_t
opc\_ofs\_t
Type which represents an offset in e.g. a file.

puint8\_t
typedef puint8\_t opc\_uint8\_t
opc\_uint8\_t
8-bit unsigned integer.

puint16\_t
typedef puint16\_t opc\_uint16\_t
opc\_uint16\_t
16-bit unsigned integer.

puint32\_t
typedef puint32\_t opc\_uint32\_t
opc\_uint32\_t
32-bit unsigned integer.

puint64\_t
typedef puint64\_t opc\_uint64\_t
opc\_uint64\_t
64-bit unsigned integer.

pint8\_t
typedef pint8\_t opc\_int8\_t
opc\_int8\_t
8-bit signed integer.

pint16\_t
typedef pint16\_t opc\_int16\_t
opc\_int16\_t
16-bit signed integer.

pint32\_t
typedef pint32\_t opc\_int32\_t
opc\_int32\_t
32-bit signed integer.

pint64\_t
typedef pint64\_t opc\_int64\_t
opc\_int64\_t
64-bit signed integer.

enum
OPC\_ERROR\_ENUM
typedef enum OPC\_ERROR\_ENUM opc\_error\_t
opc\_error\_t
Error codes for the OPC module.

enum
OPC\_COMPRESSIONOPTION\_ENUM
typedef enum OPC\_COMPRESSIONOPTION\_ENUM opcCompressionOption\_t
opcCompressionOption\_t
Compression options for OPC streams.
