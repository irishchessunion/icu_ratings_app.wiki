Here's some code to generate statistics for the annual report for the ratings officer:

```
# Set the season window once at the top:

season_start = Date.new(2025, 9, 1)   # adjust to your reporting period
season_end   = Date.new(2026, 8, 31)

# ICU Ratings histogram (published list)
list = IcuRating.lists.first   # most recent published list date
ratings = IcuRating.unscoped.where(list: list).pluck(:rating)
histogram = ratings.group_by { |r| (r / 100) * 100 }.transform_values(&:count).sort.to_h
# Also gives you the summary stats directly above the chart:
total = IcuRating.unscoped.where(list: list).count
provisional = IcuRating.unscoped.where(list: list, full: false).count
puts "#{total} rated, #{provisional} provisional"
# Note: I checked your current data (Sept 2025 list) — ratings now go as low as 400 with no artificial pile-up at the
# floor, so the "quarter of players stuck at 700" issue from the 2022 report looks to have been resolved (the officer
# even flagged they'd adjust the floor).

2. Live Ratings histogram
ratings = LiveRating.unscoped.pluck(:rating)
histogram = ratings.group_by { |r| (r / 100) * 100 }.transform_values(&:count).sort.to_h

# FIDE Ratings for IRL players
fide_list = FideRating.lists.first
ratings = FideRating.unscoped.where(list: fide_list).joins(:fide_player).where(fide_players: { fed: "IRL" }).pluck(:rating)
histogram = ratings.group_by { |r| (r / 100) * 100 }.transform_values(&:count).sort.to_h
# Active-player count (the "294... down from 434" line):
FideRating.unscoped.where(list: fide_list).joins(:fide_player).where(fide_players: { fed: "IRL" }).count
# For blitz/rapid ("rises to 488"), the current schema only stores a live snapshot (fide_players.rating, rapid_rating, blitz_rating),
# not month-by-month history, so this is the nearest equivalent:
FidePlayer.where(fed: "IRL").where("rating IS NOT NULL OR rapid_rating IS NOT NULL OR blitz_rating IS NOT NULL").count

# Events and games rated in the season
tournaments = Tournament.where(stage: "rated", status: "ok").where(finish: season_start..season_end)
tournaments.count
tournaments.where(fed: "IRL").count        # events hosted in Ireland
tournaments.where.not(fed: "IRL").count    # everything else (includes NULL fed)
games = Result.joins(player: :tournament).where(rateable: true, tournaments: { finish: season_start..season_end }).count / 2
```