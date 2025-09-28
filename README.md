# RAG服务

基于大模型的检索增强生成（Retrieval-Augmented Generation, RAG）服务，支持文档上传、向量化存储、相似度检索和大模型问答。

## 功能特点

- 支持多种文件格式（PDF、TXT、MD等）的文档处理
- 文档自动分块和向量化存储
- 基于相似度的文档检索
- 大模型问答（基于检索结果）
- RESTful API接口
- 支持多个知识库集合管理

## 系统架构

![RAG系统架构](https://mermaid.ink/img/pako:eNp1kU1PwzAMhv9KlBOgSf0AJA5oQkgcEBcOHKZeWrPGJXFQVVX_O0lXWAcb18R-_Pp1PECpNUEGR6vqXjTGOmkc7Kxp4Wy0UtJYD1-iUfDuXFvBQZTKCVvpRjgPb6oqhXcwqBfhvHbQGV0Jb6HQyuAXfIrGwcZUYBzcG-3hYpwfYYQMSuuwY5RBrVuOxkQGW-k8_Iq6gVJbqJTDDjLYmxY-jLLYQwYnbTG6Vg5bUbcYzSCDg9TYcKWVwxIyKI3FBnNdKVtBBrVqsOOKS-VwDxnUpsYGS-VwjxNkcJLYMOKkHJbwH_-Xf_APf4Dn5-enxfx1Pp3NXhazxfRpPn2cLSaT8WjEt4PB4H48vhtdDwfD4e3V9-SfMg?type=png)

## 技术栈

- **FastAPI**: Web框架
- **LangChain**: RAG流程管理
- **OpenAI API**: 大模型和嵌入模型
- **ChromaDB**: 向量数据库
- **Python 3.8+**: 编程语言

## 快速开始

### 安装

1. 克隆仓库
```bash
git clone https://github.com/yourusername/rag-service.git
cd rag-service
```

2. 安装依赖
```bash
pip install -r requirements.txt
```

3. 配置环境变量
在项目根目录创建`.env`文件，并添加以下内容：
```
OPENAI_API_KEY=your_openai_api_key_here
EMBEDDING_MODEL=text-embedding-3-small
LLM_MODEL=gpt-3.5-turbo
CHROMA_PERSIST_DIRECTORY=./data/chroma_db
```

### 启动服务

使用启动脚本启动服务：
```bash
python start.py
```

或者直接运行应用：
```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```

服务启动后，可以通过浏览器访问API文档：http://localhost:8000/docs

## API接口

### 文档管理

- `POST /upload/file`: 上传文件并创建/更新知识库
- `POST /upload/directory`: 处理目录中的所有文件并创建/更新知识库
- `GET /collections`: 获取所有知识库集合
- `DELETE /collections/{collection_name}`: 删除指定知识库集合

### 查询接口

- `POST /query`: 基于知识库进行大模型问答
- `POST /search`: 在知识库中搜索相似文档

## 使用示例

### 上传文件创建知识库

```python
import requests

url = "http://localhost:8000/upload/file"
files = {"file": open("sample.pdf", "rb")}
data = {"collection_name": "my_knowledge_base"}

response = requests.post(url, files=files, data=data)
print(response.json())
```

### 查询知识库

```python
import requests
import json

url = "http://localhost:8000/query"
payload = {
    "query": "什么是人工智能?",
    "collection_name": "my_knowledge_base",
    "top_k": 4
}

headers = {"Content-Type": "application/json"}
response = requests.post(url, data=json.dumps(payload), headers=headers)
print(response.json())
```

## 部署

### Docker部署

1. 构建Docker镜像
```bash
docker build -t rag-service .
```

2. 运行容器
```bash
docker run -d -p 8000:8000 --env-file .env --name rag-service-container rag-service
```

### 云服务部署

可以部署到各种云服务平台，如AWS、Azure、GCP等，具体部署方式请参考相应平台的文档。

## 许可证

MIT