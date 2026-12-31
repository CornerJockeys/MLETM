# MLE TM design for future Kinetic integration

## Purpose and scope

Use MLETM as the development and testing workspace for individual Trackmania league features. Integrate each feature into Kinetic only after its rules, contracts, tests and failure cases are understood. This document records the design direction. It does not authorize production deployment or change Kinetic.

## Architecture and ownership

- Kinetic is the intended long-term home for league operations. Reuse its games, leagues, skill groups, users, game-specific players, scoped roles, rosters and scheduling.
- MLETM is the working environment for feature prototypes, fixtures, simulations and policy review. Keep experimental calculations isolated from production salary, rating and eligibility records.
- A person retains one MLEID across RL and TM. Link one Kinetic user to separate game-specific player profiles and provider accounts. Verify existing MLEID mappings and resolve conflicts before import.
- Use Kinetic game and league IDs to distinguish Foundation, Academy, Champion, Master and Premier where applicable. Display game-qualified names when useful. Reuse FM, GM, AGM and Captain role identifiers with the relevant hierarchy scope. Test cross-game access boundaries.
- Individual TM scrims use player IDs, not franchise teams. Free agents may queue subject to league rules. Preserve RL's team-based workflow.
- Use existing MLE Discord and Evidence systems. Coordinate compatible commands, permissions and public exports with their maintainers. Warden remains the moderation authority; suspension enforcement needs an approved integration.
- Zenith provides design experience and concepts only. Write original implementations and tests. Do not copy Zenith source, assets or league data.

## Feature decisions

### Initial placement

Use COTD division placements and trophy points as separate signals. Capture source, account identity, observation time, the selected COTD window and its completeness. Review missing, stale or conflicting evidence. Set weights, minimum samples and division boundaries using MLE policy and a reviewed sample. Production values remain open.

### FFA Elo — next-season baseline

Use MLE's Elo-versus-Elo approach as the starting point. Develop original TM-specific adjustments for individual FFA placements and any approved performance or margin signals. Preserve the existing distinction between matches and scrims, with matches carrying more weight.

The MLETM prototype in `bot/scrims/src/services/elo-formula.ts` and `elo-batch.ts` provides a reference for individual finishes and opponent ratings. Review it against the MLE Elo service before adopting its behavior. Do not inherit Zenith's weights or intentional early-season volatility. Verify whether any existing K-factor decay is appropriate for MLE.

The first season on the new backend should establish a benchmark. Record formula versions, inputs, rating changes and corrections so staff can evaluate the results. Tune the implementation when evidence warrants it. The initial formula is a testable policy, not a permanent commitment.

### Salary and deferred expected-time model

Start with MLE's salary approach as the reference. The existing Elo service uses the lowest and highest valid Elo over the last 14 days and current Elo to calculate salary Elo, then looks up salary by division. Evaluate that approach for TM and document any approved differences.

| Input | Initial direction |
| --- | --- |
| Opponent Elo and verified FFA results | Core rating inputs |
| TM performance or margin adjustments | Design and test original MLE TM rules |
| Match or scrim | Matches carry greater weight |
| Salary Elo and division | Salary lookup and rankout policy |
| Expected times by salary and map experience | Deferred for the first season |

The proposed time model remains a future research idea. Do not use expected times, a 50-point time score or map-experience curves in the initial Elo or salary calculation. Verified times may still be retained for results and later analysis.

Keep competitive Elo, proposed salary and published salary separate. Record the policy version and source inputs for each change. Validate rounding, caps, rankouts, corrections and publication cadence with MLE. Compare the first season's outcomes before deciding whether any additional model is useful.

### Scrims and matches

Prototype four-player queue formation, individual check-in, map selection based on recent play history, replay intake and placement validation. Record results once and support retries, disputes and corrections. Define scheduled match scoring, ratification, NCPs and standings separately from individual scrims.

The initial requirements described ten scrims worth three points each. Existing MLETM documentation describes five points per completed scrim and a 30-point threshold. Resolve this discrepancy with league staff before adopting an eligibility policy.

## Build sequence

| Slice | Prototype in MLETM | Kinetic integration gate |
| --- | --- | --- |
| Identity and roles | Shared MLEID mapping, dual-game fixtures, permission tests | Verified linking and cross-game isolation |
| Maps and queues | Map catalog, history-based selection, four individual slots | Deterministic selection, check-in and recovery tests |
| Replay validation | Representative replay fixtures, account/map matching, review cases | Reliable parsing and duplicate protection |
| Placement and Elo | COTD/trophy previews, FFA simulations and MLE-style Elo policy tests | Reviewed baseline with reproducible outputs |
| Salary and eligibility | Salary Elo lookup, match/scrim weighting, audit history | Approved thresholds, corrections and dry-run review |
| Matches and reporting | Match scoring, ratification, NCPs, public export contracts | End-to-end test and compatible Evidence output |

For each slice, document the contract, write unit and integration tests, run a dry run with synthetic data, and record unresolved policy choices. Use authorized representative data when available. Review behavior with league staff before porting the design to Kinetic's Go/PostgreSQL architecture. Preserve RL regression tests and keep experimental writes isolated.

## Open decisions

- Final placement weights and COTD evidence window
- FFA update cadence, K-factor and tie/DNF treatment
- TM-specific Elo adjustments and match/scrim factors
- Whether MLE's 14-day salary Elo and division thresholds should carry over unchanged
- Minimum evidence and salary review cadence
- Expected-time curves and map familiarity progression remain deferred
- Eligibility points, rankout rules and salary publication cadence
- Which Discord, moderation and Evidence contracts are retained at cutover

## Acceptance

A feature is ready for integration when its policy is reviewed, test cases cover normal and exceptional inputs, retries and corrections are understood, and its data ownership is documented. Kinetic integration should be a separate reviewed change for each approved slice.
