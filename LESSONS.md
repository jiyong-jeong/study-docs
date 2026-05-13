# 배운 점

> 관찰자 시점. Hardhat / Solidity 학습 단계에서 일반적으로 마주치는 함정을 정리한다.

## 자주 보이는 함정

### `.env` 누락으로 인한 무한 NaN 에러
`hardhat.config.ts` 에서 `process.env.PRIVATE_KEY!` 처럼 단언(`!`)을 쓰면 환경변수가 비어 있을 때 `undefined` 가 그대로 넘어가 ethers 가 NaN/invalid hex 로 던지는 경우가 있다. **단언 대신 명시적 fallback** 또는 `dotenv` 의 `config({ path })` 명시가 일반적으로 권장된다.

### `node_modules` 폭주
Hardhat + ethers + typechain + OpenZeppelin 조합은 학습용 프로젝트도 수백 MB 의 `node_modules` 를 만든다. 학습용이라도 **`.gitignore` 에서 `node_modules/` 가 빠지면** repo 가 빠르게 거대해진다.

### typechain 으로 생성된 코드와 휴먼 코드의 경계
`typechain-types/` 는 컴파일 산출물이며 사람이 손대지 않는 영역이다. 이를 git 에 커밋하면 ABI 변경마다 거대한 diff 가 발생한다. 일반적으로 `.gitignore` 에 포함해 두는 것이 권장된다.

### `cache/` 와 `artifacts/` 동시 커밋
- `artifacts/` = 컴파일된 ABI + bytecode
- `cache/` = incremental rebuild 메타데이터
두 디렉토리 모두 컴파일 산출물이며 일반적으로 .gitignore 대상이다. 학습 자료에서도 자주 누락되는 항목.

### Solidity 버전 미스매치
`hardhat.config.ts` 의 `solidity.version` 과 컨트랙트 상단 `pragma solidity ^X.Y.Z` 가 어긋나면 컴파일 실패. 학습 자료를 따라하다 보면 컨트랙트는 `0.8.20` 인데 config 는 `0.8.13` 인 식의 어긋남이 흔하다.

## 일반화 가능한 교훈

1. **컴파일 산출물은 절대 커밋하지 않는다** — typechain-types, artifacts, cache 모두 .gitignore
2. **환경변수 fallback 을 명시한다** — `.env` 가 비어도 친절한 에러 메시지가 나오도록
3. **로컬 체인은 `hardhat node` 가 사실상 표준** — Ganache 는 점차 사용 빈도가 줄어드는 추세

---

> TODO: 이 학습 프로젝트에서 직접 겪은 시행착오가 있다면 1인칭으로 추가.
