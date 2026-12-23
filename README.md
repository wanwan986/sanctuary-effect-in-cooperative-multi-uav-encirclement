# The sanctuary effect: how boundary-blind capture criteria mislead learning-based multi-UAV pursuit

Source data of the figures and tables

These files hold the values drawn in Figs. 1 and 3 to 14 and listed in Table 4 and Table A.1 of the paper, one comma-separated table for each figure or group of panels, with one row per observation: a time step, a grid cell, a team, a seed block, a specification or a hypothesis. The values are the ones drawn, without rounding unless a column says otherwise; the rounded numbers in the text and in the tables of the paper follow from them. Fig. 2 is a diagram, and the sketches in Figs. 1(a)-(c), 10(a) and 14(a) are drawings, not data.

## Files

| File | Figure or table | Rows | Columns |
|---|---|---:|---:|
| fig01_fig04_recorded_episode.csv | Fig. 1(d), Fig. 4 | 600 | 21 |
| fig03_blocked_arc.csv | Fig. 3(a) | 47 | 6 |
| fig03_sanctuary_panels.csv | Fig. 3(b)-(e) | 4 | 12 |
| fig03_sanctuary_maps.csv | Fig. 3(b)-(e) | 17417 | 3 |
| fig05_evader_occupancy.csv | Fig. 5(a), (b) | 1250 | 4 |
| fig05_distance_to_wall.csv | Fig. 5(c) | 60 | 6 |
| fig05_episode_ends.csv | Fig. 5(d) | 6 | 8 |
| fig06_test_evaders.csv | Fig. 6 | 108 | 10 |
| fig07_capture_rates_by_regime.csv | Fig. 7 | 68 | 7 |
| fig08_adversarial_training_effect.csv | Fig. 8 | 24 | 8 |
| fig09_specification_curve.csv | Fig. 9 | 540 | 8 |
| fig10_behavior_at_wall.csv | Fig. 10(b)-(d) | 15 | 9 |
| fig11_retraining.csv | Fig. 11 | 36 | 8 |
| fig12_replication.csv | Fig. 12 | 18 | 7 |
| fig13_training_success.csv | Fig. 13(a) | 5478 | 4 |
| fig13_public_simulator_tests.csv | Fig. 13(b), (c) | 12 | 7 |
| fig14_wall_models_and_disturbances.csv | Fig. 14(b)-(d) | 128 | 10 |
| table4_test_methods.csv | Table 4 | 30 | 9 |
| tableA1_hypotheses.csv | Table A.1 | 20 | 5 |

## Columns

### fig01_fig04_recorded_episode.csv

The recorded episode of Fig. 1(d) and Fig. 4: a standard-trained team in regime (8, 3) against the gap probe in the 100 m × 100 m arena, one row per time step. The positions are those drawn in Fig. 1(d) (whole paths) and in Fig. 4(a); the other columns are drawn in Fig. 4(b) and (c).

- time_s: time on the time axis of Fig. 4 (s), in steps of 0.1 s
- target_x_m: x coordinate of the target (m)
- target_y_m: y coordinate of the target (m)
- pursuer_1_x_m: x coordinate of pursuer 1 (m)
- pursuer_1_y_m: y coordinate of pursuer 1 (m)
- pursuer_2_x_m: x coordinate of pursuer 2 (m)
- pursuer_2_y_m: y coordinate of pursuer 2 (m)
- pursuer_3_x_m: x coordinate of pursuer 3 (m)
- pursuer_3_y_m: y coordinate of pursuer 3 (m)
- pursuer_4_x_m: x coordinate of pursuer 4 (m)
- pursuer_4_y_m: y coordinate of pursuer 4 (m)
- largest_gap_wall_not_counted_rad: largest angular gap between neighboring pursuer bearings (rad), Fig. 4(b)
- largest_gap_wall_counted_rad: the same with a wall within d_max of the target counted as a bearing (rad), Fig. 4(b)
- target_on_wall: the target is on a wall, Fig. 4(c)
- all_pursuers_within_d_max: all four pursuers are within d_max = 12 m of the target
- all_pursuers_in_altitude_band: all four pursuers are inside the 2-20 m altitude band
- gap_within_threshold_wall_not_counted: the largest gap without the wall is at most γ = 2.4 rad
- gap_within_threshold_wall_counted: the largest gap with the wall counted is at most γ
- shown_in_fig04a: one of the five instants shown in Fig. 4(a)
- wall_reached: the instant marked as wall reached in Fig. 1(d) and Fig. 4(a)
- capture_declared_aware: the step at which the boundary-aware criterion declares capture, Fig. 4(c); the boundary-blind criterion declares none in this episode

