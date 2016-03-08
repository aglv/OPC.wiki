helper.h
mce/config.h
mce/textreader.h
mce/textwriter.h
mce/helper.c
assert.h
mce/helper.h
libxml/xmlstring.h
plib/plib.h
mce/config.h
stdio.h
mce/helper.h
opc/xmlwriter.h
opc/internal.h
opc/xmlreader.h
mce/textwriter.h
opc/opc.h
mce/textreader.h
MCE\_QNAME\_LEVEL
MCE\_SKIP\_ITEM
MCE\_QNAME\_LEVEL\_SET
MCE\_SKIP\_STACK
MCE\_CONTEXT
MCE\_SKIP\_STATE\_ENUM
MCE\_SKIP\_STATE\_IGNORE
MCE\_SKIP\_STATE\_ALTERNATE\_CONTENT
MCE\_SKIP\_STATE\_CHOICE\_MATCHED
MCE\_ERROR\_ENUM
MCE\_ERROR\_NONE
MCE\_ERROR\_XML
MCE\_ERROR\_MUST\_UNDERSTAND
MCE\_ERROR\_VALIDATION
MCE\_ERROR\_MEMORY
struct
MCE\_QNAME\_LEVEL
typedef struct MCE\_QNAME\_LEVEL mceQNameLevel\_t
mceQNameLevel\_t
Tiple (ns, ln, level).

enum MCE\_SKIP\_STATE\_ENUM
typedef enum MCE\_SKIP\_STATE\_ENUM mceSkipState\_t
mceSkipState\_t
struct
MCE\_SKIP\_ITEM
typedef struct MCE\_SKIP\_ITEM mceSkipItem\_t
mceSkipItem\_t
Represents an intervall of levels which are "skipped" i.e. ignored.

struct
MCE\_QNAME\_LEVEL\_SET
typedef struct MCE\_QNAME\_LEVEL\_SET mceQNameLevelSet\_t
mceQNameLevelSet\_t
Either represents a set of (ns, ln, level) triples.

struct
MCE\_SKIP\_STACK
typedef struct MCE\_SKIP\_STACK mceSkipStack\_t
mceSkipStack\_t
The skip stack.

enum MCE\_ERROR\_ENUM
typedef enum MCE\_ERROR\_ENUM mceError\_t
mceError\_t
struct
MCE\_CONTEXT
typedef struct MCE\_CONTEXT mceCtx\_t
mceCtx\_t
Holds all information to do MCE preprocessing.

pbool\_t
pbool\_t mceQNameLevelAdd
(mceQNameLevelSet\_t \*qname\_level\_set, const xmlChar \*ns, const
xmlChar \*ln, puint32\_t level)
mceQNameLevelAdd
mceQNameLevelSet\_t
\*
qname\_level\_set
const xmlChar \*
ns
const xmlChar \*
ln
puint32\_t
level
Add a new tiple (ns, ln, level) to the triple set `qname_level_set`. The
`ns_sub` string is optional and will not be touched.

mceQNameLevel\_t
\*
mceQNameLevel\_t\* mceQNameLevelLookup
(mceQNameLevelSet\_t \*qname\_level\_set, const xmlChar \*ns, const
xmlChar \*ln, pbool\_t ignore\_ln)
mceQNameLevelLookup
mceQNameLevelSet\_t
\*
qname\_level\_set
const xmlChar \*
ns
const xmlChar \*
ln
pbool\_t
ignore\_ln
Lookup a tiple (ns, ln, level) via `ns` and `ln`. If `ignore_ln` is
PTRUE then the first tiple matching `ns` will be returned.

pbool\_t
pbool\_t mceQNameLevelCleanup
(mceQNameLevelSet\_t \*qname\_level\_set, puint32\_t level)
mceQNameLevelCleanup
mceQNameLevelSet\_t
\*
qname\_level\_set
puint32\_t
level
Remove all triples (ns, ln, level) where the level greater or equal to
`level`.

pbool\_t
pbool\_t mceSkipStackPush
(mceSkipStack\_t \*skip\_stack, puint32\_t level\_start, puint32\_t
level\_end, mceSkipState\_t state)
mceSkipStackPush
mceSkipStack\_t
\*
skip\_stack
puint32\_t
level\_start
puint32\_t
level\_end
mceSkipState\_t
state
Push a new skip intervall (level\_start, level\_end, state) on the stack
`skip_stack`.

void
void mceSkipStackPop
(mceSkipStack\_t \*skip\_stack)
mceSkipStackPop
mceSkipStack\_t
\*
skip\_stack
Pop the intervall (ns, ln, level) from the stack `qname_level_array`.

mceSkipItem\_t
\*
mceSkipItem\_t\* mceSkipStackTop
(mceSkipStack\_t \*skip\_stack)
mceSkipStackTop
mceSkipStack\_t
\*
skip\_stack
Returns top item or NULL.

pbool\_t
pbool\_t mceSkipStackSkip
(mceSkipStack\_t \*skip\_stack, puint32\_t level)
mceSkipStackSkip
mceSkipStack\_t
\*
skip\_stack
puint32\_t
level
Returns TRUE, if the `level` is in the top skip intervall.

pbool\_t
pbool\_t mceCtxInit
(mceCtx\_t \*ctx)
mceCtxInit
mceCtx\_t
\*
ctx
Initialize the mceCtx\_t `ctx`.

pbool\_t
pbool\_t mceCtxCleanup
(mceCtx\_t \*ctx)
mceCtxCleanup
mceCtx\_t
\*
ctx
Cleanup, i.e. release all resourced from the mceCtx\_t `ctx`.

pbool\_t
pbool\_t mceCtxUnderstandsNamespace
(mceCtx\_t \*ctx, const xmlChar \*ns)
mceCtxUnderstandsNamespace
mceCtx\_t
\*
ctx
const xmlChar \*
ns
Register the namespace in `ctx`.

pbool\_t
pbool\_t mceCtxSuspendProcessing
(mceCtx\_t \*ctx, const xmlChar \*ns, const xmlChar \*ln)
mceCtxSuspendProcessing
mceCtx\_t
\*
ctx
const xmlChar \*
ns
const xmlChar \*
ln
Register the namespace in `ctx`.

Helper functions needed by mce/textreader.h and mce/textwriter.h to
implement MCE:

-   mceQNameLevelAdd(), mceQNameLevelLookup() and mceQNameLevelCleanup()
    maintain a set of mceQNameLevel\_t tuples.

-   mceQNameLevelPush() and mceQNameLevelPopIfMatch() maintain a stack
    of mceQNameLevel\_t tuples.

-   mceCtxInit(), mceCtxCleanup() and mceCtxUnderstandsNamespace()
    manage a context which holds all information needed to do MCE
    proprocessing.

<!-- -->
