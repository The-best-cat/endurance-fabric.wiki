This mod adds 2 new status effects that are inspired by Dead by Daylight. These status effects **only apply to players** for now.
- <img width="19" height="19" alt="image" src="https://github.com/user-attachments/assets/6f26dde8-3b9c-4740-a5c6-4d41fff49028" /> **Endurance**
- <img width="18" height="18" alt="image" src="https://github.com/user-attachments/assets/bf7ad2e1-0fe1-4cb4-b488-a1ad23238f5c" /> **Deep Wound**

# <img width="19" height="19" alt="image" src="https://github.com/user-attachments/assets/6f26dde8-3b9c-4740-a5c6-4d41fff49028" /> Endurance 
When you recieve **fatal damage**, Endurance will **prevent you from dying** and **set your health to 1**. After that, **Deep Wound** will be applied to you, and **all Endurance effects** will be **removed**.

**If you already have Deep Wound, Endurance will no longer prevent death.**

### Obtainable from
- Eating food
- Undying enchantment
- Borrowed Life enchantment
- Potion of Endurance

### For each amplifier
- You will gain Deep Wound with the same amplifier of this status effect.

***

# <img width="18" height="18" alt="image" src="https://github.com/user-attachments/assets/bf7ad2e1-0fe1-4cb4-b488-a1ad23238f5c" /> Deep Wound
## For Players:
### <ins>Bleed Point (BP): </ins>
**All other status effects** will be **removed** and you will **gain 20 bleed point**. You will **lose 1 BP/sec**. 

During **Deep Wound**, you will not die. Instead, any damage will directly reduce your **BP**.

When all **BP is lost**, **you die**. 

### <ins>Worsening (*Only applies if Deep Wound caused by Endurance): </ins>
Losing **BP** from taking damage causes these to happen:
- **1st time:** Increases **BP loss speed** by **50%**. 
- **2nd time:** Instantly **lose 25% current BP**. 
- **3rd time:** Immediately **kills you**.

### <ins>Slows Down Bleeding: </ins>
While **sprinting**, **eating** or **drinking**, the time it takes to lose 1 **BP** is increased to **2.5 seconds**.

After **increasing MP**, **taking damage from mobs**, or **damaging any non-passive mobs**, **BP** loss will be **paused** for **2 seconds**.

### <ins>Mending Progress (MP): </ins>
While under **Deep Wound** effect, any **health restoration** is converted to **75% MP** (increased to **120%** while sneaking). If remaining **still** and **sneaking**, you will **gradually gain up to 20 **MP** within 5 seconds**.

If **MP** is **not increased for 5 seconds**, you will start to lose all **MP** within 10 seconds. 

### <ins>Removal: </ins>
Once **MP** reaches **20**, **Deep Wound** is **removed**. **40% of your remaining BP** is converted to **permanent absorption (at least 3 given)**, and you gain **Regeneration IV** and **Speed I** for **2 seconds**.

If **Deep wound** is removed by natural expiration, your health will be set to no more than the remaining **BP**.

<img width="417" height="55" alt="Screenshot 2025-10-31 234534" src="https://github.com/user-attachments/assets/2226a0ed-c5d0-4e05-8928-2176ae4f6d76" />

- Orange-ish heart frames = MP
- Special red hearts = BP

### Obtainable from
- Triggering Endurance effect
- Potion of bleeding

### For each amplifier
- Time it takes to lose all bleed point -2s
- Time it takes to fully mend -1s

## For Non-player Entities:
They will take **15%** more damage.

### Obtainable from
- Triggering Endurance effect
- Potion of bleeding

### For each amplifier
- damage taken +15%