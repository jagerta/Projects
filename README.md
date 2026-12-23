# Airport Building IoT Intrusion Detection System

A hybrid intrusion detection system (IDS) for BACnet/IP and MQTT building-automation traffic, evaluated on a simulated three-terminal airport network. It combines five protocol-aware rules with per-device-role anomaly detectors (Isolation Forest and a z-score baseline).

This is the code for the MS project *Hybrid Intrusion Detection for Airport Building IoT Networks* by Taylor Jager (advisor: Dr. Samah Mansour). The written report describes the design, experiments and results in full. This README covers running the code and summarizes what it does.

## Quick start

Requires Python 3 (developed and tested on 3.13).

```bash
pip install numpy pandas scikit-learn matplotlib psutil
```

`psutil` is only used by the memory measurement in `benchmark.py` on Windows. On Linux and macOS it is optional.

Run the stages in order from the project folder (use `python` or `python3`, whichever your system has):

```bash
python sim.py          # simulate 14 days of traffic with 96 injected attacks  -> data/
python train.py        # fit baseline and models on days 0-9, calibrate on day 10 -> data/model.pkl
python evaluate.py     # detection results on days 11-13                        -> results/eval.json
python benchmark.py    # CPU, latency and memory overhead (takes a few minutes) -> results/benchmark.json
python figures.py      # figures 1-3 (needs eval.json and benchmark.json)       -> figures/
python demo.py 13      # alert console for one test day, plus figure 4          -> figures/fig4_timeline.png
```

Everything is seeded, so reruns reproduce the numbers below. The `data/` folder is large and is not included in the download. `sim.py` regenerates it.

## Files

| File | Purpose |
|---|---|
| `sim.py` | Message-level simulator: 3 terminals, 138 IoT devices plus a BMS server, an MQTT broker and an operator workstation. Daily traffic pattern, benign noise (reboots, operator sessions, a technician laptop on test days) and attack injection. |
| `ids.py` | The IDS: protocol-aware window features, five rules (R1-R5), Isolation Forest and z-score detectors per device role, and an alert sink. |
| `train.py` | Learns the baseline (value statistics, known communication edges), trains per-role models and sets alert thresholds on the validation day. |
| `evaluate.py` | Scores days 11-13 and computes detection, false alarms, time to detect, the trade-off sweep and the feature ablation. |
| `benchmark.py` | Replays one attack day through the IDS and measures time per message, throughput, CPU at real-time load and memory. |
| `figures.py` | Figures 1-3: detection by attack type, detection versus false alarms, overhead. |
| `demo.py` | Runs the IDS over one day and prints alerts as they would appear to an operator. |
| `results/` | Saved outputs: `eval.json`, `benchmark.json` (Windows PC), `benchmark_linux.json`, `memory.json`, `demo_console.txt`. |
| `figures/` | `fig1_detection_by_type.png`, `fig2_tradeoff.png`, `fig3_overhead.png`, `fig4_timeline.png`. |

## How the IDS works

1. **Collection.** The IDS reads protocol-parsed message records `(time, source, destination, message type, object or topic, value, size)`, as a tap at the IoT gateway would produce them. Packet capture is not implemented.
2. **Feature extraction.** Messages are grouped per source into 30-second tumbling windows. Each window yields 13 features: message count, distinct destinations, distinct objects or topics, counts of commands, reads, telemetry and control messages, minimum inter-arrival time, mean size, the largest value deviation from the learned baseline (per object and 3-hour time-of-day bucket), the number of new communication edges, and the sine and cosine of the hour.
3. **Hybrid detection.**
   - Rules (per message): R1 command from a source other than the BMS or operator workstation; R2 device not in the inventory; R3 setpoint outside its safe range; R4 more than 150 messages in 10 seconds from one source; R5 identical command repeated within 120 seconds.
   - Anomaly detectors (per window): Isolation Forest (100 trees, subsample 256, untuned) and a z-score baseline (largest absolute z-score over the first 11 features). One model per device role, plus a pooled model for unknown sources and small roles. Thresholds follow an alert budget: about 2 windows per role would alert on a normal validation day.
