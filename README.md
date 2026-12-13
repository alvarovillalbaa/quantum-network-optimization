# QC-03 · Quantum network optimization

[Quantum lab](https://github.com/alvarovillalbaa/quantum) · [Study results](https://github.com/alvarovillalbaa/quantum/blob/main/docs/synthesis/findings.md)

The coordinator combines [pass yields](https://github.com/alvarovillalbaa/satellite-quantum-links) with [signature costs](https://github.com/alvarovillalbaa/post-quantum-authentication). [Resource estimation](https://github.com/alvarovillalbaa/quantum-resource-estimation) and [autonomous science](https://github.com/alvarovillalbaa/autonomous-science) use the resulting service scores.

Run `python3.12 -B -m unittest discover -s tests/unit` from this repository for its unit tests.

Can one terminal serve more demand by accounting for authentication time?
The [protocol](https://github.com/alvarovillalbaa/quantum/blob/main/docs/hypotheses/optics-v1.md) fixes the service model.
A schedule chooses one of three stations per opportunity. A release delivers
the published bits for that entire pass when the sky is clear and the two
signatures fit within the remaining time. Demand caps apply separately.

[The planner](network.py) maximizes forecast value over paths of one to three
opportunities. For each prospective step it caps available bits at remaining
demand and weights them by clear probability raised to a selected exponent.
Later decisions use expected remaining demand. The planner executes the first
choice and updates demand from observed deliveries. The delay-blind arm can
select a late contact but receives zero for the missed delivery. Both planners
must pay the same authentication costs.

The [frozen settings](https://github.com/alvarovillalbaa/quantum/blob/main/evaluation/docs/results/optics-v1/freeze.json)
selected three steps and squared probabilities. Compare the
[confirmation](docs/results/optics-v1/confirm.json) and
[replication](docs/results/optics-v1/replicate.json) with the one-step
probability-weighted greedy control. The oracle can see all future events.

The [second study](bellman.py) branches separately on successful and failed
delivery for every choice, then takes the best expected remaining service.
Its exact optimum assumes truthful forecasts and independent future
opportunities. See the [challenge results](docs/results/optics-v2/renewal.json).
Study partial forecast error next, between accurate and inverted probabilities.

From QUANTUM run `python3.12 -B scripts/check.py` and
`python3.12 -B evaluation/audit.py`.
