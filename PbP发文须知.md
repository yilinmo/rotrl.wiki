# Formatting is Important

1. 不要以自己的身份发文。在自己的Account里面可以注册Character，然后在发文的时候可以Post as 角色名。
2. 角色说的话请使用[b]**加粗**[/b]
3. 角色独白请用[i]_斜体_[/i]
4. 发文请使用第三人称，因为一个thread里面人物一直在变换，很容易就搞不清楚”我“到底指的是谁。例如如下的四种叙事方式，第四种更容易阅读：
  * @ Minmaximus: “Can I see your sword?”
  * To Minmaximus “Can I see your sword?”
  * Psioney asks Minmaximus if he can borrow his sword.
  * Psioney walks over to where Minmaximus eating and asks "**Can I borrow your sword?**"

# Distinguish In Character and Out of Character (ooc) Text

* 所有超游的部分请用[ooc]超游部分[/ooc]变成蓝色，或者用[spoiler]隐藏部分[/spoiler]隐藏。
* 最终目的是帖子的内容应该很容易被整理成一个冒险日志。理想情况是所有非ooc或者spoiler的内容放到一起就是一段日志。发帖前考虑好新增加的东西能不能和之前的内容联系起来。

# Try to push things forward

增加每个post的信息量。比如如下的post：

> Hayls: Hayls趴在门A上听 [ooc]我可以听到什么吗？[/ooc]

这个post的信息量非常小。导致的结果就是做任何决定需要花很长时间。所以帖子应该尽可能这样写

> Hayls: Hayls趴在门A上听 [ooc]如果我听到什么异常，则通知我的同伴做好准备，然后开门。如果没有听到异常就直接开门[/ooc]
>
> [spoiler]如果门A后没有任何有意义的东西，则继续开门B[/spoiler]

# Spoiler is your friend

* Spoiler的语法是[spoiler=xx]spoiler内容[/spoiler]
* xx可以是看到spoiler内容的条件。例如xx可以是PC名（意味着只有这个PC可以看到），可以是Perception DC=25（意味着在后面帖子里面PC可以做一个Perception检定，大于25就可以看），或者是某种特殊能力。例如下面的内容：

> The angel spoke and all who heard it wept. ” आप अच्छी तरह से मनुष्यों किया है. स्वर्ग आप एक ऋण बकाया है.”
>
> [spoiler=天界语]You have done well mortals. Heaven owes you a debt.[/spoiler]
不懂天界语的PC理论上不知道spoiler里面隐藏的话。(玩家可以看，但是游戏里面的角色并不知道。当然推荐还是不要看。)

* 生成某种语言的文本可以用google translate。(例如上面的天界语实际上是Hindu语)

# All about combat

目前的处理思路的方式是:

1. GM会首先公布先攻以及马上可以行动的Group
2. 可以行动的pc可以按任意顺序行动，不一定要等前面结束。pc请尽可能详细描述所采用的行动，out of character部分可以用spoiler隐藏或者ooc标注。
3. GM同时结算所有PC的行动（注：如果PC一天没有行动，则视为放弃当前轮）。
 * 基于位置的结算（例如夹击，掩蔽，AOE的计算）采用either行动前的位置or行动后的位置，whichever is more beneficial to the player。例如战士本轮行动从敌人右边移动到了上边，则盗贼在敌人左边(因为战士起始在右边)和下边(因为战士结束在上边)的攻击都可以计算夹击。
 * 本次Group行动所释放的buff会立即对所有人生效，例如诗人唱歌的效果可以buff到所有人，即使有人在诗人前面post。唯一例外为haste的多一次攻击效果(或者其他会给PC提供额外动作的buff)，只有在下一次PC Group行动才会生效(haste的其他效果立即生效)。本轮结束的buff在当前group行动使依然对所有pc有效，在敌人开始行动时才会失效。例如bard结束唱歌，所有pc在这次行动中依然有唱歌的效果。再例如，牧师释放hide from undead在pc A，B，C身上。A对undead敌人进行全回合，则第一下攻击A视为隐形，之后A显形。之后B再次对undead进行全回合，第一下攻击B依然被视为隐形。假设C没有攻击动作。敌人回合开始时，ABC均丧失隐性效果。
 * Debuff同理。
4. 玩家可以开始Role Play上轮的行动，同时开始描述下轮的行动。

范例
> GM:先攻结果为Tod 4， Jozan 3， 敌人2， Aias 1
>
> Turn 1: **Tod, Jozan**(加粗部分为可以行动的group), 敌人， Aias
>***
>Tod：Tod绕到xx背后，劈出一刀(注意不要描述动作结果，因为没有结算)
>[spoiler=action]
>
>移动到A1位置（如果要考虑借机攻击问题请更详细描述自己的移动方式）
>
>[dice=弯刀] 1d20+5;1d8+1[/dice]
>
>(如果重击威胁就把重击的部分也投了，另外可以加很多if...then...，比如全回合向xx射两箭，如果第一箭把xx射死那么第二箭改射yy)
>
>[/spoiler]
***
>Jozan:[ooc]Soundburst，移动到B3[/ooc] 
>（如果战士的起始或者结束位置有一个不在SB的范围里面，则视为SB没有打到战士，另外这个post的顺序和先攻顺序无关。Jozan不需要等Tod的post。)
***
>GM：[spoiler=Tod]你成功的把xx砍死了[/spoiler]
>
>[spoiler=Jozan]Soundburst造成5点伤害，但是yy过了豁免检定[/spoiler]
>
>[ooc]yy向Tod冲过来，两爪爪一啮咬，对Tod造成了5点伤害[/ooc]
>
>Turn 1: Tod, Jozan, 敌人，**Aias**
>
>Turn 2:**Tod, Jozan**, 敌人， Aias
>***
>Tod:Tod一刀将xx的脑袋劈成了两半。(描述第一轮结算的结果，注意使用第三人称)
>[spoiler]全回合攻击yy[/spoiler] 
>（描述第二轮的动作）
>***
>Aias:[ooc]对yy利用rapid shot射出两箭[/ooc]
