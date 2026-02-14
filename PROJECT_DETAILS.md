# Cancel Police - Tier-2 Architecture Spec

## Overview
Cancel Police is a decentralized social moderation game where users stake $CANCEL tokens to report, investigate, and vote on controversial on-chain behavior. Think crypto court meets degen Twitter drama — report bad actors, serve on juries, and get paid for accurate whistleblowing. The guilty get CANCELLED; false accusers lose their stake.

## Market Opportunity
- On-chain reputation: Emerging $2B+ market need
- Rug pulls cost users $1.1B in 2023 alone
- No decentralized "accountability layer" exists
- Target: CT sleuths, ZachXBT followers, on-chain investigators, drama enjoyers

## Core Mechanics

### 1. The Report System
- **File a Report**: Stake $CANCEL to accuse a wallet/contract of misconduct
- **Report Types**:
  - 🚨 RUG PULL — Project abandoned with funds
  - 🐍 INSIDER TRADING — Suspicious pre-launch accumulation
  - 💀 HONEYPOT — Contract designed to trap buyers
  - 🎭 IMPERSONATION — Fake project/team identity
  - 📉 PUMP & DUMP — Coordinated manipulation
- **Evidence Required**: On-chain proof, screenshots, transaction links
- **Stake Amount**: Scales with severity (min 100 $CANCEL for minor, 10,000 for major)

### 2. $CANCEL Token
- **Utility token** for all platform actions
- **Bonding curve**: apps.fun SDK integration
- **Earn via**: Successful reports, jury duty, community bounties
- **Spend on**: Filing reports, appeals, reputation boosts
- **Deflationary**: 10% of loser stakes burned on verdict

### 3. Jury System
```
TRIAL MECHANICS:
┌─────────────────────────────────────────────────────┐
│  Report Filed → 24h Evidence Period                 │
│  Evidence Lock → Random Jury Selection (7 jurors)   │
│  Jury Deliberation → 48h Voting Window              │
│  Verdict: CANCELLED (>66%) or ACQUITTED (<66%)      │
│  Rewards/Penalties Distributed                      │
└─────────────────────────────────────────────────────┘
```
- **Jury Selection**: Random from qualified token holders (min 1,000 $CANCEL staked)
- **Jury Stake**: Jurors stake 100 $CANCEL to vote (prevents spam)
- **Majority Reward**: Jurors voting with majority split 10% of loser pool
- **Minority Penalty**: Jurors voting against majority lose 50% of their jury stake

### 4. Verdict Outcomes

**CANCELLED (Guilty)**
- Wallet flagged in on-chain registry (queryable by other dApps)
- Reporter receives 50% of their stake back + bounty from platform treasury
- Accused's reputation score permanently damaged
- Optional: Community "shame board" listing

**ACQUITTED (Not Guilty)**
- Reporter loses 100% of staked $CANCEL
- 50% burned, 50% to platform treasury
- Accused can counter-report for DEFAMATION (bonus bounty)
- Reporter's accuracy score decreases

### 5. Appeals Process
```
APPEAL TIERS:
┌─────────────────────────────────────────────┐
│  Level 1: 7 jurors   (initial verdict)      │
│  Level 2: 15 jurors  (500 $CANCEL fee)      │
│  Level 3: 31 jurors  (2,000 $CANCEL fee)    │
│  Level 4: 63 jurors  (10,000 $CANCEL fee)   │
│  Supreme Court: DAO vote (final, 100k fee)  │
└─────────────────────────────────────────────┘
```
- Either party can appeal within 72h of verdict
- Appeal fee goes to jury pool if appeal fails
- Higher levels require larger jury pools (more decentralized)

### 6. Bounty System
- **Platform Bounties**: Treasury funds investigations into known scams
- **Community Bounties**: Users can pool $CANCEL to incentivize reports
- **Accuracy Bonuses**: Reporters with >80% conviction rate get 2x bounties
- **Sleuth Streaks**: Consecutive successful reports = escalating multipliers

## Tier System

| Tier | Requirement | Benefits |
|------|-------------|----------|
| **Citizen** | Hold 100 $CANCEL | File basic reports, view trials |
| **Watchdog** | 5 successful reports | 10% fee discount, early evidence access |
| **Detective** | 25 successful reports | Jury eligibility, 25% fee discount |
| **Judge** | 100 successful reports OR 500 jury votes | Create bounties, priority jury selection |
| **Chief Justice** | Top 10 leaderboard | Revenue share, veto power on appeals, governance |

## Reputation System

### Wallet Scores
- **Clean**: No reports or all acquitted
- **Suspicious**: 1-2 unresolved reports
- **Flagged**: 1+ CANCELLED verdict (queryable on-chain)
- **Notorious**: 3+ CANCELLED verdicts (permanent blacklist)

### Reporter Scores
- **Accuracy Rate**: Successful / Total reports (%)
- **Impact Score**: Total value of scams exposed
- **Credibility Tier**: Based on accuracy + volume
- Public leaderboards for top investigators

## Technical Architecture

### Smart Contracts (Solidity/EVM)
```
CancelToken.sol        - ERC-20 with burn mechanics
ReportRegistry.sol     - Store reports, evidence hashes
JuryPool.sol           - VRF jury selection, voting
VerdictOracle.sol      - Finalize verdicts, distribute rewards
ReputationLedger.sol   - On-chain reputation scores
AppealsCourt.sol       - Multi-tier appeal logic
Treasury.sol           - Bounty pool, fee distribution
```

### Frontend Stack
- Next.js 14 + TypeScript
- RainbowKit + wagmi for wallet connection
- Real-time trial updates via WebSocket
- Evidence viewer with transaction explorer integration
- Courtroom UI with judge/jury theming

### Backend Services
- Node.js API for report aggregation
- PostgreSQL for off-chain evidence metadata
- Redis for live voting tallies
- The Graph for on-chain indexing
- IPFS for evidence storage (immutable)

### Integrations
- **On-chain analysis**: Integrate with Arkham, Nansen for auto-evidence
- **Social proof**: Link Twitter/Discord for reporter identity
- **Dapp ecosystem**: API for other projects to query reputation

## Revenue Model
1. **Report fees**: 5% platform fee on all stakes
2. **Appeal fees**: Escalating fees for higher courts
3. **API access**: Premium reputation queries for dApps
4. **Bounty cuts**: 10% of successful bounty payouts
5. **Trading fees**: 1% buy/sell on $CANCEL

## Go-to-Market
1. **Phase 1**: Launch with 10 high-profile historical rug cases as "cold cases"
2. **Phase 2**: Onboard CT investigators (ZachXBT community, Rekt.news readers)
3. **Phase 3**: Partner with wallets/dApps to display reputation scores
4. **Phase 4**: DAO governance for platform rules and bounty allocation

## Viral Mechanics
- **Drama feed**: Real-time trial updates, verdict announcements
- **Share verdicts**: Embed-ready verdict cards for Twitter
- **"Cancel" memes**: Built-in meme generator for CANCELLED wallets
- **Leaderboards**: Top investigators, most dramatic trials
- **Prediction markets**: Side bets on verdict outcomes (future feature)

## Risk Mitigation
- **Sybil resistance**: Minimum stake requirements, reputation gating
- **Brigading prevention**: Random jury selection, stake requirements
- **False reports**: Heavy penalties for repeated failed reports
- **Legal**: Clear disclaimers — social game, not legal system
