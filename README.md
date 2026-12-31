Admiral Yi Sun-sin's Naval Battle Simulation: Historical Experiment
===========================================================
v57.8, academic-only edition, one HTML file, in Korean, English and Japanese

이순신 장군 해전 시뮬레이션 : 역사 실험 — 박종평 (Park JP, Park Jong Paung)


About
-----
A browser program that rebuilds six of Admiral Yi Sun-sin's naval battles and runs controlled experiments on them: on the measured coastline, with a tide model, ship by ship. It is made for research and teaching. This release is the academic-only edition.

The six battles: Okpo 1592, Dangpo 1592, Busanpo 1592, Hansan 1592, Myeongnyang 1597, Noryang 1598.

The program is built to answer six questions.

- Where each battle was fought, read from the place clues in the sources and reported as an area, not a point.
- At what distance the fire that caused losses actually happened.
- Which factors moved the record most on the Joseon side.
- Which conditions on the Japanese side raised Japanese losses.
- What the crane-wing formation and the long snake formation changed.
- What the commander's decisions changed.


How to run it
-------------
1. Download haejeon_v57_8.html, about 19 MB.
2. Open it in a current browser, on a computer or on a phone.

Nothing is installed, and nothing is fetched while it runs. The coastline, the tide model, the ships, the six battles and the three reports are all inside that one file, so it works offline.

The interface follows the browser language and can be switched between Korean, English and Japanese inside the program.


What is in this repository
--------------------------
- haejeon_v57_8.html: the program, academic-only edition
- reports/academic-report-v57.8-ko.html: academic report, Korean
- reports/academic-report-v57.8-en.html: academic report, English
- reports/academic-report-v57.8-ja.html: academic report, Japanese

Each report is a self-contained HTML file with every figure inside it. Open it in a browser, or print it to PDF from the browser.


How the study is built
----------------------
The model is written in the seven elements of the ODD protocol (Grimm et al. 2020), so that another researcher can rebuild it from the description alone. Model A moves ships one at a time at a fixed time step and feeds losses back into movement. Model B computes an accessibility map of the sea: the earliest time each point can be reached from either side.

The judgement rules were registered before the runs: what counts as evidence, how large a difference counts as an effect, and which scenes count as emergent rather than built in. Loss coefficients are fitted to the record of each battle by approximate Bayesian computation. Comparisons are paired runs that change one factor at a time with the same random seed, with a 95% interval from 4,000 bootstrap resamples and a Holm correction across comparisons.

Battle sites are estimated by counting the place clues in the sources over the coastline and the current field. The method was tested on 3,200 synthetic battles whose true site is known: the 90% area contained the true site in 91% of Hansan cases, 90% of Myeongnyang cases and 86% of the Noryang first stage. Eighteen automated tests check that the engine obeys its own rules.


What the program reports
------------------------
- The fire that caused losses happened mostly close in: 61 to 67% of sinkings within 200 m, and 27 to 37% within 100 bo, about 124 m.
- With the source conditions in place, the record was reproduced in 18% of Myeongnyang runs and 21% of Hansan runs.
- In Hansan, changing the crane-wing formation to the long snake formation cut Japanese losses by 20.9 ships on average, and record reproduction fell from 21% to 9%.
- In Hansan, halving the chance that the Japanese fleet follows the decoy cut Japanese losses by 29.7 ships.
- In Myeongnyang, the flagship advancing alone with the main fleet following late matched the record best. Joining earlier raised Japanese losses far above the record.


What it does not claim
----------------------
- Every difference is a conditional comparison inside one model fitted to the record. It is not a proof of historical causation.
- The loss record is a single figure per battle, so there is no held-out data to validate against. A battle site comes out as an area, and its highest cell can be off by kilometres.
- Loss coefficients fitted to one battle do not carry to another: the Dangpo coefficients applied to Busanpo err by +46%, and to Okpo by -34%.
- A 5 second time step overcounted expected sinkings by about 8%. Myeongnyang and Hansan now run at 0.5 s, and figures are quoted together with their time step.
- The model has no morale, no order delay and no death of Admiral Yi at Noryang.


Sources and data
----------------
The reports cite sources with a number and list the origin of every figure in Appendix A. Source texts are not reproduced, only the figures drawn from them and their citations.

External data in the program: GEBCO 2026 Grid for bathymetry (public domain), Copernicus DEM GLO-30 for land elevation, OpenStreetMap (ODbL 1.0) and Statistics Korea boundaries for coastline and place names, Korea Hydrographic and Oceanographic Agency tidal-current forecasts (KOGL Type 1) for current validation, and NOAA solar equations (public domain).


Credit
------
Source criticism, research and the design of the experiments: Park Jong Paung (Park JP).

Calculation and document drafting were assisted by AI, as the report states.


Licences
--------
As stated in section 12 of the reports.

- The reports and the experimental data are released under Creative Commons Attribution 4.0 International (CC BY 4.0). Credit the source and the edition number, and you may copy, distribute, adapt and use them commercially.
- The academic program code and the analysis scripts are released under the MIT License.
- The external data listed above keep their own terms.
- Any part of the program not covered by those two licences remains all rights reserved by Park Jong Paung.


How to cite
-----------
Park, Jong Paung (2026). Naval battle simulation academic report v57.8: Okpo, Dangpo, Busanpo, Hansan, Myeongnyang, Noryang. Program fingerprint 5310996a, 2026-12-29.

The DOI is 10.5281/zenodo.25819711, which always resolves to the latest version. Cite the edition number together with the program fingerprint and the DOI.


## 학술보고서 다운로드 / Download the academic reports / 学術報告書のダウンロード

- [한국어 학술보고서 다운로드 (academic-report-v57.8-ko.html)](https://raw.githubusercontent.com/YiSunsinKorea/haejeon-simulation/main/reports/academic-report-v57.8-ko.html)
- [English academic report download (academic-report-v57.8-en.html)](https://raw.githubusercontent.com/YiSunsinKorea/haejeon-simulation/main/reports/academic-report-v57.8-en.html)
- [日本語学術報告書ダウンロード (academic-report-v57.8-ja.html)](https://raw.githubusercontent.com/YiSunsinKorea/haejeon-simulation/main/reports/academic-report-v57.8-ja.html)
