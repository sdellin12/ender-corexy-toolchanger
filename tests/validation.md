# Validation plan
All tests pending. Record date, hardware/firmware revision, conditions, raw measurements and pass/fail.
1. Inspect electrical ratings, grounding, fusing, strain relief, connectors and power budget; qualified review before energizing modified wiring.
2. Verify homing and travel limits at low speed, then probe repeatability, heater sensor mapping and thermal protection.
3. Validate single-tool calibration and baseline print.
4. Cold docking: verify tool presence, collision-free travel and safe abort on failed pickup; target 100 cycles before hot testing.
5. Hot two-tool changes: supervised, verify offsets, ooze, priming and standby temperature; target 500 consecutive successful changes before expansion.
6. Measure median and p95 mechanical and complete exchange times, waste mass and print defects. Mechanical target <10 s, provisional.
7. Test safe failure handling without defeating protection; no unattended operation until validated.
