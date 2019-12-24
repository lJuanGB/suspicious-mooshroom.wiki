The effects that spawned mooshrooms can produce are very weak and uninteresting. The only way to get stronger effects is by combining the effects of two mooshrooms by breeding. If two mooshrooms have different effect types, both types will appear in the offspring. For example, if a mooshroom has Strength I for 3 minutes and breeds with a mooshroom with Speed II for 1 minute and a half, the baby they produce will have Strength I for 3 minutes and Speed II for 1 minute and a half. Combining the same effect, however, depends on the color of the mooshroom.

## Same effect type combination
* **Both parents are brown mooshrooms:** The length of the effect will be added as long as the level of the effect is the same. For example, if one parent has the effect Speed I for 1 minute and another has the effect Speed I for 3 minutes, the resultant baby will have the effect Speed I for 4 minutes. If, on the other hand, one effect is stronger than others, only the stronger effect will be passed down. For example, if one parent has the effect Speed II for 1 minute and another has the effect Speed I for 3 minutes, the resultant baby will have the effect Speed II for 1 minute.
* **Both parents are red mooshroms:** The power of the effect will go up. The duration will be the lesser of the two. For example, if one parent has the effect Speed II for 3 minutes and another has the effect Speed II for 2 minutes, the resultant baby will have the effect Speed III for 2 minutes.
* **Different colored parents:** If parents have different color the baby have the best effect out of the two but will receive no upgrade. For example, if one parent has the effect Speed II for 2 minutes and the other has Speed I for 3 minutes, the resultant baby will have the effect Speed I for 3 minutes. However, there is a small chance that this effect will mutate into a strange effect! For more information on what effects can appear from mutations, visit this [page](https://github.com/lJuanGB/suspicious-mooshroom/wiki/Effects).

## Downgrading
To prevent the stews from becoming very powerful, when a mooshroom is going to be born too powerful, random downgrades will start to occur. 

### What is a downgrade
A downgrade means a random effect will become less strong. If the randomly chosen effect to downgrade is of level higher than 1 and duration more than the base duration, either the level will be reduced by one or the duration will be reduced by 1 time the base duration. If the level is 1, then the duration will be reduced. If the duration is the base duration, then the level will be reduced. If the level is 1 and the duration is the base, then the effect will be removed all together. See these examples to get a better idea:
1. An effect has level II and duration 3 times the base duration. The result from a downgrade may be either level I and the 3 times base duration or level II and 2 times the base duration.
2. An effect has level III and the base duration. The result will always be level II and base duration.
3. An effect has level I and duration 4 times base duration. The result will always be level I and duration 3 times base duration.

### Determining when a mooshroom is too powerful
To evaluate when a mooshroom is too powerful, a numeric value is assigned to each of its effects, and then these values are added. If the resulting number is above 10, then random downgrades will occur until the value reaches 10 or lower. Additionally, effects level and duration may be capped, at the discretion of the server owner. The formula to compute the numeric value of an effect is:

> n = 2^(level - 1) * duration

where level is the level of the effect and duration is how many times the base duration is multiplied for the total duration of the effect. For example, an effect with level III and duration 3 minutes (where the base duration is 1 minute and a half) will have a numeric value of 2^(3 - 1)*2 = 8.
A mooshroom that has Speed II for 1 minute and a half (base duration 1 minute and a half) and regeneration III for 40 seconds (base duration 20 seconds) will have a total numeric value of 2^(2 - 1)*1 + 2^(3-1)*2 = 2 + 8 = 10.

### Further downgrading
To make obtaining powerful mooshrooms harder, as the total number of effects on a baby gets higher, it has a higher chance of suffering random downgrades apart from the ones that will limit it to a maximum of 10 points.

The effects will be downgraded a maximum of 4 times. The chance of each effect being removed is written in the following table:

| Starting Points | Chance 1st | Chance 2nd | Chance 3rd | Chance 4rd |
|-----------------|------------|------------|------------|------------|
| 10              | 80%        | 60%        | 40%        | 20%        |
| 9               | 70%        | 50%        | 30%        | 10%        |
| 8               | 60%        | 40%        | 20%        | 0%         |
| 7               | 50%        | 30%        | 10%        | 0%         |
| 6               | 40%        | 20%        | 0%         | 0%         |
| 5               | 30%        | 10%        | 0%         | 0%         |
| 4               | 20%        | 0%         | 0%         | 0%         |
| 3               | 10%        | 0%         | 0%         | 0%         |

If an effect fails to be removed, then the following effects will not be removed. For example, if the starting points are 8 then there is a 60% chance that an effect is removed. If the effect is not removed (which will happen with a 40% chance), then there will be no more attempts to remove further effects.