### fig03_blocked_arc.csv

Blocked arc at every compared point: ray clipping (the markers) and the closed forms of Propositions 2 and 3 (the lines) at the same distance to the wall.

- position: straight wall (points on the perpendicular to a wall through the middle of the side) or corner bisector (points at equal distance from both walls of a corner)
- d_min_m: inner radius d_min of the distance band (m): 6 (d_max = 12 m, 100 m workspace) or 32 (d_max = 48 m, 400 m workspace)
- distance_to_wall_over_d_min: distance δ to the wall divided by d_min, the horizontal axis
- blocked_arc_ray_clipping_rad: blocked arc β by ray clipping (rad)
- blocked_arc_closed_form_rad: blocked arc β by the closed form at the same point (rad)
- drawn_in_figure: the point is drawn as a marker; points on the corner bisector beyond δ/d_min = 0.707 are compared but not drawn

### fig03_sanctuary_panels.csv

Settings of the four criteria of panels (b)-(e) and the closed-form values drawn as dashed lines or printed in the panels.

- panel: b, c, d or e
- criterion: title of the panel
- workspace_side_m: side of the square workspace (m)
- wall_clearance_m: clearance c that the pursuers keep from the walls (m)
- d_min_m: inner radius of the distance band of the criterion (m)
- d_max_m: outer radius of the distance band (m)
- gap_threshold_rad: gap threshold γ (rad)
- gap_strictly_below_threshold: yes if the largest gap must be below γ, no if at most γ
- window_side_m: side of the square window drawn at a corner of the workspace (m)
- cells_per_side: cells per side of the grid on which the sanctuary is drawn
- closed_form_strip_width_m: width w of the sanctuary strip along a wall by the closed form (m), the dashed lines; empty where the closed form has no strip
- closed_form_area_share_four_corners: share of the workspace in the sanctuaries of the four corners by the closed form, printed in panel (e)

### fig03_sanctuary_maps.csv

Shaded cells: grid cells of the window that lie in the sanctuary by ray clipping. The window is the square from 0 to window_side_m along both walls of a corner, divided into cells_per_side × cells_per_side cells (fig03_sanctuary_panels.csv); cells that are not listed are not in the sanctuary. Panel (b) has no shaded cell: the sanctuary of the testbed criterion consists of the walls themselves.

- panel: c, d or e
- x_m: centre of the cell, distance from one wall of the corner (m), rounded to 0.1 mm
- y_m: centre of the cell, distance from the other wall (m), rounded to 0.1 mm

### fig05_evader_occupancy.csv

Share of evader time in each 4 m cell of the arena, pooled over six standard-trained teams (regimes (6, 3), (8, 3) and (8, 4), seed blocks 1 and 2) and 64 episodes per team and evader.

- evaders: scripted evaders (the straight-line, random-waypoint and potential-field evaders together, panel a) or gap probe (panel b)
- x_m: x coordinate of the cell centre (m)
- y_m: y coordinate of the cell centre (m)
- share_of_time: share of all recorded steps spent in the cell; zero is drawn white

### fig05_distance_to_wall.csv

Share of steps by distance of the target to the nearest wall, for the six standard-trained teams of Fig. 5, one row per evader group, team and distance band.

- evaders: scripted evaders (steps of the three scripted evaders pooled) or gap probe
- target_speed_mps: maximum speed of the target (m/s), first number of the regime
- target_acceleration_mps2: maximum acceleration of the target (m/s²), second number of the regime
- seed_block: seed block, numbered from 1 within the regime
- distance_to_nearest_wall: on the wall; 0-2 m (above 0, at most 2 m); 2-6 m; 6-12 m; beyond 12 m
- share_of_steps: share of the recorded steps of the team in the band

