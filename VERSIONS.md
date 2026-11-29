# Version ledger - new ESP32-S3 TTS model
Gates: size <=5.5 MB int8 | WER t1 <=2%, t3 <=2%, t4 <=3% | no hangs |
Rusty listen = final keeper gate.

| Version | Change (one lever) | Size | WER t1/t3/t4 | Verdict |
|---|---|---|---|---|
| v1 | Full data (8,749 sentences, 11.75 h Kokoro) + full recipe 104,737 steps | 4.79 MB int8 (measured pack) | 0.00 / 0.00 / 1.37 | NOT KEEPER: test2 money fail ($1,249.50 garbled), UK phone grouping lost, 14/03 read as slash; speed gate open (fp32 proxy 0.77-3.04x, int8 emulation unmeasured). Prose word-perfect on t1+t3. |
