# CIVL3704 presentation charts

Built 2026-12-06 00:05 UTC from 2026-11-30 00:02 to 2026-12-06 10:27 (Sydney) (694,628 delay readings, 1,785 snapshots). Rebuilt daily by `.github/workflows/analysis.yml` on main; download a PNG by opening it and choosing *Download raw file*.

## Headline numbers

- Network: **69.1% on time**, 17.5% early, 13.4% late; mean lateness 2.56 min (Southwest Link excluded)
- CBD (≤1.5 km of Town Hall): 2.05 min average lateness, 10.4% late, 11.4 km/h — elsewhere 2.68 min, 14.2% late, 19.3 km/h
- CBD holds 19.3% of readings and 15.5% of bus-minutes late
- Top 5% of 200 m areas hold 41.3% of burden and 41.8% of readings
- AM peak: 70.0% on time, 21.3% early, 8.7% late
- Midday: 69.2% on time, 15.4% early, 15.4% late
- PM peak: 65.3% on time, 17.8% early, 16.9% late
- Evening: 73.5% on time, 14.5% early, 12.0% late
- AM peak, weekdays only: 69.0% on time, 22.1% early, 8.9% late, mean lateness 1.87 min
- Midday, weekdays only: 69.9% on time, 15.4% early, 14.7% late, mean lateness 2.74 min
- PM peak, weekdays only: 65.3% on time, 18.3% early, 16.4% late, mean lateness 2.96 min
- Evening, weekdays only: 74.1% on time, 15.3% early, 10.5% late, mean lateness 2.27 min
- Operators read 22.9–30.4 points below published OTR (Aug 2026); Spearman ρ = -0.84
- Southwest Link (11/10–16/10): 3.1% of readings, 10.8% of lateness; 13.9 min late at Sydenham (78.1% stationary) vs 4.31 min elsewhere

### Highest average delay

1. Bellevue Rd at New South Head Rd: 6.4 min (289 readings, 37.0% stationary)
2. Greenknowe Ave at Baroda St: 6.1 min (234 readings, 29.9% stationary)
3. Sydney Rd at West St: 5.3 min (227 readings, 27.8% stationary)
4. Spit Rd before Medusa St: 5.0 min (278 readings, 11.9% stationary)
5. New South Head Rd at Dumaresq Rd: 4.8 min (225 readings, 13.8% stationary)
6. Crown St at Albion St: 4.8 min (558 readings, 41.9% stationary)

### Highest delay burden

1. Hyde Park: 2,205 bus-minutes late per day (5,726 readings)
2. Spit Junction: 1,921 bus-minutes late per day (2,881 readings)
3. Bondi Junction Station: 1,658 bus-minutes late per day (7,811 readings)
4. Westfield Eastgardens: 1,052 bus-minutes late per day (2,679 readings)
5. Neutral Bay Junction: 1,032 bus-minutes late per day (1,808 readings)
6. Maroubra Rd at Anzac Pde: 950 bus-minutes late per day (1,535 readings)

## Charts

### map_average_delay_area.png

![map_average_delay_area.png](charts/map_average_delay_area.png)

### map_average_delay_model.png

![map_average_delay_model.png](charts/map_average_delay_model.png)

### map_delay_burden.png

![map_delay_burden.png](charts/map_delay_burden.png)

### map_not_on_time.png

![map_not_on_time.png](charts/map_not_on_time.png)

### map_speed.png

![map_speed.png](charts/map_speed.png)

### otr_by_hour.png

![otr_by_hour.png](charts/otr_by_hour.png)

### cbd_vs_elsewhere.png

![cbd_vs_elsewhere.png](charts/cbd_vs_elsewhere.png)

### burden_concentration.png

![burden_concentration.png](charts/burden_concentration.png)

### otr_vs_published.png

![otr_vs_published.png](charts/otr_vs_published.png)

### otr_by_operator.png

![otr_by_operator.png](charts/otr_by_operator.png)

### southwest_link_artefact.png

![southwest_link_artefact.png](charts/southwest_link_artefact.png)

### map_average_delay_peaks.png

![map_average_delay_peaks.png](charts/map_average_delay_peaks.png)

### map_average_delay_periods.png

![map_average_delay_periods.png](charts/map_average_delay_periods.png)

### otr_by_period.png

![otr_by_period.png](charts/otr_by_period.png)

### collection_per_day.png

![collection_per_day.png](charts/collection_per_day.png)
