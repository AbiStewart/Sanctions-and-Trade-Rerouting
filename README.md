# Sanctions-and-Trade-Rerouting
Did Sanctions reroute trade through Russia's neighbours? 
An analysis in R of UN Comtrade data from 2019 to 2024 analysing whether Western exports of sanctions-type goods to Armenia, Kazakhstan and Kyrgyzstan rose while direct exports to Russia fell, and whether those countries' own exports to Russia rose too. 

In short: 
Direct exports of sanctioned goods to Russia reduced dramatically. The exports of the sanctioned goods to Russia rose sharply, but the rise only replaced 11% of direct trade lost. The pattern is consistent with rerouting but it is not proof. 

Data used: 
Source: UN Comtrade, annual exports as declared by the reporting country in US dollars from 2019 to 2024. 
Three flows: 
	- A: Western exports to Russia (reporters included US, UK, Germany, France, Italy, Netherlands and Poland) 
	- B: Western exports to the hubs (same reporters) 
	- C: Hub exports to Russia (reporters included Armenia, Kazakhstan and Kyrgyzstan) 
	
Sanctions-type goods (CHPL):  the 50 six-digit HS codes on the Common High Priority List, from the US Bureau of Industry and Security (2024).
Control group: Processed foods (HS chapters 19, 20 and 21) which are products that the sanctions did not target in order to show general trade patterns and be able to compare changes to sanctioned goods. 

Method: 
1. Downloaded annual exports for each flow and product group through the Comtrade API.
2. Checked coverage. No reporters excluded 
3. Added up trade into yearly totals and indexed them to 2021 = 100 for better comparison reading. 
4. Compared the average of 2019 to 2021 with the average of 2022 to 2024 for sanctioned goods and for the control group. 
5. Compared the dollar rise in hub exports to Russia with the dollar fall in direct Western exports.
6. Split the CHPL codes into Tiers 1 to 2 (most sensitive) and Tiers 3 to 4.
7. Repeated the before/after comparison without six codes that may reflect classification changes. (Codes may have changed after 2022 so did a robustness check) 

Main findings: 
Average yearly values, 2019 to 2021 compared with 2022 to 2024:
Flow	Sanctions-type goods (CHPL)	Processed food (control)
A: West to Russia	-91% (about $2.8bn to $0.2bn)	-16%
B: West to hubs	+153% (about $134m to $339m)	+135%
C: hubs to Russia	+378% (about $75m to $357m)	+128%

Analysis of main findings: 
The direct exports fell sharply for exported sanctioned goods from West to Russia, and the fall was far greater than that for food. The fall was specific for sanctioned goods and not just a general fall in overall trade. The hubs' exports of sanctioned goods to Russia rose far more than that of processed foods, but the rise is small next to the loss. The extra hub exports to Russia equal about 11% of the $2.5bn a year fall in West to Russia exports. Western exports to the hubs did not show a clear difference. Sanctioned goods and food goods rose at a similar rate, consistent with general growth in those economies. Tier 1 and 2 goods fell by 95% in direct exports compared to 89( for tiers 3 and 4. Hub exports to Russia rose by a very large percentage, but the dollar figures matter more than the percentage, which turned out to be relatively small ($5m to $89m). 

Robustness: 
Six CHPL codes (852589, 854149, 854151, 854159, 854800 and 880730) show no trade before 2022. Some may reflect HS classification changes in 2022, so I repeated the before/after comparison without them.

Flow	Group	All 50 codes	Without the 6 codes
A	CHPL	-91.3%	-92.1%
A	Control	-16.3%	-16.3%
B	CHPL	+152.8%	+136.3%
B	Control	+134.8%	+134.8%
C	CHPL	+377.8%	+360.6%
C	Control	+128.2%	+128.2%

Flows A and C where almost the same. Flow B shows that without the six codes, sanctioned goods rose about as much as food (136% against 135%), so Western exports to the hubs show no clear difference between the two groups. 

Limitations: 
	- Even though each country reported every year, it does not show every product line was reported
	- CHPL codes are HS 2022 codes, some did not exist under the same number prior to 2022. Countries also record re-exports differently 
	- Higher exports to a neighbouring country do not show illegal activity. Some rerouting is legal trade,  and hub exports to Russia may include goods from other suppliers or the hubs' own production.
	- Limited sample as only three hubs used and seven Western countries. 
	- The sample is too small for a formal statistical test therefore should be read as descriptive only and not draw causes. 
	- Price changes and external confounding variables can move flows. 

Files: 
- sanctions_rerouting_analysis.Rmd: code and write-up
- sanctions_rerouting_analysis.html: the knitted report
- outputs/: figures
- data_raw/: downloaded Comtrade data


Re-running
The analysis uses R with the packages tidyverse, comtradr, scales and fixest. The downloaded data is in data_raw/, so the .Rmdcan be knitted without an API key. To download the data again you need a free UN Comtrade API key (My Comtrade > My API portal on the UN Comtrade website), set with comtradr::set_primary_comtrade_key().


