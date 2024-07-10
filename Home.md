# Welcome to the DabaoSword wiki!
当前内容介绍对应mod版本：0.3.0

<details>
<summary>English</summary>

## Main Mechanisms
### Card Drawing Mechanism
- There is a small chance (0.1) to draw cards when killing hostile entities, and killing players allows drawing two cards.
- **The card pile can be crafted with paper and black dye**. When equipped in the corresponding trinket slot, it provides the holder with two cards every minute in survival or adventure mode.
- The card drawing is added in the form of items. Right-clicking uses it to randomly obtain a card, while sneak-clicking draws all cards at once.
### Card Drawing Probability
&emsp;  &emsp;  The weight of obtaining existing cards is the same as the number of corresponding cards in the Legend of Three Kingdoms Battlefield card pool. For example, if there are 24 Dash cards in the battlefield card pool, the corresponding weight is 24.
### Card Using
- Basic cards can automatically trigger under specific conditions. Dash, Peach, and Wine can also be active by right-clicking to obtain their respective effects.\
**(Note: Slash and Dash will only trigger automatically in the first 18 slots of the inventory; they are disabled in other positions.)**
- Scroll cards must be in the main hand and can only be used by right-clicking.
- Equipment cards need to be equipped in the trinket slot to take effect. **Equipment trinkets cannot be manually removed. Holding an equipment trinket and right-clicking can replace previously worn equipment.**
- Three cards can be crafted to a new card.
### Skill Acquisition Method
&emsp;  &emsp;  Players receive one skill the first time they enter the world; every 5 minutes, players can change skills by holding the skill in off-hand and sneaking right-clicking.\
&emsp;  &emsp;  Additionally, throwing a group of emeralds to a nitwit villager will generate a gift box. Hold gold ingots or gold blocks in the off hand to open the gift box. There is a chance to obtain skills (if you want to increase the chance of obtaining skills, hold more gold blocks in the off hand, otherwise the box will disappear).
### Skill Using
&emsp;  **All skills need to be equipped in the skill trinket slot to be activated!**
- Active skills need to be used by pressing the J key (modifiable), and they can be activated when conditions are met.
- Passive skills will automatically trigger when conditions are met.
- The skill activation method for converting cards: Hold the required card in the off hand, and the card will be automatically deducted to obtain a converted card.
- Because MC is not turn-based, to limit skill activation, some skills have cooldowns, some share cooldowns, and some have independent cooldowns.
### Miscellaneous
- All equipments from Legend of Three Kingdoms (weapons, armor, and horses) and skills have dedicated trinket slots and must be equipped in the trinket slot to take effect. The items in the skill and card pile trinket slots do not drop upon death.
- When players equip skills, equipment, or other trinkets, all players will be notified.
- After a player dies, all cards will be cleared (even if keepInventory gamerule is true), and upon respawn, the player receives one Slash, one Dash, and one Peach.
- You can use the command /info player to view the equipment and skills of the target player.
### Introduction to Key Contents
&emsp;  **In this mod, two important status effects can be obtained through horses and horsemanship, and the Feiying skill:**
1. Reach
	- Used to replicate the mechanism of the -1 horse in Legend of Three Kingdoms, each level increases the player's reach distance by 1 block.
2. Melee Defense
	- Used to replicate the mechanism of the +1 horse in Legend of Three Kingdoms, each level increases the player's defense distance by 1 block, only effective for players (only players have long hands).
	- In melee combat, if the attacker's reach distance is less than the defender's melee defense distance, the attack is invalid.
	- In particular, if the melee defense distance is greater than or equal to 3, monster's melee attacks cannot be effective.
### Gamerules
&emsp;  &emsp;  **fire_attack_breaks_block:** Whether fire attacks destroy blocks, default to false.\
&emsp;  &emsp;  **card_pile_hungerless:** Whether the card pile can maintain a saturation level of 20, default to false.\
&emsp;  &emsp;  **clear_cards_after_death:** Whether to clear all cards after death, default to true. If turned off, cards will drop normally after death and will not be given upon respawn.\
&emsp;  &emsp;  **give_card_interval:** Time interval for drawing cards from the card pile (in seconds), default to 60 seconds for two cards, minimum value is 1.\
&emsp;  &emsp;  **change_skill_interval:** Interval for changing skills (in seconds), default to 5 minutes. Setting it to -1 will not refresh the opportunity to change skills.\
&emsp;  &emsp;  **enable_cards_limit:** Whether enable cardpile auto-deal limit (Auto-dealing cards will stop if the number of cards in inventory exceeds the max-health), default to true.

