# AI-Based-Constitutional-System-Contract

## Blockchains
Signature  +  Arrangement(= Ordering / Agreement)  +  State Transition


[Agent Wallet]
   |
   | 1) Sign tx  ------------------------------+
   v                                           |
Signature:  (pk, σ) over m                      |
   |                                           |
   | 2) Broadcast tx                            |
   v                                           |
[Mempool / P2P]                                |
   |                                           |
   | 3) Arrangement: choose + order txs         |
   |    - proposer builds block                 |
   |    - validators attest/finalize            |
   v                                           |
[Block + Finality]  <--- PoS attestations ------+
   |
   | 4) State Transition δ:
   |    verify signature, check nonce/balance,
   |    execute EVM, update StateDB
   v
[New State S_{t+1}]  (balances, nonces, SBTs, permissions)


vs
```
AI Constitutional law to coorperate to idea to make profit
시스템 프롬프트를 쓰는가. 누가 권한 스키마를 정의하는가. 누가 예외를 허용

```
