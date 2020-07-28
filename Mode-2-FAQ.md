### My trailer is not under the pipe/hits the pipe

First make sure you have the side offset set to auto in the HUD. If that does not help, try setting the side offset manually. The side offset is always relative to the auto offset, so 1 m means one meter to the right from the auto calculated pipe offset, -2 m means two meters left from the auto calculated pipe offset.

### The unloader does not drive to the combine

Try turning off 'Fruit avoidance' in the **unloader's** HUD. If it then **does** drive to combine then:
* either the combine's pipe was in the fruit. If you don't turn 'Fruit avoidance' **ON** for the **combine**, the combine won't pull back and away for the fruit to make room for the unloader. Turn 'Fruit avoidance' **ON** for the combine in the HUD.
* or, there's fruit somewhere else which prevents the patfinding to find a clear path to the combine. Try moving your unloader a few meters.
* or, you have a manual side offset for the combine, so although the pipe isn't in the fruit, the offset position would be. See [above](###My-trailer-is-not-under-the-pipe/hits-the-pipe)

### How does avoid fruit work

* Avoid Fruit for Combine:
off -> Combine doesn't make a pocket and won't reverse out of the fruit to get the pipe out of fruit and make room for Mode2/Mode3 driver. This results in Combine can call Mode2/Mode3 driver into the fruit.
on -> Combine will make pockets when almost full to have a save place for the Mode2/Mode3 Driver and will only call it when pipe is not in the fruit.

* Avoid Fruit for Mode2/Mode3 Driver:
off -> Pathfinder generates a direct path to the Combine and ignores the fruit.
on -> Pathfinder will check for a save way to the Combine and tries to find a way arround the fruit. After a few tries, avoid fruit will be ignored to not result in to long pathfinding.

### Wie die Fruchtumfahrung funktioniert

Fruchtumfahrung beim Drescher aus -> Drescher baut keine Tasche, macht kein Manöver aus der Frucht, holt den Abfahrer auch wenn das Rohr in der Frucht ist.
Fruchtumfahrung beim Drescher an -> Drescher baut sich taschen wenn er voll wird bevor er bei 99% ist unddas Rohr außerhalb der Frucht ist und nur erst dann ruft er den Abfahrer.

Fruchtumfahrung beim Abfahrer aus -> Pathfinder ignoriert die Frucht und fährt auf direktem Weg zum Drescher, eben ohne Fruchtumfahrung.
Fruchtumfahrung beim Abfahrer an -> Pathfinder sucht den besten Weg zum Drescher und berücksichtigt die noch stehende Frucht und umfährt diese, allerdings wird es nach einigen Iterationen auch ignoriert, da es sonst zu lange dauern könnte.