</details>

## 主要机制
### 摸牌机制
- 杀死敌对生物有较小概率（0.1）可以摸牌，杀死玩家能摸两张牌。
- **牌堆可以用纸和黑色染料合成**，装备在对应饰品栏时，在生存或冒险模式每分钟给持有者发两张牌，直到背包卡牌数量大于玩家最大生命值为止。
- 摸牌以物品形式添加，右键使用能随机获得一张卡牌，潜行时使用直接摸完。
### 摸牌概率
&emsp;  &emsp;  已经加入的卡牌的获取权重同三国杀军争场对应卡牌的数量。如：闪在军争场的牌堆中有24张，对应权重为24。
### 卡牌使用方式
- 基本牌可以在特定情况下自动触发，闪、桃、酒亦可主动右键使用以获得对应效果。\
**（重点：杀、闪仅在背包中前18格才会自动触发，位于其他位置禁用）**
- 锦囊牌均需在主手，右键方可使用。
- 装备牌需要装备在饰品栏才可以生效。**装备类饰品不可以主动脱下，手持装备类饰品右键可以替换之前穿戴的装备。**
- **三张卡牌可以合成一张新的卡牌。**
### 技能获取方式
&emsp;  &emsp;  第一次进入存档可以获得一个技能；每过5分钟，玩家可以更换技能，更换方式为：副手拿技能，潜行右键。\
&emsp;  &emsp;  此外，将一组绿宝石扔给傻子村民，会产生一个礼盒，副手持金锭或金块以打开礼盒，有概率获得技能（如果想提高获得技能的概率，那就副手多放些金块，否则盒子就会消失）。
### 技能使用方式
&emsp;  **所有技能均需要装备在技能饰品栏才可以发动！**
- 主动技需按下快捷键J使用（可自由修改），满足条件即可发动；
- 被动技满足条件就会自动触发；
- 转换卡牌的技能发动方式：副手拿需要的卡牌，即可自动扣除卡牌，获得一张转换后的卡牌；
- 由于 MC 不是回合制，为了限制技能发动，部分技能有 CD，其中部分技能共享 CD，部分技能有独立 CD。
### 杂项
- 所有三国杀的装备（武器、防具和马匹）和技能都有专门的饰品栏，且需要装备在饰品栏才能生效。其中，技能和牌堆饰品栏的物品是死亡不掉落的。
- 玩家装备技能、装备等饰品后，会通知所有玩家。
- 玩家死亡后，清空所有卡牌（即使开了死亡不掉落），复活后，获得杀、闪、桃各一张；
- 可以用命令/info player 查看目标玩家的装备和技能。
### 重要内容介绍
&emsp; **在本模组中，可通过马匹和马术、飞影技能获得两个重要的状态效果：**
1. 触及
	- 用于还原《三国杀》-1 马的机制，每级增加玩家1格远的触及距离。
2. 近战防御
	- 用于还原《三国杀》+1 马的机制，每级增加玩家 1 格远的防御距离，仅对玩家生效（因为只有玩家手长）；
	- 在近战中，若攻击者的触及距离小于被攻击者的近战防御距离，则攻击无效；
	- 特别的，若近战防御距离 ≥3，则怪物的近战攻击无法生效。
### 游戏规则
&emsp;  &emsp;  **fire_attack_breaks_block:** 火攻是否破坏方块，默认关闭。\
&emsp;  &emsp;  **card_pile_hungerless:** 牌堆是否能保持饱食度为20，默认关闭。\
&emsp;  &emsp;  **clear_cards_after_death:** 死亡后是否清除所有卡牌，默认开启，若关闭，死亡后牌会正常掉落，复活后不会给牌。\
&emsp;  &emsp;  **give_card_interval:** 牌堆发牌时间间隔（单位：秒），默认60秒发两张牌，最小值为1。\
&emsp;  &emsp;  **change_skill_interval:** 更换技能时间间隔（单位：秒），默认5分钟。设置成-1时，不会刷新更换技能的机会。\
&emsp;  &emsp;  **enable_cards_limit:** 是否限制牌堆发牌（若手牌数大于生命上限则停止自动发牌），默认开启。\

<details>
<summary>物品</summary>

