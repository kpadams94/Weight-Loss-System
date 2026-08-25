# Personal Weight Tracking

The language used to record and interpret one person's weight-loss history, calorie intake, fasting periods, and exercise activity.

## Language

**Daily Weigh-In**:
The single canonical body-weight measurement recorded for a calendar day, including its measurement time and an optional note.
_Avoid_: Weight entry, daily weight

**Calorie Entry**:
A manually recorded quantity of calories consumed at a particular time, with an optional label or note.
_Avoid_: Food, meal

**Daily Calorie Intake**:
The sum of all Calorie Entries assigned to a calendar day.
_Avoid_: Calories, daily calories

**Fast**:
A continuous interval during which the owner intentionally consumes no calories, represented by a start time and, once completed, a stop time.
_Avoid_: Fasting entry, fasting day

**Active Fast**:
The one Fast that has started but has not yet stopped.
_Avoid_: Running fast, open fast

**Exercise Session**:
A period of intentional physical activity recorded with a category, intensity, and duration.
_Avoid_: Workout entry, activity entry

**Estimated Exercise Calories Burned**:
An explicitly approximate energy-expenditure value associated with an Exercise Session.
_Avoid_: Calories consumed, exact calories burned

**Target Weight**:
The one body weight the owner is currently trying to reach.
_Avoid_: Goal weight, final milestone

**Weight Milestone**:
An automatically derived checkpoint between the Baseline Weight and Target Weight.
_Avoid_: Goal, manually entered milestone

**Baseline Weight**:
The explicitly selected body weight from which total weight-loss progress is measured.
_Avoid_: Starting weight, highest weight

**Baseline Date**:
The calendar date associated with the Baseline Weight.
_Avoid_: Start date

**Unrecorded Day**:
A calendar day for which the available records do not establish a value; it is not equivalent to a zero value.
_Avoid_: Empty day, zero day

**Derived Zero-Calorie Day**:
A calendar day inferred to have zero calorie intake because a Fast covers the entire local day and no Calorie Entry conflicts with it.
_Avoid_: Unrecorded Day, empty calorie day

**Fasting Phase**:
A time-based physiological stage assigned from the elapsed duration of a Fast for personal motivational use; it is a product heuristic rather than a detected metabolic state.
_Avoid_: Confirmed health outcome, measured metabolic state

**Scale Change**:
The difference between the Baseline Weight and the latest Daily Weigh-In.
_Avoid_: Weight-loss trend, fat lost

**Estimated Weight Trend**:
A smoothed interpretation of the Daily Weigh-Ins that reduces the influence of short-term scale fluctuations.
_Avoid_: True weight, body-fat measurement

**Trend Change**:
The change from the baseline trend estimate to the current Estimated Weight Trend.
_Avoid_: Scale Change, fat lost

**First Target Crossing**:
The first Daily Weigh-In at or below the Target Weight; it is celebrated without completing the weight goal.
_Avoid_: Goal completion

**Weight Goal Achievement**:
The point at which the Estimated Weight Trend reaches the Target Weight.
_Avoid_: First Target Crossing

**Early Weekly Signal**:
A low-confidence indication of short-term weight direction available after at least three Daily Weigh-Ins spanning seven days.
_Avoid_: Weight projection, established trend

**Weekly Weight Change**:
The difference between the median weight of the latest seven-day window and that of the preceding seven-day window.
_Avoid_: Same-day weekly change, weekly trend

**Experience Points**:
Non-redeemable points awarded for consistent recordkeeping, never for the amount of weight lost, calories restricted, time fasted, or exercise performed.
_Avoid_: Calories earned, reward currency

**Tracking Streak**:
The number of consecutive calendar days on which the owner completes the defined daily tracking behaviors, subject to the Grace Day rule.
_Avoid_: Fasting streak, weight-loss streak

**Grace Day**:
The one missed tracking day permitted within a rolling seven-day period without ending a Tracking Streak; it does not convert the missing records into completed records.
_Avoid_: Completed day, banked skip

**Calorie Day**:
The calorie-tracking state of one calendar day: Unrecorded, In Progress, Complete, or Derived Zero.
_Avoid_: Daily Calorie Intake, calorie entry

**Complete Tracking Day**:
A calendar day containing both a Daily Weigh-In and a Calorie Day whose state is Complete or Derived Zero.
_Avoid_: Exercise day, fasting day
