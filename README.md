# Sori AI Server

## Getting Started
1. `uv`가 설치 되어있어야합니다.
2. `uv sync`로 의존성을 설치합니다.
  - 일반적인 경우
  ```bash
  uv sync
  ```
  - Nvidia GPU를 사용하는 경우
  ```bash
  uv sync --extra gpu
  ```
3. `uv run main.py`로 서버를 실행합니다.