### 牌堆（饰品）
可以用纸和黑色染料合成，装备在对应饰品栏时，在生存或冒险模式每分钟给持有者发两张牌，直到背包卡牌数量大于玩家最大生命值为止。
### 礼盒
获取方式：将一组绿宝石扔给傻子村民，会产生一个礼盒。\
副手持金锭或金块以打开礼盒，有概率获得技能（如果想提高获得技能的概率，那就副手多放些金块）。
有死亡语音
### 古锭刀（武器版）
对装备栏没有物品的生物造成双倍伤害，只要生物有装备（不一定是防具）就不能加伤。
### 万箭齐发（武器版）
获取方式：丢一组箭和一把弓在地上即可产生。\
右键一下射出5支箭，伤害比锦囊版的万箭齐发要高。
### BB机
生存模式无法获取\
右键使用会让周围的生物掉血，因为太吵了。

<details>
<summary>其他物品</summary>

### 古锭
制作古锭刀的重要材料，只能在古迹废墟通过考古小概率获得。
### 未锻造的古锭刀
只是经过简单还原的古锭刀，在没有锻造之前，它还不足以成为一把能用的武器。

</details>

</details>

<details>
<summary>基本牌</summary>

**基本牌除了主动使用有效果外，全部都可以自动触发，杀和闪仅在背包中前18格会自动触发，酒和桃只要濒死就会自动使用。**\
_背包前18格 指快捷栏和背包最上方9格_

### 杀、火杀、雷杀
手持时，近战攻击生物会消耗一张杀并造成对应效果。\
若未手持，近战攻击生物会自动使用背包前18格中最靠前的杀。
### 闪
右键使用后向前冲刺，期间无敌，使用间隔时间为1秒。
### 桃
右键给自己回复5点生命，潜行时，右键其他生物可以给它回血。
### 酒
使用后获得10秒力量效果。

</details>

<details>
<summary>锦囊牌</summary>

### 兵粮寸断
使目标攻击力-4，若为玩家，会在扣除其两张摸牌物品后消除debuff。
### 乐不思蜀
给予目标5s（若目标不是玩家，则15s）乐不思蜀效果，使其不能移动、跳跃，物理攻击无法造成伤害。
### 过河拆桥
*使用距离：非常远*\
仅能对玩家使用，随机弃置对方一张卡牌（包括已穿戴的装备饰品，会直接消失）。
### 火攻
右键使用后发射一个火球，威力相当于TNT，当心被反弹伤到自己！
### 借刀杀人
能对所有主手持物品的生物使用，获得对方主手的物品（缴械）。
### 决斗
*使用距离：非常远*\
若你杀的数量大于等于目标的杀，则对目标造成5点伤害，否则会搬石砸脚。
### 南蛮入侵
召唤3条无敌的狗来作战，攻击到玩家后会消失（若被攻击玩家有杀，则消耗杀抵消伤害），至多20秒后它们会消失。
### 顺手牵羊
仅能对玩家使用，随机获得对方一张卡牌或装备（原版的装备）。
### 桃园结义
让所有在线的玩家回复5点血。
### 铁索连环
右键生物时，连接使用者眼前10格内的生物，然后，你懂的。  *三国杀第一输出锦囊*
### 万箭齐发
使用后，每tick发射5支箭，持续15 ticks。（因为受伤后无敌帧的机制，可能不是那么强）\
*袁神，启动！*
### 无懈可击
并不是那么无懈可击，仅可用于防兵乐决斗，拆顺借刀。
### 无中生有
就是摸牌而已，不过一次摸两张。

</details>

<details>
<summary>装备牌（饰品）</summary>

### 古锭刀
对没有穿装备的生物造成的伤害加5。
### 方天画戟
命中生物后，左键即可造成范围伤害（伤害值等同于玩家当前攻击力），持续5秒，CD 15s。
### 寒冰剑
命中后使目标冻伤5秒。*并不还原三国杀，但很符合它的名字*
### 青釭剑
攻击附加对方最大生命值20%（最多20）的真实伤害。
### 青龙偃月刀
位移到目标位置，将其击退，并且获得短暂无敌。
### 八卦阵
受伤时有50%概率闪避，触发间隔3秒。
### 白银狮子
使来自生物的伤害降低60%。
### 藤甲
传说中的藤甲军所用的盔甲，具有许多优良特性，只因其致命缺陷而被淘汰。\
特性：无视弹射物攻击；若攻击者手中没有物品，则无法对藤甲造成伤害；装备藤甲时，在水中不会自然下沉。\
缺点：怕火
### 赤兔
锁定技，你的触及距离加2，若同时拥有马术，则触及距离加3。
### 的卢
锁定技，你的近战防御距离加2，若同时拥有飞影，则近战防御距离加3。\
*马匹的详细机制请看状态效果部分*

