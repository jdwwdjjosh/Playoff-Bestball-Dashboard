# Best Ball Board

Open index.html in a recent desktop browser and choose **Try sample pods** or **Open pods CSV**. The demo uses fictional players. Open Portfolio data to replace the current portfolio or import optional contest benchmarks. Refreshing clears edits.

## Hosting

Copy index.html to the root of a GitHub Pages publishing source. It is self-contained and requires no build, API key or server application. For a local preview, run `python -m http.server 8000` inside the extracted folder and visit http://localhost:8000. Enable JavaScript and blob workers. Keep real exports, forecasts, screenshots and private notes out of the repository. The dashboard makes no network requests for user data and uses no persistent storage.

## Import contract

Use one UTF-8 comma-delimited file for a single week and round, with one row per rostered player, including every opponent and bench player. Columns can appear in any order. Required headers are

```
contest,entry_fee,round_name,scoring_week,pod_id,pod_teams,advancing_per_pod,team_id,is_my_team,draft_slot,expected_advance_rate,expected_round_points,sleeper_id,player_name,position,player_projection,player_status
```

- Identify your teams with 1 and opponents with 0. Repeat team and pod values consistently. Use probability fractions from 0 to 1. Multiple own teams can share a pod.
- Use QB, RB, WR or TE. Match stable player IDs, names, statuses and half-PPR projections across all pods. Supply nfl_team for correlation, username for display, and player_week_points for completed games. Optional team_week_points, pod_rank and team_round_points populate My teams.
- The default platform is Underdog with 18 players. For normalized DraftKings data set platform to DraftKings and provide 20 players. For DraftKings modeling add dk_proj with pre-bonus full-PPR estimates. Keep player_projection in half PPR. Raw DraftKings standings and wide sheets require conversion. Use distinct contest names across platforms when comparing contest benchmarks.
- Standard lineups only. Pregame projections must be 0–40 for UPCOMING players. NO_GAME, OUT, INACTIVE and BYE start at zero. FINAL and COMPLETED use recorded half-PPR points. Live games and completed DraftKings scores disable simulations. Ownership and team views remain usable.
- Optional benchmark headers are contest,player,field_exposure_pct,field_advance_pct. Match names exactly. Use 0–100 percentages. A blank means unknown.

## Interpretation

The leverage board uses the export and optional manual odds. Threat weights use opponent p × (1 − p), preserving each own slot. The scenario model runs separately. It scores each player once per trial across all pods, with shared NFL team factors, position-specific scoring distributions and random tie breaks. The model starts one QB, two RB, three WR, one TE and one extra RB, WR or TE. It awards the declared number of spots per pod. DraftKings points use proportional projection scaling and approximate bonuses. Scores of zero can fill empty slots. No opposing-team correlation, live injury feed, provider consensus, automatic teammate redistribution or payout schedule is supplied.

Compare the Model and Scenario columns using the same seeded 100,000 trials. Slider previews use 6,000. Enter conditional gross payouts under Optional prize estimates to calculate gross prize EV. The export's team_ev field is ignored because its payout scope may differ. Estimates depend on input quality and model assumptions.

## Quick check

The example has two entries, two pods and eight teams. Check that exactly 0, 1 and 2 sum to 100% within rounding. Toggle a projected player OUT and reset. The initial results should return. Select one contest to reduce the distribution to 0 and 1. Check the player chart and opponent rosters before sharing a deployment.
