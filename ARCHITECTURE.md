# 아키텍처

## Hardhat 표준 트리

```
project/
├── contracts/         Solidity 소스 (.sol)
├── scripts/           deploy / 일회성 작업 스크립트
├── test/              Chai 기반 테스트 (또는 Hardhat 의 자체 헬퍼)
├── hardhat.config.ts  네트워크, 컴파일러, plugin 설정
├── package.json
└── .gitignore         node_modules, cache, artifacts, typechain 등
```

## 빌드 흐름

```
contracts/*.sol
     │  npx hardhat compile
     ▼
artifacts/             컴파일 결과 (ABI + bytecode)
cache/                 incremental rebuild 캐시
typechain-types/       TypeScript 타입 (선택)
     │
     ▼
test/*.ts  ──────────► npx hardhat test
scripts/*.ts ────────► npx hardhat run scripts/<name>.ts --network <net>
```

## 설계 결정 (학습용 프로젝트에서 자주 보이는 형태)

### 1. TypeScript 채택
- 장점: 타입 안정성, ethers 와 typechain 결합 시 ABI 가 그대로 타입으로 들어옴
- 비용: ts-node 의존, 처음 컴파일 느림 → 학습 단계에선 무시 가능

### 2. `.env` 로 RPC 키 / private key 관리
- `dotenv` 패키지로 로드, `hardhat.config.ts` 에서 `process.env.X` 참조
- **반드시 `.gitignore`** — 학습용 프로젝트에서도 PR/포크 시 secret 유출 사례가 흔하다

### 3. 네트워크 설정 일반 골격
```ts
networks: {
  hardhat: {},          // in-memory chain
  localhost: { url: "http://127.0.0.1:8545" },
  testnet: { url: process.env.RPC_URL, accounts: [process.env.PRIVATE_KEY!] }
}
```

## 학습 진행 시의 일반적 흐름

1. `npx hardhat node` 로 로컬 체인 실행 (in-memory, 20 계정 자동 생성)
2. `npx hardhat run scripts/deploy.ts --network localhost` 로 배포
3. `npx hardhat console --network localhost` 에서 ethers 로 컨트랙트 호출
4. `npx hardhat test` 로 회귀 테스트