</details>

<details>
<summary>技能</summary>

<details>
<summary>魏</summary>

### 断粮
CD 5s 将副手上的一张非基本牌转化为兵粮寸断。
### 放逐
受到伤害后，令伤害来源获得翻面效果（视野上下颠倒），翻面时间与受到的伤害值有关。
### 行殇
附近有其他玩家死亡后，获得他的所有卡牌。
### 刚烈
每受到5点伤害（不足5亦可）触发，有50%概率对伤害来源造成同样的伤害，否则弃置其一张牌。（对非玩家生物发动时，可以弃置目标的装备）
### 功獒
锁定技，杀死敌对生物（+1）或玩家（+5）后，增加最大生命值。\
若你的生命上限>=25，则每30s减少5上限，摸两张牌。
### 绝情
攻击命中时，改为对方受到无来源的伤害，伤害值等于当前伤害（至多为6），无视防御，不能暴击。
### 洛神
主动技  使用后50%概率摸一张牌，否则进入30s CD。
### 倾国
CD 5s 将副手上的一张非基本牌转化为闪。
### 裸衣
锁定技  若你没有穿装备（原版），你的攻击力+5。
### 奇策
主动技 CD 20s 将副手上的两张牌转化为任意锦囊。
### 权计
受到生物伤害时获得一个“权”，下次攻击伤害增加权的数量，然后权减半。若对方是玩家且权大于4，对方摸两张牌。
### 遗计
CD 20s 当受到伤害时，若生命值低于12，摸两张牌。

</details>

<details>
<summary>蜀</summary>

### 奔袭
使用牌后，触及距离+1（最多5）。\
攻击命中后，触及距离减2，摸1张牌。
### 火计
将副手上的一张基本牌转化为火攻。
### 看破
将副手上的一张锦囊牌转化为无懈可击。
### 集智
使用锦囊后，摸一张牌。
### 狂骨
CD 8s 攻击命中敌人时，如果受伤超过5则回血，否则摸一张牌。
### 烈弓
若不处于CD中，触及距离+13\
攻击命中时，伤害增加（13-距离，至少5）且不可被闪避。
### 仁德
主动技  你可以将主手上的一张牌交给其他玩家，然后你有概率回复5点生命值（回血CD 30s）。
### 铁骑
攻击时，若你有杀，你令对方的非锁定技失效，并有75%概率令其不可闪避。

</details>

<details>
<summary>吴</summary>

### 不屈
濒死时，有一定概率回复到5点生命值，然后获得一个“创”。*概率机制与三国杀类似*
### 国色
将副手上的一张闪转化为乐不思蜀。
### 流离
被攻击时，弃置一张牌并将伤害转移给10格内的其他生物。
### 苦肉
主动技  失去5点生命值，获得3张卡牌。
### 破军
CD 10s 大宝的技能：一键让敌方丢盔弃甲。
### 奇袭
CD 5s 将副手上的一张非基本牌转化为过河拆桥。
### 制衡
主动技  弃置主手上的一张牌并摸一张牌（小概率摸2）。\
每5秒加1使用次数，最多10次。

</details>

### 雷击
主动使用闪的同时召唤闪电。
### 乱击
将副手上的两张牌转化为万箭齐发。
### 滔乱
主动技  失去5点生命值，获得任意一张卡牌。
### 马术
同赤兔
### 飞影
同的卢

</details>

<details>
<summary>状态效果</summary>

## 状态效果
### 冷却、无敌、乐不思蜀、兵粮寸断、翻面、铁骑
用于控制卡牌或技能产生的效果，详见卡牌描述。
### 触及
用于还原三国杀-1马的机制，每级增加玩家1格远的触及距离。
### 近战防御
用于还原三国杀+1马的机制，每级增加玩家1格远的防御距离，仅对玩家生效（因为只有玩家手长）。\
在近战中，若攻击者的触及距离小于被攻击者的近战防御距离，则攻击无效。\
特别的，若近战防御距离大于等于3，则怪物的近战攻击无法生效。

</details>


