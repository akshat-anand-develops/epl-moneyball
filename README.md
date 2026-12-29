# EPL Moneyball

Which Premier League attackers gave the most output for their price in 2025/26?

I'm a finance student at Georgia Tech, so I went at this the way I'd screen stocks. I built my own expected goals (xG) model, used it to rate 92 attackers, and compared each rating to what the player was worth right before the season started.

The short answer is that price tells you surprisingly little. Market value explained about 10% of the differences in attacking output. The best find was Rayan Cherki, who was valued at €45M in August, finished second in my ratings behind Haaland, and was worth €90M by June.

![Market value vs. output](outputs/value_vs_output.png)

The dashed line is the output you'd expect at each price. Anyone above it beat their price tag.

## Who stood out

| Player | Age | Minutes | Value before | Value after | xG + xA per 90 |
|---|---|---|---|---|---|
| Rayan Cherki | 21 | 1,792 | €45M | €90M | 0.55 |
| Callum Wilson | 33 | 1,229 | €8M | €4M | 0.54 |
| Beto | 27 | 1,552 | €22M | €18M | 0.53 |
| Lukas Nmecha | 26 | 1,076 | €3M | €10M | 0.49 |

Cherki is the easy one: young, productive, and the market came around to him.

Wilson actually beat his price by more than anyone, but I wouldn't buy him. He's 33 and his value halved over the season. He looks like a value trap, cheap for a reason.

Beto is the one I'd argue about. He produced like a much more expensive striker and his value still dropped. Nmecha was almost free at €3M, but he barely played 1,000 minutes, so I don't trust his number as much.

![Shot maps](outputs/shot_maps.png)

The shot maps help explain the ratings. Beto takes most of his shots from right in front of goal. Cherki's map looks ordinary because most of his value comes from setting up other people.

## Did the market agree with me?

Kind of. I split the players into three groups based on how far they landed above or below the line, then checked how their values moved:

| Group | Median change in value |
|---|---|
| Below the line | -6% |
| Near the line | +18% |
| Above the line | +7% |

The players who underdelivered did lose value. But my top group didn't gain the most, and I'm not sure why. Age is my best guess, since older players can have a good season and still lose value. Also, the ratings and the final values come from the same season, so this isn't proof that the method predicts anything.

## How I did it

I started with all 9,524 shots from the season and dropped penalties and own goals, which left 9,391. For each shot I worked out the distance and angle to goal, and whether it was a header or came from a set piece.

Those four things went into a logistic regression that predicts the chance of a goal. On shots it had never seen, it got an AUC of 0.767. Understat's own model got 0.805 on the same shots, so mine is worse, but not by much for something this simple.

![Calibration](outputs/calibration.png)

I still used mine for the ratings. Understat's xG added up to 1,114 goals when only 927 were scored, so almost everyone would have looked like a bad finisher.

From there I added up each player's xG and xA (the xG of the shots he set up) per 90 minutes, keeping only attackers with at least 900 minutes. Then I matched them to their last Transfermarkt value before opening day. 83 of the 92 names matched automatically and I fixed the other nine by hand. Fulham's Joshua King was the tricky one, because there's another Joshua King playing in Saudi Arabia.

## What to be careful about

- It's one season. A player with 950 minutes could just have had a good few months.
- My xG model can't see defenders or the goalkeeper, so it undersells really clear chances. It gives Haaland 16.8 non-penalty xG and Understat gives him 25.8.
- I didn't adjust for age, which makes older players look like better deals than they are.
- Transfermarkt values are estimates, not real transfer fees.
- This only measures attacking. Pressing, defending, and penalties don't count.
- I counted anyone Understat listed as a forward at least once, so some attacking midfielders are missing.

If I kept going, I'd adjust for age first and then add a second season.

## Running it

The raw data isn't in this repo, so you'll need to download it.

```
pip install pandas numpy scikit-learn matplotlib mplsoccer jupyter
```

Put these four files in `data/`:

- From the [xGTables archive](https://www.xgtables.io/understat-archive/premier-league/2025-26/): `shots.csv` saved as `epl_2025_shots.csv`, and `players.csv` saved as `epl_2025_players.csv`
- From [Kaggle](https://www.kaggle.com/datasets/davidcariboo/player-scores): `players.csv` saved as `tm_players.csv`, and `player_valuations.csv` saved as `tm_valuations.csv`

Then run the notebooks in order, 01 to 06.

## Credits

Shot and player data is from [Understat](https://understat.com/), through the [xGTables](https://www.xgtables.io/understat-data/) archive. Market values are from [Transfermarkt](https://www.transfermarkt.com/), through David Cariboo's [Kaggle dataset](https://www.kaggle.com/datasets/davidcariboo/player-scores) (CC0). I'm not affiliated with any of them.
