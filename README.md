# mini-rag

this is a minimal implementation of the RAG model for question answering.

## Requirements

- python 3.8 or later

### Install python using miniconda

1)Download and install MiniConda from [herel(https://docs.anaconda.com/free/miniconda/#quick-command-line-install)
2) Create a new environment using the following command:
```bash
$ conda create -n mini-rag python=3.8
```
3)Activate the environment:
```bash
$ conda activate mini-rag
```

## Installation 

### Install the required packages

```bash
$ pip install fastapi==0.110.2
$ pip install "uvicorn[standard]"==0.29.0
$ pip install python-multipart==0.0.9
```

### setup the environment variables

```bash
$ cp .env.example .env
```

set your environment variables in the `.env` file. like `OPENAI_API_KEY` value.


## Run the FastAPI server

```bash
$ uvicorn main:app --reload --host 0.0.0.0 --port 5000
```

