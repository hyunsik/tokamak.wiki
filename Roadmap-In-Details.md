# Language

## Syntax

### Declaration statements
- [ ] Immutable value declaration
- [ ] Mutable variable declaration
- [ ] Function declaration

### Statements and expressions
- [ ] Call expression

## FFI (Foreign Function Interface)
- [ ] C function support
- [ ] Python function support
- [ ] R function support
- [ ] Java function support

## Data Types
- [x] Primitive Types (i8, i16, i32, i64, f32, f64)
- [ ] Clob type
- [ ] Blob type
- [ ] Date type
- [ ] Time type
- [ ] Timestamp type
- [ ] Struct type
- [ ] Array type
- [ ] ADT type

# Utility
## REPL (Read–eval–print loop)
- [ ] Repl program using readline
- [ ] Auto completion support

# Execution

## Tuple Representation
### Column-oriented Chunk
- [x] Column Chunk - Raw encoding
- [ ] Column Chunk - RLE encoding
- [ ] Column Chunk - Bit vector encoding
- [ ] Column Chunk - Dictionary encoding
- [ ] Direct ORC column chunk support
- [ ] Direct Parquet column column chunk support
- [ ] Direct Apache Arrow column chunk support

### Row-oriented Chunk
- [ ] Row tuple representation

## I/O and Scan
- [ ] Linux System Storage Recognization (from ``/sys``)
- [ ] Async I/O Block Read

## Storage support
- [ ] Local file system
- [ ] HDFS
- [ ] AWS S3
- [ ] PostgreSQL
- [ ] Oracle
- [ ] MySQL