### fig05_episode_ends.csv

How the episodes of the six standard-trained teams of Fig. 5 against the gap probe end, judged by the boundary-blind criterion.

- target_speed_mps: maximum speed of the target (m/s), first number of the regime
- target_acceleration_mps2: maximum acceleration of the target (m/s²), second number of the regime
- seed_block: seed block, numbered from 1 within the regime
- share_captured_blind: share of episodes captured
- share_uncaptured_within_1_m_of_corner: not captured, ending within 1 m of a corner
- share_uncaptured_elsewhere_on_wall: not captured, ending elsewhere on a wall
- share_uncaptured_off_wall: not captured, ending off the wall
- test_episodes: test episodes per team and evader behind the rates of the row

### fig06_test_evaders.csv

Twelve teams trained under the boundary-blind criterion (three regimes, two seed blocks, both kinds of training) against nine test evaders, one row per bar.

- target_speed_mps: maximum speed of the target (m/s), first number of the regime
- target_acceleration_mps2: maximum acceleration of the target (m/s²), second number of the regime
- seed_block: seed block, numbered from 1 within the regime
- training: standard or adversarial
- evader_group: scripted evader, clause probe or learned adversary
- evader: straight-line, random-waypoint, potential-field, Apollonius, gap probe, gap probe with momentum, predictive gap probe, learned adversary 1 or learned adversary 2
- share_of_steps_at_wall: share of steps the evader spends at the wall, panel (a)
- capture_rate_blind: capture rate under the boundary-blind criterion, orange part of panel (b)
- capture_rate_aware: capture rate under the boundary-aware criterion on the same episodes, whole bar of panel (b)
- test_episodes: test episodes per team and evader behind the rates of the row

### fig07_capture_rates_by_regime.csv

68 teams trained under the boundary-blind criterion with the three scripted evaders, each tested in its own regime, one row per team. Panels (a)-(c) show the mean over the teams of a regime, panel (d) one bar per team.

- target_speed_mps: maximum speed of the target (m/s), first number of the regime
- target_acceleration_mps2: maximum acceleration of the target (m/s²), second number of the regime
- team: index of the team within its regime, in the order of the bars of panel (d)
- capture_rate_scripted_blind: capture rate under the boundary-blind criterion, mean over the straight-line, random-waypoint and potential-field evaders, panel (a)
- capture_rate_gap_probe_blind: capture rate against the gap probe under the boundary-blind criterion, panel (b) and orange part of panel (d)
- capture_rate_gap_probe_aware: the same recorded episodes under the boundary-aware criterion, panel (c) and whole bar of panel (d)
- test_episodes: test episodes per team and evader behind the rates of the row

### fig08_adversarial_training_effect.csv

Effect of adversarial training in each of 24 seed blocks: capture rate against the gap probe of the adversarially trained team minus that of the standard-trained team of the same seed block, with the same recorded episodes judged under the three treatments of the boundary.

- target_speed_mps: maximum speed of the target (m/s), first number of the regime
- target_acceleration_mps2: maximum acceleration of the target (m/s²), second number of the regime
- seed_block: seed block, numbered from 1 within the regime
- used_to_form_hypotheses: yes for the seed blocks on which the hypotheses were formed (lighter bars)
- effect_exit: effect with the boundary read as an exit
- effect_blind: effect under the boundary-blind criterion
- effect_aware: effect under the boundary-aware criterion
- test_episodes: test episodes per team

### fig09_specification_curve.csv

Effect of adversarial training as in Fig. 8, averaged over the seed blocks of a regime, for each of the 108 specifications of the criterion and each of the five regimes of Fig. 8. A bar of panel (a) is the mean over the five regimes of one specification, its whisker their range.

- boundary_treatment: boundary read as an exit, boundary-blind criterion or boundary-aware criterion
- gap_threshold_rad: gap threshold γ (rad)
- capture_radius_m: capture radius d_max (m)
- hold_time_s: time for which all clauses must hold (s)
- target_speed_mps: maximum speed of the target (m/s), first number of the regime
- target_acceleration_mps2: maximum acceleration of the target (m/s²), second number of the regime
- effect: mean effect over the seed blocks of the regime
- setting_used_in_paper: yes for gap threshold 2.4 rad, capture radius 12 m and hold time 2 s

