# 1. Language

## 1.1 Syntax

### 1.1.1 Declaration statements
- [ ] Immutable value declaration
- [ ] Mutable variable declaration
- [ ] Function declaration

### 1.1.2 Statements and expressions
- [ ] Call expression

## 1.2 FFI (Foreign Function Interface) support
- [ ] C function support
- [ ] Python function support
- [ ] R function support
- [ ] Java function support

## 1.3 Data Types
- [x] Primitive Types (i8, i16, i32, i64, f32, f64)
- [ ] Clob type
- [ ] Blob type
- [ ] Date type
- [ ] Time type
- [ ] Timestamp type
- [ ] Struct type
- [ ] Array type
- [ ] ADT type

# 2. Utility
## 2.1 REPL (Read–eval–print loop)
- [ ] Repl program using readline
- [ ] Auto completion support

# 3. Execution

## 3.1 Tuple Representation
### 3.1.1 Column-oriented Chunk
- [x] Column Chunk - Raw encoding
- [ ] Column Chunk - RLE encoding
- [ ] Column Chunk - Bit vector encoding
- [ ] Column Chunk - Dictionary encoding
- [ ] Direct ORC column chunk support
- [ ] Direct Parquet column column chunk support
- [ ] Direct Apache Arrow column chunk support

### 3.1.2 Row-oriented Chunk
- [ ] Row tuple representation

## 3.2 I/O and Scan
- [ ] Linux System Storage Recognization (from ``/sys``)
- [ ] Async I/O Block Read

## 3.3 Storage support
- [ ] Local file system
- [ ] HDFS
- [ ] AWS S3
- [ ] PostgreSQL
- [ ] Oracle
- [ ] MySQL