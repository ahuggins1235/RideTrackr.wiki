---
tags: []
---
# Purpose
The health engine is responsible for interfacing with HealthKit to supply the rest of the app with the data that it needs

# Issues
- [x] The loading healthkit screen should have "HealthKit" be capitalised #tweak 🔽 ✅ 2023-11-02
- [x] initial loading is slow. Optimisation should be investigated #performance 🔼 ✅ 2023-11-07
- [/] health engine should be able to detect new rides and update accordingly in the background #newFeature 🔼  
- [x] handle healthkit authorisation failing #newFeature 🔼 ✅ 2023-11-01
- [/ ] refactor and rewrite to clean up and stream line #performance ⏫
- [ ] Add function to get a specific number of entries rather than just a date range #newFeature 🔼 
- [ ] Rearrange logic on first startup to eliminate having to force quit the app to make it work #bug ⏫ 