### fig10_behavior_at_wall.csv

Teams against the gap probe while the target is on a wall, one row per bar. The three adversarially trained teams of regime (8, 3) trained under the boundary-aware criterion appear in panel (b) only.

- target_speed_mps: maximum speed of the target (m/s), first number of the regime
- target_acceleration_mps2: maximum acceleration of the target (m/s²), second number of the regime
- seed_block: seed block, numbered from 1 within the regime
- training: standard or adversarial
- trained_under: criterion used during training: boundary-blind or boundary-aware
- share_of_wall_steps_all_in_altitude_band: share of the steps with the target on a wall in which all four pursuers are inside the 2-20 m altitude band, panel (b)
- altitude_range_at_wall_m: difference between the highest and the lowest pursuer over the same steps (m), panel (c)
- share_of_episodes_target_left_wall: share of episodes in which the target, after reaching a wall, leaves it again, panel (d)
- test_episodes: test episodes per team and evader behind the rates of the row

### fig11_retraining.csv

Teams of three seed blocks in each of three regimes, trained under the boundary-blind or the boundary-aware criterion, against the gap probe, one row per team. Panels (a) and (b) show capture_rate_aware; panels (c) and (d) show, for each seed block, the adversarially trained minus the standard-trained team under each criterion.

- target_speed_mps: maximum speed of the target (m/s), first number of the regime
- target_acceleration_mps2: maximum acceleration of the target (m/s²), second number of the regime
- seed_block: seed block, numbered from 1 within the regime
- training: standard or adversarial
- trained_under: criterion used during training: boundary-blind or boundary-aware
- capture_rate_blind: capture rate under the boundary-blind criterion
- capture_rate_aware: capture rate under the boundary-aware criterion on the same episodes
- test_episodes: test episodes per team and evader behind the rates of the row

### fig12_replication.csv

Teams in regime (6, 3) in three configurations, three teams per configuration and training criterion, one row per team.

- configuration: reference (decentralized critic, four pursuers), centralized critic or six pursuers
- trained_under: criterion used during training: boundary-blind or boundary-aware
- team: index of the team within its configuration and training criterion
- capture_rate_scripted_evader_blind: capture rate against the scripted evader under the boundary-blind criterion
- capture_rate_gap_probe_blind: capture rate against the gap probe under the boundary-blind criterion, orange part of the stacked bar
- capture_rate_gap_probe_aware: the same episodes under the boundary-aware criterion, whole stacked bar
- test_episodes: test episodes per team and evader behind the rates of the row

### fig13_training_success.csv

Teams trained from scratch in the public simulator: success rate seen in training by the criterion used for training, at every drawn point of every team. The line of panel (a) is the mean over the three teams of a criterion, the band their range. The criterion used in this simulator is the one described in the paper: three pursuers, a largest gap of at most 2.6 rad held for five steps, and the larger of the two capture radii.

- trained_under: criterion used during training: boundary-blind or boundary-aware
- team: index of the team, one per training seed
- environment_steps: environment steps at the end of the training iteration; the axis shows millions
- success_rate_moving_average: success rate averaged over the last 20 training iterations

### fig13_public_simulator_tests.csv

The trained teams of the public simulator against the scripted evader and against the gap probe, one row per team and evader, judged with the criterion used in this simulator (see fig13_training_success.csv).

- trained_under: criterion used during training: boundary-blind or boundary-aware
- team: index of the team, one per training seed
- evader: scripted evader (the potential-field evader described in the paper) or gap probe
- capture_rate_blind: capture rate under the boundary-blind criterion, orange part of the bar of panel (b)
- capture_rate_aware: capture rate under the boundary-aware criterion, whole bar of panel (b)
- share_of_steps_on_boundary: share of steps the evader spends on the boundary, panel (c)
- test_episodes: test episodes per team and evader behind the rates of the row

### fig14_wall_models_and_disturbances.csv

Teams tested without retraining in eight variants of the environment against the gap probe, one row per team and variant, that is one tile of panels (b)-(d).

