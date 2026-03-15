# Lance 项目架构与核心原理梳理

> 本文档基于 [lance-format/lance](https://github.com/lance-format/lance) 官方仓库与 [deepwiki lance-format/lance](https://deepwiki.com/lance-format/lance) 内容整理，供后续深入学习与笔记扩展。

---

## 1. 项目简介

Lance 是一个基于 Apache Arrow 的列式数据格式，具备 ACID 事务、版本管理、向量/标量/全文索引等能力，专为高性能 AI 数据检索与多模态场景设计。其目标是：
- 随机访问比 Parquet 快 100 倍
- 支持向量检索、标量过滤、全文检索
- Git 风格的版本管理（分支/标签/时光回溯）
- 并发安全、支持多语言


## 2. 系统架构

Lance 采用分层架构，核心为 Rust 实现，并通过 FFI 提供 Python/Java 等多语言绑定：

- **核心：数据集抽象层**
	- 定义了 `Dataset` 类，是所有操作的主入口，负责数据集的版本、元数据、事务等管理。
	- 各类索引（向量、标量、全文）均实现了 `Dataset` 类定义的相关索引接口。
	- `Scanner` 和 `MergeInsertBuilder` 作为 `Dataset` 的子类，分别定义了读（查询）和写（合并插入/upsert）相关的接口规范。

- **存储层**
	- 存储引擎实现了 fragment 的读写，负责数据的物理分片与组织。
	- 包含 lance 文件格式的定义（高效列式存储、压缩、编码、blob 管理）。
	- Manifest 作为不可变快照，描述每个版本的数据集结构。

- **I/O 层**
	- 负责最终的读写操作，包括本地/云端对象存储。
	- 包含调度器（ScanScheduler），实现优先级、并发、IOPS 限流等。

- **多语言 API**
	- Python（PyO3）、Java（JNI）、原生 Rust，均通过统一的 Dataset/Scanner/Index 抽象暴露一致接口。

## 3. 核心组件

- **Dataset**：主入口，代表一个可版本化的数据集（见 rust/lance/src/dataset.rs）
- **Manifest**：不可变的元数据快照，描述某一版本的数据集结构
- **Fragment**：数据的物理分片（行分片），最小可独立增删/重写的管理单元（但并非最小物理 I/O 粒度）
- **Schema**：基于 Arrow 的 schema，支持字段 ID、元数据、演化
- **索引**：向量（IVF-PQ/HNSW）、标量（BTree/Bitmap/Bloom）、全文（倒排）

## 4. 数据模型

- **碎片化存储**：数据按 fragment 分片，每个 fragment 不可变，支持独立增删
- **Schema 演化**：字段有稳定 ID，支持无损增删列
- **版本管理**：每次写入生成新 manifest，支持分支/标签/时光回溯

## 5. 存储层

- **Lance 文件格式**：v2 支持高效编码、压缩、blob 存储
- **Manifest 系统**：_versions/ 目录下存储所有版本快照，便于回溯与分支

## 6. 索引系统

- **向量索引**：IVF-PQ、IVF-HNSW、IVF-FLAT 等，支持高效 ANN 检索
- **标量索引**：BTree、Bitmap、Bloom、LabelList，适配不同字段类型
- **全文索引**：倒排索引，支持 BM25 等文本检索

## 7. 事务与版本

- **ACID 事务**：乐观并发控制，支持 Append/Update/Delete/Merge/Index 操作
- **分支与标签**：Git 风格分支/tag，支持安全实验与回滚

## 8. 查询与写入流程

- **查询**：基于 DataFusion pipeline，支持 filter pushdown、列投影、索引加速
- **写入**：编码、压缩、事务提交，支持 append/overwrite/merge insert

## 9. 缓存与优化

- **多级缓存**：索引缓存、元数据缓存、manifest 缓存
- **碎片合并**：Compaction/Rewrite，提升查询与存储效率

## 10. 关键设计模式



## 参考资料


> 你可以在本文件下方补充自己的理解、问题或深入分析。

## 个人理解
**数据集open操作内部流程**

1. **初始化 DatasetBuilder**  
	创建 DatasetBuilder 实例，指定数据集路径和可选参数（如 version）。

2. **定位版本**  
	DatasetBuilder 根据 version 参数，查找对应的 manifest 快照（如 _versions/ 目录下的 manifest 文件）。

3. **加载 Manifest**  
	读取并解析 manifest，获取当前版本的数据结构、分片信息、schema 等元数据。

4. **读取 Fragment**  
	根据 manifest 中的分片（fragment）列表，逐个加载 fragment 数据（物理存储的字节块）。

5. **返回 Dataset 对象**  
	构造并返回 Dataset 实例，包含所有元数据和 fragment，供后续查询或写入操作。

> 该流程确保每次打开的数据集都是一致且可回溯的版本快照，支持多版本并发与安全实验。

## 数据读取的典型流程（个人理解补充）

1. **构建 ScannerBuilder（查询器）**  
	创建 ScannerBuilder 实例，指定数据集对象，并设置查询相关参数。

2. **读取 Manifest（元数据快照）**  
	在 ScannerBuilder 构建和参数设置阶段，系统会自动加载对应的 manifest，获取分片（fragment）列表、schema、索引等元数据，为后续查询计划做准备。

3. **设置参数**  
	配置要扫描的列（columns）、过滤条件（filter）、返回行数限制（limit）、排序（order_by）等。

4. **生成 Scanner 并执行查询**  
	调用 `.build()` 方法生成 Scanner 实例。Scanner 内部会根据参数和 manifest 信息，选择合适的索引、分片（fragment）和执行计划。

5. **执行器实际查询**  
	调用 `to_table()`、`to_batches()`、`count_rows()` 等方法时，Scanner 会调度底层执行器（如 DataFusion），完成数据读取、过滤、投影等操作，最终返回结果。

6. **关于 to_batches()**  
	`to_batches()` 方法会实际执行查询，触发底层的数据读取、过滤、投影等操作，并将结果以 Arrow RecordBatch 的形式分批返回。它与 `to_table()` 类似，区别在于返回的是批量迭代器而不是完整表。



## 数据写入的基本流程（个人理解补充）

1. **选择写入模式**  
	- `create`：新建数据集，若已存在则失败  
	- `append`：追加数据到现有数据集，要求 schema 兼容  
	- `overwrite`：覆盖数据集，允许 schema 变更

2. **准备数据**  
	- 支持 PyArrow Table、Pandas DataFrame 等格式

3. **写入数据（生成碎片）**  
	- 数据被分批写入 Lance 文件，形成新的 fragment（分片）

4. **事务封装**  
	- 写入操作被封装为 Transaction（如 Operation::Append/Overwrite）

5. **原子提交**  
	- 通过 CommitHandler 实现原子性（本地文件系统用 rename，S3 用条件 PUT，分布式用 DynamoDB 锁）

6. **生成新 manifest**  
	- 写入完成后，生成新的 manifest 快照，记录所有分片、schema、索引等元数据

7. **版本管理**  
	- 每次写入都会生成新版本，支持分支、标签、时光回溯

> 该流程确保数据写入具备 ACID 事务、版本安全和高效分片管理。如果事务提交失败（如原子写入、manifest更新等环节出错），新生成的 fragment（.lance 文件）和 manifest 不会被正式注册到数据集版本中。Lance 的事务机制保证只有在所有步骤都成功时，才会“提交”新版本，否则会回滚，未提交的文件会被清理或遗留为无效数据，数据集保持原有一致性和完整性。

## 数据组织与加载机制（补充）

![Lance 数据组织示意图](images/lance_data_organization.svg)

### 碎片化存储与 Fragment
- **碎片化存储**：Lance 将数据按 fragment 分片，每个 fragment 是最小可独立增删/重写的管理单元（I/O 读取的最小粒度通常是 page / range read，而非 fragment）。
- **Fragment 的作用**：
  - 提供高效的列式存储，支持随机访问。
  - 每个 fragment 包含多个列的物理数据文件，便于并行加载。
- **Manifest 系统**：
  - 每次写入生成新的 manifest 快照，记录所有分片、schema 和索引的元数据。
  - Manifest 文件存储在 `_versions/` 目录下，支持版本回溯与分支管理。

### 数据读取流程
1. **构建 ScannerBuilder**
   - 创建 ScannerBuilder 实例，指定数据集对象，并设置查询参数（如列、过滤条件等）。
2. **加载 Manifest**
   - 自动加载 manifest，获取分片（fragment）列表、schema 和索引等元数据。
3. **选择分片与索引**
   - 根据查询条件，选择合适的分片和索引，优化查询计划。
4. **执行查询**
   - 调用 `to_table()` 或 `to_batches()` 方法，触发底层数据读取与过滤操作。
5. **分批返回结果**
   - `to_batches()` 方法返回 Arrow RecordBatch 的批量迭代器，适合大数据量场景。

### 数据加载优化
- **按需加载**：
  - Lance 使用 `FragmentReader` 和索引机制，仅加载查询所需的列和数据块。
  - 避免将整个 fragment 加载到内存中，提高内存利用率。
- **随机访问**：
  - 支持 `take_offsets` 和 `take_row_ids` 方法，快速定位并加载指定行的数据。
- **多级缓存**：
  - 包括索引缓存、元数据缓存和 manifest 缓存，进一步提升查询性能。

> 以上机制确保了 Lance 在高性能场景下的数据加载效率，同时提供了灵活的查询与随机访问能力。

### lance文件格式中各类抽象结构
- Dataset：某个版本的快照；由 manifest 描述，为 fragments 的集合（外加 schema/索引等元数据）。
- Fragment：行分片（同一批/一段行）；包含若干 DataFile（覆盖该批行的列数据），并可选包含 DeletionFile（删除/墓碑信息）。
- DataFile：一个 `.lance` 文件的抽象；通常包含一组 field ids（多列），文件内部是列式布局。
- Page：DataFile 内部的列数据分页单位；每个 page 通常包含该列的多行数据，用于按需 I/O 与解码。

### .lance文件的物理布局（顺序写入，尾部自举）

![.lance 文件物理组织结构](images/lance_file_physical_layout.svg)

 `.lance`（v2 系列）布局可以理解为“**顺序写入** + **尾部 footer 自举（bootstrap）**”：文件从头到尾依次写入若干段落，但读取时只需要先读末尾固定长度的 footer，就能反向定位到所有关键元数据。

- **1）Data Pages Section（数据页区）**
	- 存放真正的列式数据，按 *page* 编码写入。
	- v2.1+ 强调 **64-byte 对齐**（有利于更规整的 I/O 与 SIMD 友好访问）。

- **2）Global Buffers Section（全局缓冲区）**
	- 存放一些“全局 buffer”，通过 `add_global_buffer()` 写入。
	- **Schema（protobuf）**通常存放在这里（也可放用户自定义 buffer）。

- **3）Column Metadata Section（列元数据区）**
	- 每列一份 `ColumnMetadata`（protobuf）。
	- 记录该列有哪些 pages、每个 page 的 byte offset、使用的 encoding/压缩等信息（实现自描述，支持按需读取）。

- **4）Column Metadata Offsets Table（CMO）**
	- 一张 offsets 表，用于定位“每个 column metadata 在文件中的位置”。

- **5）Global Buffer Offsets Table（GBO）**
	- 一张 offsets 表，用于定位“每个 global buffer 在文件中的位置”。
	- 读取端据此拿到 schema buffer 等全局信息。

- **6）Footer（固定 24 bytes）**
	- 文件末尾固定长度，包含：magic + version + CMO 位置 + GBO 位置。
	- 作用：读取时只需先读最后 24 bytes，即可“反向”定位 CMO/GBO，再进一步定位 schema、列元数据与数据页范围。

### 读取自举流程（从 footer 到按需 page I/O）

- **Step A**：读文件最后 24 bytes footer → 校验 magic，拿到版本号、CMO/GBO 的位置
- **Step B**：跳转读取 CMO 和 GBO 两张 offsets table
- **Step C**：通过 GBO 定位 schema 的 protobuf buffer，解析得到 file schema
- **Step D**：通过 CMO 定位各列 ColumnMetadata，读出“该列有哪些 pages + offsets + encodings”

之后就可以根据 projection / filter / row range，仅调度需要的列、需要的 pages（I/O 可能是 page 粒度，也可能合并相邻 page 做 range read），实现按需读取与解码。

## 对 Lance 版本管理与事务的理解

1. **版本与 Manifest 的关系**  
	对于 Lance Dataset，每次成功写入都会生成一个新的 version。一个 version 本质上对应一个 manifest 快照，manifest 中记录了 schema、fragment 列表、索引信息、版本相关元数据等。

2. **类 Git 的版本管理**  
	Lance 的版本管理类似 Git：每次变更记录一个新版本，可以创建 branch 分支用于同步开发，可以创建 tag 作为指向 version 的稳定引用，可以 checkout 到历史版本。

3. **一次写事务的基本流程**  
	- **读取当前版本**：拿到当前 dataset 的最新 manifest。  
	- **准备变更**：写入数据、创建索引等操作，生成新的物理文件（fragment / .lance / 索引文件），但此时这些文件对外不可见。  
	- **封装 Transaction**：系统将这次操作封装成一次 Transaction，描述基于哪个版本、做了什么变更、产生了哪些新文件、以及需要如何更新 manifest。  
	- **冲突检测**：提交之前检查当前最新版本是否还是事务开始时的版本，如果不是则说明有其他 writer 已先行提交。  
	- **原子提交**：生成新的 manifest，将当前版本指针切换到最新 manifest。  
	- **新版本生效**：提交成功后，新版本才对后续读者可见。

4. **Branch 的浅层复制 / 写时复制机制**  
	创建 branch 时，系统并不会立即复制整个数据集，而是生成一个新的 manifest，其中记录对原数据集的引用。这意味着新分支是立即可用的（无需等待数据复制），只有在分支数据实际变更时，才写入新的片段（fragment）。

5. **对 Lance Blob 设计的理解**  

	### 总体定位
	Lance Blob 区别于两种常见方式：

	- 把二进制对象当普通列值直接存入 Parquet / Arrow 的 `binary` 或 `large_binary` 列。
	- 表中只保存对象存储 URI 的外链方式。

	Lance Blob 的核心思路是：**逻辑上把二进制对象当作数据库字段统一管理，物理上再做分层外置存储。**  
	这样既保留了统一的 schema 和 API，又避免大对象直接膨胀主表文件。

	### 从治理视角看三种方式
	- **普通列存方式**：一致性最直观，因为 blob 本体和表数据天然绑定；但在重写、复制、版本切换时，blob 也需要一起大规模搬动。
	- **URI 外链方式**：表只存对象引用，一致性保障更多依赖上层系统；对象被删除、权限变化或路径失效时，表本身未必能同步感知。
	- **Lance Blob 方式**：小型二进制对象可以直接内联到表内，较大的对象则通过外置 blob 文件或 `external` URI 管理；无论哪种物理承载方式，对上层都统一暴露为 Lance 的 blob 对象，生命周期也能更自然地与数据集版本体系关联。

	### `blob v1` 与 `blob v2`
	- **`blob v1`**：表中保存 `{position, size}` 描述符；实际二进制数据仍保存在 `.lance` 数据文件体系中，但位于一块独立于普通列数据流的 blob 区域，因此不会走常规列编码、压缩、分页等路径。
	- **`blob v2`**：表中保存 `{kind, position, size, blob_id, uri}` 等描述符；写入时会根据对象大小和来源自动选择不同的物理布局：
	  - 小于 `64KB` 走 `inline`
	  - `64KB ~ 4MB` 走 `packed`
	  - 大于等于 `4MB` 走 `dedicated`
	  - 显式 URI 走 `external`

	### `blob v2` 的四种物理布局
	- **`inline`**：小对象直接内联在表内，避免为小对象引入额外的文件管理成本。
	- **`packed`**：中等大小对象写入 `.blob sidecar` 文件，多个 blob payload 顺序拼接到同一个 `.blob` 文件中。
	- **`dedicated`**：大对象单独写入 `.blob` 文件，一个 blob 对应一个物理文件。
	- **`external`**：不托管对象本体，只记录外部 URI，将 Lance 作为统一的元数据与访问入口。


