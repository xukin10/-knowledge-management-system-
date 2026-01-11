# 文档知识库 - 开发原型 (Spring Boot + FastAPI + React)

快速说明
1. 技术栈
   - Backend (API & metadata): Java Spring Boot
   - Worker (解析 / chunk / embedding / FAISS): Python (FastAPI + worker)
   - Frontend Demo: React
   - Dev infra: Postgres / Redis / MinIO-compatible (使用本地目录作为上传存储)
2. 功能（最小可行）
   - 上传文档（前端 -> Java API）
   - Java 保存元数据到 Postgres，并将处理任务 push 到 Redis 队列
   - Python worker 监听 Redis 队列，解析文件、分片、生成 embeddings（sentence-transformers）并写入本地 FAISS 索引与 chunk metadata
   - worker 回调 Java 标记 document 为 ready
   - 前端 提供上传与简单检索（调用 Java 查询端点，Java 查询会调用 worker 存储的 FAISS 索引进行检索 —— 在原型里由 Python 提供简单 HTTP 查询接口)

快速启动（开发）
1. 安装 Docker 与 Docker Compose
2. 在仓库根运行：
   docker-compose up --build
3. 服务端口
   - Java API: http://localhost:8080
   - Python worker HTTP (internal): http://localhost:8001
   - Frontend React: http://localhost:3000
4. 默认 DB 已初始化为：
   - Postgres: postgres/postgres (数据库: knowledge)
   - Redis: 默认设置
5. 上传文件示例：前端 Demo → 上传 txt 或 md（示例）

下一步建议（优先级）
- 接入真实向量 DB（Pinecone / Milvus / Qdrant）用于生产
- 使用更强的 extractor（pdfplumber、tika、Tesseract OCR）
- 加入用户认证与权限（Spring Security + JWT / OAuth）
- 添加费用与配额控制（计费模块）
- 将 Python worker 的 index 持久化并做定期 snapshot

若需我把项目直接初始化到你的 GitHub（创建仓库、推送 scaffold、添加 issues），把仓库名和是否要 private/public 告诉我，我来把 issue 列表写好并生成 PR 内容.
