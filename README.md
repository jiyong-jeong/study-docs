# Hardhat 학습 노트 — CryptoZombies 샘플

> Solidity / Hardhat 입문 단계에서 자주 쓰이는 학습 자료(CryptoZombies + Hardhat sample) 를 정리한 관찰자 시점 문서. 코드는 학습용 표준 예제 수준이며, 이 문서는 **그 도메인의 일반적인 셋업과 함정**에 초점을 둔다.

**카테고리:** Solidity 학습 환경 (Hardhat + TypeScript)
**스택:** Hardhat, Solidity, TypeScript, ethers
**눈여겨볼 지점:**
- TypeScript 기반 Hardhat 설정 (`hardhat.config.ts`)
- 표준 `contracts/` `scripts/` `test/` 트리 — 어떤 Hardhat 프로젝트에도 동일한 골격
- `.gitignore` 가 `node_modules/`, `.env`, `cache/`, `artifacts/`, `typechain*/`, `coverage*` 를 모두 제외 — 학습용 프로젝트에서도 반드시 확인해야 할 패턴

## 목차

- [아키텍처](./ARCHITECTURE.md)
- [배운 점](./LESSONS.md)
- [스택](./STACK.md)