4. **Alerting.** All detectors write to one log. Alerts from the same source and detector within 60 seconds are merged, and each anomaly alert names the feature that deviates most from normal.

## Experiment

- Days 0-9: normal traffic (training). Day 10: normal (threshold calibration). Day 11: normal test day. Days 12-13: test days with 96 attacks, 48 per day, in separate 20-minute slots.
- Attacks (24 each): configuration change, rogue device, command replay and command-burst denial of service, each with several variants.
- An attack counts as detected when an alert from a source involved in it falls between its start and 30 seconds after its end. A false alarm is an incident (alerts from one source within 60 seconds merged) that matches no attack. False alarms are reported per day, averaged over the three test days.

## Results

Operating point: alert budget of 2 windows per role per day.

| Configuration | Attacks detected | False alarms per day | Alert precision | Median time to detect |
|---|---|---|---|---|
| Rules only | 70.8% | 2.0 | 91.9% | 0 s |
| Z-score only | 96.9% | 12.3 | 71.5% | 15.7 s |
| Isolation Forest only | 60.4% | 16.3 | 54.2% | 15.8 s |
| **Rules + Z-score** | **100%** | 12.3 | 72.2% | 0.5 s |
| Rules + Isolation Forest | 88.5% | 16.3 | 63.4% | 0 s |

- Rules alone miss the attacks that look legitimate to a signature: subtle in-range configuration changes, cloned sensor identities and replays of distinct commands. The z-score baseline catches these.
- Rules alert at the offending message. Anomaly alerts arrive when a window closes, so their median is about 15 seconds.
- Protocol-aware features raised Isolation Forest detection from 42.7% (6 generic flow features) to 60.4% (13 features), with false alarms of 11.7 and 16.3 per day.
- Window-level ranking: z-score ROC AUC 0.996 and average precision 0.878; Isolation Forest 0.945 and 0.251.

### Overhead

Replaying day 12 (554,903 messages) in one Python process on a Windows PC:

| | Rules only | Full IDS (rules + both detectors) |
|---|---|---|
| Time per message | 1.8 µs | 143.4 µs |
| Throughput | 555,507 msg/s | 6,974 msg/s |
| CPU at real-time load (one core) | 0.001% | 0.09% |
| 99th percentile per message | 3.3 µs | 9.0 µs |

Model scoring runs once per 30-second window and stalls the message path for about 31-33 ms. Runtime state is about 1 MB and the stored models are about 8 MB. Average offered load is 6.4 msg/s and the largest simulated flood is 300 msg/s, so throughput leaves about 23 times headroom. A Linux cloud machine gave about 8,800 msg/s (`results/benchmark_linux.json`), so absolute speed depends on the CPU.

## Limitations

- **Simulated data.** Traffic is message-level, with no real BACnet or MQTT stacks, packet loss, jitter or encryption, and the attacks were written by the same author as the detectors. The relative comparisons and the design are the contribution. Absolute numbers will not transfer to a real airport, and the 100% figure is best read as an upper bound.
- **The z-score baseline outperforming Isolation Forest is partly a property of this setup.** The injected attacks change count and novelty features by large factors, which a per-role z-score catches easily. Isolation Forest was used untuned because no labeled validation attacks were held out.
- **Small sample.** 24 attacks per type, one random seed, one run, no confidence intervals.
- **Hand-set rules.** The thresholds for R3-R5 were set from knowledge of the simulated environment, not tuned on the test attacks.
- **False alarms.** About 12-16 per day may be too many for an operations team. The alert budget trades them against detection (`figures/fig2_tradeoff.png`). The causes of the anomaly detectors' false alarms were not analyzed. The rules' only false alarms came from the unlisted technician laptop.
- **Scope.** BACnet/IP and MQTT only (Modbus is not implemented). Attacks are isolated in separate slots, and multi-stage campaigns are not modeled.
- **Overhead** was measured in one Python process on one machine.

## Future work

Validate on real BACnet and MQTT captures; tune the anomaly models on a labeled validation set and compare alternatives to Isolation Forest; add Modbus and multi-stage campaigns; move model scoring off the message path and add an operator dashboard; repeat the evaluation over several seeds with confidence intervals.
