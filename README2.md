# 📈 멀티 에이전트 코인 선물 · 미국 주식 자동매매 프로젝트

바이낸스 무기한 선물(Futures)과 미국 주식(나스닥) 거시경제 지표, 실시간 뉴스 분석을 결합한 커스텀 자동매매 시스템 구축 프로젝트입니다.

---

## ✅ 현재까지 구현 및 세팅 완료된 항목 (Base Setup)

### 1. 개발 환경 및 버전 관리 (Git)
- **기반 엔진**: [Freqtrade](https://github.com) (`2026.11-dev`) 오픈소스 포크 및 로컬 클론 완료
- **실행 환경**: Windows 11 / Python `3.12.10` / 가상환경(`.venv`) 격리 세팅 완료
- **핵심 라이브러리**: `CCXT` (`4.5.97`), `TA-Lib` 등 거래소 연동 및 기술적 분석 패키지 설치 완료
- **보안 및 Git 관리**: `.gitignore`에 개인 설정 파일(`user_data/config.json`), 환경변수(`.env`), 로컬 DB(`*.db`, `*.sqlite`) 제외 등록 및 초기 커밋 완료

### 2. 디렉터리 아키텍처 구성
```text
freqtrade-develop/
├── freqtrade/                  # [코어 엔진] 원본 유지 (바이낸스 API 통신, 주문 체결, 백테스트 엔진)
├── custom_agents/              # [커스텀 확장] 외부 데이터 수집 및 멀티 에이전트 모듈 공간
│   ├── __init__.py             # 파이썬 패키지 초기화 파일
│   ├── db_manager.py           # 에이전트 간 실시간 상태 공유용 DB 모듈 (예정)
│   ├── macro_sentinel.py       # 나스닥 지수·선물 감시 에이전트 (예정)
│   └── news_breaker.py         # 실시간 뉴스·경제지표 분석 에이전트 (예정)
└── user_data/
    ├── data/binance/futures/   # 바이낸스 선물 과거 캔들 데이터 저장소
    ├── config.json             # 바이낸스 선물 및 모의투자(Dry-Run) 실행 설정 파일
    └── strategies/             # 커스텀 매매 전략 클래스 위치
```

### 3. 바이낸스 선물 연동 및 시뮬레이션 환경 (`user_data/config.json`)
- **거래소 및 상품**: 바이낸스 무기한 선물 (`binance` / `futures` / 격리 마진 `isolated`)
- **모의투자(Dry-Run) 세팅**: 실제 바이낸스 본서버의 실시간 호가·차트 데이터를 수신하면서 가상 자금 **1,000 USDT**로 시뮬레이션 매매 가능 (`"dry_run": true`)
- **대상 종목(Whitelist)**: `BTC/USDT:USDT`, `ETH/USDT:USDT`, `SOL/USDT:USDT` (최대 동시 보유 3종목)
- **모니터링 서버**: 로컬 REST API 및 웹 UI 대시보드(`127.0.0.1:8080`) 활성화

### 4. 백테스트용 과거 데이터 확보
- 최근 **30일** 분량의 바이낸스 선물 과거 캔들 데이터(`15m`, `1h`) 로컬 다운로드 완료

---

## 🚀 향후 커스텀 개발 로드맵 (To-Do)

- [ ] **Phase 1: 프라이스 액션 & 리스크 전략 구현 (`user_data/strategies/MyAgentStrategy.py`)**
  - 선물 롱/숏 양방향 진입(`can_short = True`) 및 동적 레버리지·손절 설정
  - 캔들 패턴(`TA-Lib` 망치형, 장악형 등) 및 전고점·전저점 가짜돌파(Fakeout) 감지 로직 구현
  - 과거 30일 데이터 백테스트(`freqtrade backtesting`) 승률 및 손익비 검증
- [ ] **Phase 2: 외부 매크로 · 뉴스 에이전트 연동 (`custom_agents/`)**
  - `macro_sentinel.py`: 나스닥 100 선물(`NQ=F`) 등락률 및 변동성 감시 필터
  - `news_breaker.py`: 실시간 코인 속보 및 FOMC/CPI 경제 캘린더 위험도 분석(LLM)
  - 로컬 DB(`shared_state.db`)를 통한 전략 진입 차단(`confirm_trade_entry`) 연동
- [ ] **Phase 3: 미국 주식 자동매매 확장**
  - 증권사 API(한국투자증권 KIS 또는 Alpaca) 연동 어댑터(`us_stock_trader.py`) 추가
