## 목차
* [1. 개요](#개요)
* [2. 프레임워크 비교](#프레임워크-비교)
* [3. 결론](#결론)


<br><br>

## 개요

Model Context Protocol(MCP)는 LLM 애플리케이션에 컨텍스트와 도구를 제공하는 표준화된 새로운 방식으로, "AI를 위한 USB-C 포트"라고 불립니다. MCP를 통해 다음과 같은 기능을 제공할 수 있습니다:

- **Resources**: 데이터 노출 (GET 엔드포인트와 유사)
- **Tools**: 기능 제공 (POST 엔드포인트와 유사)  
- **Prompts**: 재사용 가능한 LLM 상호작용 템플릿

<br>

## 프레임워크 비교

### 1. FastMCP v2

**설명**: Python으로 MCP 서버와 클라이언트를 구축하기 위한 빠르고 Pythonic한 프레임워크

#### 특징
- **빠름**: 고수준 인터페이스로 적은 코드, 빠른 개발
- **단순함**: 최소한의 보일러플레이트로 MCP 서버 구축
- **Pythonic**: Python 개발자에게 자연스러운 느낌
- **완전함**: 서버와 클라이언트를 위한 완전한 MCP 사양 구현

#### 주요 기능
- **서버**: `@mcp.tool`, `@mcp.resource`, `@mcp.prompt` 데코레이터
- **클라이언트**: 다양한 전송 방식 지원 (Stdio, SSE, In-Memory)
- **컨텍스트**: 로깅, LLM 샘플링, HTTP 요청, 진행 상황 보고
- **고급 기능**: 프록시 서버, 서버 구성, OpenAPI/FastAPI 통합

#### 코드 예시
```python
from fastmcp import FastMCP

mcp = FastMCP("Demo 🚀")

@mcp.tool
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b

if __name__ == "__main__":
    mcp.run()
```

#### 장점
- 매우 간단한 서버 구축
- 풍부한 고급 기능 (프록시, 구성, 통합)
- 완전한 생태계 (서버 + 클라이언트)
- 우수한 문서화

#### 단점
- 에이전트 프레임워크 별도 필요
- LLM 모델 통합은 별도 구현 필요

### 2. LangChain MCP Adapters

**설명**: Anthropic MCP 도구를 LangChain과 LangGraph와 호환되도록 하는 경량 래퍼

#### 특징
- **변환**: MCP 도구를 LangChain 도구로 변환
- **클라이언트**: 여러 MCP 서버에 연결하여 도구 로드
- **통합**: LangGraph 에이전트와 완전한 호환성

#### 주요 기능
- **도구 로딩**: `load_mcp_tools()` 함수
- **멀티 서버**: `MultiServerMCPClient` 클래스
- **전송 지원**: stdio, streamable-http, SSE
- **LangGraph 통합**: `create_react_agent()` 직접 지원

#### 코드 예시
```python
from langchain_mcp_adapters.client import MultiServerMCPClient
from langgraph.prebuilt import create_react_agent

client = MultiServerMCPClient({
    "math": {
        "command": "python",
        "args": ["/path/to/math_server.py"],
        "transport": "stdio",
    },
    "weather": {
        "url": "http://localhost:8000/mcp/",
        "transport": "streamable_http",
    }
})

tools = await client.get_tools()
agent = create_react_agent("openai:gpt-4o", tools)
response = await agent.ainvoke({"messages": "what's (3 + 5) x 12?"})
```

#### 장점
- LangChain/LangGraph 생태계와 완벽한 통합
- 여러 MCP 서버 동시 연결 지원
- 다양한 전송 프로토콜 지원
- 기존 LangChain 도구를 FastMCP로 변환 가능

#### 단점
- LangChain에 종속적
- MCP 서버 구축 기능 제한적
- 상대적으로 제한된 문서화

### 3. OpenAI Agents SDK

**설명**: OpenAI에서 제공하는 경량 에이전트 구축 SDK (MCP 지원 포함)

#### 📖 특징
- **단순함**: 최소한의 추상화로 빠른 학습
- **프로덕션**: 즉시 사용 가능한 프로덕션 준비 기능
- **추적**: 내장된 추적 및 디버깅 도구
- **핸드오프**: 에이전트 간 작업 위임

#### 주요 기능
- **에이전트**: 지침과 도구를 갖춘 LLM
- **핸드오프**: 에이전트 간 작업 위임
- **가드레일**: 입력 검증 및 확인
- **추적**: 시각화, 디버깅, 모니터링
- **MCP 지원**: 내장된 MCP 서버 연결

#### 코드 예시
```python
from agents import Agent, Runner
from agents.mcp import MCPServer

# MCP 서버 연결
async with MCPServerStdio(
    params={
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", samples_dir],
    }
) as server:
    tools = await server.list_tools()

agent = Agent(
    name="Assistant",
    instructions="Use the tools to achieve the task",
    mcp_servers=[mcp_server_1, mcp_server_2]
)

result = Runner.run_sync(agent, "What's 5 + 3?")
print(result.final_output)
```

#### 장점
- OpenAI 공식 지원으로 안정성 보장
- 매우 간단한 에이전트 구축
- 내장된 추적 및 평가 도구
- 프로덕션 환경에 최적화

#### 단점
- OpenAI API 키 필수 (로컬 모델 사용 제한적)
- 상대적으로 새로운 프레임워크
- MCP 기능이 제한

<br>

## 결론
다양한 MCP 프레임워크를 분석한 결과, 아래 이유로 LangChain MCP Adapters를 최종 선택했습니다.

### 1. 로컬 모델 지원

* Ollama, vLLM 등 다양한 로컬 LLM과 완벽한 호환성
* OpenAI API 키 없이도 완전한 기능 사용 가능
* 비용 걱정 없는 개발 환경 구축

### 2. 에이전트 기능 완성도

* LangGraph의 create_react_agent()를 통한 즉시 사용 가능한 에이전트
* Tool calling을 지원하는 모델과의 원활한 통합
* 복잡한 에이전트 워크플로우 구현 가능

### 3. 외부 MCP 서버 활용

* Smithery의 Tavily Search 등 외부 MCP 도구 쉽게 연결
* 다양한 전송 프로토콜(stdio, streamable-http, SSE) 지원
* 여러 MCP 서버 동시 관리 가능