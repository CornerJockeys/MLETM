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

### FFA Elo

Use verified individual finishes and opponent ratings. The MLETM reference lives in `bot/scrims/src/services/elo-formula.ts` and `elo-batch.ts`. Compare its behavior with the approved MLE rating policy before selecting constants. The existing prototype has a decaying K-factor; the MLE design should avoid Zenith's intentional early-season volatility. Do not adopt Zenith's weights by default.

Keep the FFA calculation as a design reference. Decide whether a rating update occurs per round or per completed scrim, how to handle ties and DNFs, and whether to normalize comparisons. No weights are approved here. Use pre-update ratings consistently within each update and retain a correction trail.

### Performance and salary

A salary defines a provisional expected time for each map. More verified appearances on that map can imply a faster expected time, with improvement bounded over time. Use the same timing basis and comparable conditions. A score of 50 can mean meeting the target. It is a proposed reference point, not an observed population average.

| Input | Purpose |
| --- | --- |
| Salary | Starting expected performance |
| Map and verified appearances | Map-specific expectation and familiarity |
| Verified times and finishes | Observed performance |
| Match or scrim | Matches carry greater salary weight under approved MLE rules |

Keep time-based performance, competitive Elo, proposed salary and published salary distinct. Define the improvement curve and score scale as versioned policy. The examples discussed so far are illustrative. Freeze benchmark versions during evaluation periods, avoid retroactive changes, and mark insufficient evidence explicitly. Do not infer practice hours from results. Check for incentives to avoid maps, for double counting, and for salary oscillation.

Salary adjustments should reflect sustained verified performance. Set the match/scrim weighting, review cadence, rounding, caps, division progression and correction rules with MLE before enabling automatic publication. Preserve the source inputs and reasons for each approved change.

### Scrims and matches

Prototype four-player queue formation, individual check-in, map selection based on recent play history, replay intake and placement validation. Record results once and support retries, disputes and corrections. Define scheduled match scoring, ratification, NCPs and standings separately from individual scrims.

The initial requirements described ten scrims worth three points each. Existing MLETM documentation describes five points per completed scrim and a 30-point threshold. Resolve this discrepancy with league staff before adopting an eligibility policy.

## Build sequence

| Slice | Prototype in MLETM | Kinetic integration gate |
| --- | --- | --- |
| Identity and roles | Shared MLEID mapping, dual-game fixtures, permission tests | Verified linking and cross-game isolation |
| Maps and queues | Map catalog, history-based selection, four individual slots | Deterministic selection, check-in and recovery tests |
| Replay validation | Representative replay fixtures, account/map matching, review cases | Reliable parsing and duplicate protection |
| Placement and Elo | COTD/trophy previews, FFA simulations, independent policy tests | Approved inputs and formulas with reproducible outputs |
| Salary and eligibility | Versioned expectations, weighted evaluation, audit history | Approved thresholds, corrections and dry-run review |
| Matches and reporting | Match scoring, ratification, NCPs, public export contracts | End-to-end test and compatible Evidence output |

For each slice, document the contract, write unit and integration tests, run a dry run with synthetic data, and record unresolved policy choices. Use authorized representative data when available. Review behavior with league staff before porting the design to Kinetic's Go/PostgreSQL architecture. Preserve RL regression tests and keep experimental writes isolated.

## Open decisions

- Final placement weights and COTD evidence window
- FFA update cadence, K-factor and tie/DNF treatment
- Salary-to-time curves and map familiarity progression
- Match versus scrim weights and minimum evidence for salary changes
- Eligibility points, rankout rules and salary publication cadence
- Which Discord, moderation and Evidence contracts are retained at cutover

## Acceptance

A feature is ready for integration when its policy is reviewed, test cases cover normal and exceptional inputs, retries and corrections are understood, and its data ownership is documented. Kinetic integration should be a separate reviewed change for each approved slice.
