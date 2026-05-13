# 스택

## 핵심 도구

- **Hardhat** — Solidity 컴파일 / 테스트 / 배포 통합 도구. 사실상 EVM 개발의 가장 보편적 선택지
- **Solidity** — pragma 는 컨트랙트별로 지정. config 와 정렬해야 컴파일 통과
- **TypeScript** — 학습 자료에선 선택이지만, 실무 코드에선 사실상 표준
- **ethers.js** — RPC 호출/트랜잭션 서명. Hardhat 이 내장 제공
- **typechain** — Solidity ABI 를 TypeScript 타입으로 변환 (선택)

## 디렉토리 컨벤션

```
contracts/   .sol 소스
scripts/     배포/일회성 작업
test/        Mocha/Chai 기반 테스트 (또는 Hardhat 의 자체 헬퍼)
artifacts/   컴파일 산출물 (gitignore)
cache/       빌드 캐시 (gitignore)
typechain-*/  TS 타입 (gitignore)
```

## 명령 골격

| 작업 | 명령 |
|---|---|
| 컴파일 | `npx hardhat compile` |
| 테스트 | `npx hardhat test` |
| 로컬 체인 | `npx hardhat node` |
| 스크립트 실행 | `npx hardhat run scripts/X.ts --network localhost` |
| console | `npx hardhat console --network localhost` |

## OpenZeppelin / 그 외 라이브러리

학습 자료에선 `@openzeppelin/contracts` 가 거의 항상 들어간다. ERC20/ERC721/Ownable/AccessControl 등 표준 구현체를 import 해서 학습한다. 실무에서도 동일한 패턴 — 자체 구현보다 OZ 의존이 권장되는 영역.

## 대안

- **Foundry** — 더 빠른 테스트, Solidity 로 테스트 작성. 학습 단계에서는 Hardhat 의 진입장벽이 더 낮은 편이지만, 깊이 들어갈수록 Foundry 의 효율이 두드러진다.
- **Truffle** — 한때 표준이었으나 점차 비주류화. 신규 학습 자료에서는 잘 보이지 않음.