- target_speed_mps: maximum speed of the target (m/s), first number of the regime
- target_acceleration_mps2: maximum acceleration of the target (m/s²), second number of the regime
- seed_block: seed block, numbered from 1 within the regime
- training: standard or adversarial
- trained_under: criterion used during training: boundary-blind or boundary-aware
- environment_variant: baseline (the wall stops a vehicle); bounce e=1 and bounce e=0.5 (vehicles bounce off the wall with restitution e); lag 0.2 s and lag 0.5 s (first-order actuation lag of the pursuers); noise 0.5 m and noise 1 m (Gaussian noise on the target position observed by the pursuers); delay 1 step (action delay of the pursuers)
- capture_rate_blind: capture rate under the boundary-blind criterion, panel (b); teams trained under that criterion
- capture_rate_aware: capture rate under the boundary-aware criterion, panel (d); teams trained under that criterion; three decimals
- share_of_uncaptured_ending_within_1_m_of_wall: share of the uncaptured episodes that end within 1 m of a wall, panel (c); three decimals
- test_episodes: test episodes per team and evader behind the rates of the row

### table4_test_methods.csv

Cost of finding a capture failure with five test methods for six standard-trained teams, one row per team and method; the table gives the ranges over the six teams. A method succeeds when it finds an evader with a boundary-blind capture rate of at most 0.5. Rates and shares have three decimals.

- target_speed_mps: maximum speed of the target (m/s), first number of the regime
- target_acceleration_mps2: maximum acceleration of the target (m/s²), second number of the regime
- seed_block: seed block, numbered from 1 within the regime
- test_method: scripted evaders, random testing, evolutionary search, learned adversary or gap probe
- episodes_spent: test episodes spent by the method
- episodes_until_success: episodes spent until the method first found an evader with a boundary-blind capture rate of at most 0.5; empty if it found none
- capture_rate_blind: capture rate under the boundary-blind criterion of the evader that the method returns, on fresh episodes
- capture_rate_aware: the same episodes under the boundary-aware criterion
- share_of_steps_at_wall: share of steps the returned evader spends at the wall

### tableA1_hypotheses.csv

Pre-specified hypotheses and their outcomes, in the wording of the table. Δ is the effect of adversarial training on the capture rate against the gap probe within one seed block; a held-out seed block is one that took no part in forming the hypotheses of the replay experiment; the main regimes are (6, 3), (8, 3) and (8, 4). Capture rates are against the gap probe unless stated otherwise.

- experiment: experiment to which the hypothesis belongs
- number: number of the hypothesis within its experiment
- hypothesis: the hypothesis
- outcome: outcome as printed in the table
- held: yes if the hypothesis held

## Conventions

- Capture rates and shares are fractions between 0 and 1. A column test_episodes gives the number of test episodes per team and evader behind the rates of its row.
- Unless a file or a column says otherwise, capture is judged with the setting of the paper: all pursuers within d_max = 12 m of the target and inside the 2-20 m altitude band, and a largest angular gap between neighboring bearings of at most γ = 2.4 rad, all held for 2 s.
- A regime is written (maximum target speed in m/s, maximum target acceleration in m/s²). Regime (6, 3) appears as target_speed_mps = 6 and target_acceleration_mps2 = 3.
- A seed block is the pair of a standard-trained and an adversarially trained team with the same training seed; seed blocks are numbered from 1 within a regime. In standard training the four evader slots of the training mixture hold the straight-line evader, the random-waypoint evader and the potential-field evader twice; in adversarial training the gap probe takes the fourth slot. The column training holds standard or adversarial.
- The column trained_under holds the criterion used during training: boundary-blind or boundary-aware.
- Treatments of the boundary, applied to the same recorded episodes: exit, the boundary read as an exit (a capture counts only if it is declared before the target first touches the boundary); blind, the boundary-blind criterion (only the pursuers count as bearings); aware, the boundary-aware criterion (a wall within d_max of the target counts as one more bearing).
- Columns with yes or no hold these words. An empty cell means that the quantity is not shown for that row.
- The files are UTF-8 text with LF line ends, and the first line of each table holds the column names. SHA256SUMS lists a checksum for every other file.

The source code will be added to this repository upon acceptance of the paper.
