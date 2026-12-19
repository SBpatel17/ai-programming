# Mission Log — LLM Final Project

**Student Name:** Sameer Patel
**GitHub Username:** SBpatel17
**Repository:** https://github.com/SBpatel17/ai-programming
**Semester:** [Fall/2026]

---

## How to Use This Log

Complete one section per mission **immediately after finishing that mission.** Do not wait until the end to fill everything in.

For each mission, you must provide:

1. **Checkpoint evidence** — screenshot or copied output proving the checkpoint passed
2. **Experiment documentation** — what you changed, what you expected, what actually happened, and your interpretation
3. **Answers to the three comprehension questions** — in your own words

**Reminder:** Commit and push this file to GitHub after every mission. Colab's filesystem is temporary.

---

## Mission 01 · Find the Signal

**Date completed:** 12/17/2026
**Checkpoint passed:** Yes

### Checkpoint Evidence
Mission 1 passed.


### Experiment

**What I changed:**
The sample size from 0 50 and 90 percent of the text

**What I expected:**
plain output

**What actually happened:**
'First Citizen:\nBefore we proceed any further, hear me speak.\n\nAll:\nSpeak, speak.\n\nFirst Citizen:\nYou are all resolved ra'

" flattering truth of sleep,\nMy dreams presage some joyful news at hand:\nMy bosom's lord sits lightly in his throne;\nAnd "

'?\n\nGREMIO:\nGood morrow, neighbour Baptista.\n\nBAPTISTA:\nGood morrow, neighbour Gremio.\nGod save you, gentlemen!\n\nPETRUCHI'

it added the formatting and the /n for what I assume are line breaks. some words were cut off and it keep the speaker labels and capitiolization.

**My interpretation:**
It looks like the model wants to learn the layout and structure of the text as a pattern including new lines between speakers and punctuation.

### Comprehension Questions

**1. What is the model's training objective?**
Predict the next token from the one before it.

**2. Which split changes the weights?**
Training

**3. Why keep validation separate?**
To test performance on unseen text. It shows if the moidel is learning patterns or memorizing text.

---

## Mission 02 · Invent an Alphabet

**Date completed:** 12/17/26
**Checkpoint passed:** Yes

### Checkpoint Evidence
'ried\nOf that wide gap, since it is in my'
'ied\nOf that wide gap, since it is in my '
Mission 2 passed.


### Experiment

**What I changed:**
I changed the BLOCK_SIZE to 8 and then 64. I added cells to do this without changing the orginal code. Probably redundant but it let me double check my steps without worry.
I also added a reveret cell and test.

**What I expected:**
by reducing the BLOCK_SIZE I expected less chacters getting encoded and decoded.

**What actually happened:**
8 'with her'
'ith her '
64 "m\nTo raise a spirit in his mistress' cir"
"\nTo raise a spirit in his mistress' circ"
**My interpretation:**
The text each row held changed, but the character shift happened still.

### Comprehension Questions

**1. Why do we use character tokens instead of words or subwords in this project?**
Becuase it lets us work with 65 characters vrs thousands of words

**2. What does it mean if encode → decode changes the phrase?**
It means the tokenizer is loosing information. 

**3. What does BLOCK_SIZE control, and what does BATCH_SIZE control?**
BLOCK_SIZE controls context length and BATCH_SIZE controls how many examples are processed together.

---

## Mission 03 · Make It Speak Badly

**Date completed:** 12/17/26
**Checkpoint passed:** Yes

### Checkpoint Evidence
0 4.73106575012207
100 3.535327434539795
200 2.934123992919922
300 2.682173728942871
400 2.5824098587036133

ROMEO:
ALULY: moJus!

ch oang tun,
3F siarewn BRINodoENGousorINGoy qunesizeeHejer! RYTo arereOLAsiHAneth try ithe:
MellyPu Y s tisale athy r wxatheO:!Sora dDovet ero II'shi r!
Da weris e h I they, mHALO eAnour? fne his rerthth NUEThercor ave hesheark or lagnof hethe
Anonad is; anous ! o ces, arell Pokiout'du hyovey; h m! :
BU! y.qus. LYThe ty ,Prit busYO appaveein do3R: reve ro my,
INGothe t whbrof 'd.
A

### Experiment

**What I changed:**
range(500) changed to range(20) and range(1000)

**What I expected:**
I expected the runs with more loops to be more "accurate"

**What actually happened:**
20
ROMEO:
dZJ yB&VsL,oaDo. e:bJR RLuarD:Kxj-ZlnEDPe?YHAYFb'jdMbYvvfCwfXqSNDHeE:JUC'egqS.KErp,etRcEYrKYBo.'t
Z.ED!PcT;TuaiD;ECz?yUyi,NVZL DbqX:OcOmmMvrxQuGoqcD?yyBscKwN.sTKtv$ ixDP yC:?Pidn:lk-Qo!-,mPeS'dQd.JMe&PsSmiDYTuEbsJpYLvjHSecJ ixD-sQsCy
&:GCiDKXzD,PyXT3DfiJDtUerxfAbjz'Buwi;EYaDf:;R$IFXyKBsZPSfnE&GsPCD$DoWIF!e
JIclKHEOPeQ!HEA
dn PK!-,&V;zZ.KsoGIpY3m:q'!fmPRGC3hSoDoT;RyT,;RhZ3miE fPCcqsk,BKtqJp&VVD!:&e

1000
ROMEO:


IS:
IO: de,
AREERYon lfrRY:
LENCOFak wad LI tll ar tret,
Thawi CENIOND:
STUEThevere h that ard;
The,-

NCasor; he ss,
s sar IXIN alar tthidot ded pllor ul.
D:
WAnd avay thet is gel w!
A:
Sardith he chas,qulang hodear
Wiree l tou.

Whane s,
COMARGL:
APly alomyo ouresanoumef y I:
Bepy.
'la tirverive brsesthen;
Anentexpil:XE m.

DWhellly, cemeppr,
ARovemathengreiroveaRICET:

Whe ge n ay.
Hes.
Anose


**My interpretation:**
For the 20 run, it looks to be almost entirely jibberish except for Romeo, because it was not trained with enough loops.
Compared to the 500 run the 1000 run had way better spacing, very silmilar formatting to the orginial. It tried to capliolize speakers and added the ":" after speakers. 
It also made the speakers all caps. All gibberish past that. but the small ammount of loop changes makes a huge difference.

### Comprehension Questions

**1. Why build a bigram model first when we know it will be bad?**
It helps create a baseline, makes error checking easier vrs a more complicated dataset.
**2. What are logits?**
Scores for each possible next character that are not normalized.
**3. What are the five important actions in the training loop?**
Predict, Measure Loss, Clear oldgradients, Backpropagate, Update the perameters.

---

## Mission 04 · Give It a Memory

**Date completed:** 12/17/26
**Checkpoint passed:** Yes

### Checkpoint Evidence

token IDs:       torch.Size([64, 128])
token vectors:   torch.Size([64, 128, 64])
context vectors: torch.Size([64, 128, 64])
logits:          torch.Size([64, 128, 65])



### Experiment

**What I changed:**
I was a bit lost here so I had to get gemini's help.
weights = torch.tril(torch.ones(time_steps, time_steps, device=device))
changed to
weights = torch.tril(torch.ones(time_steps, time_steps, device=device))
**What I expected:**
I assumed that the causal matrix would do better because it takes account for earlier embeddings.
**What actually happened:**
The results were the same

token IDs:       torch.Size([64, 128])
token vectors:   torch.Size([64, 128, 64])
context vectors: torch.Size([64, 128, 64])
logits:          torch.Size([64, 128, 65])
**My interpretation:**
The results did not differ, even though i thought they would. My guess it that the results were the same was because the idenitiy model doesnt loose the order of a phrase. where as taking the average would as in the causal matrix.

### Comprehension Questions

**1. Why is a token ID not enough—why do we need embeddings?**
The token ID is a label and carries no meaning. Embeddings give each ID a vector. 

**2. Why is position information necessary? (Think about "dog bites man" vs. "man bites dog")**
Without position information a model would see dog bits man and man bites dog as the same vector.
It allows the order to have context like we do in a language.

**3. What does the lower-triangular matrix enforce?**
It enforces that each position can not use future positions to cheat the training. 

---

## Mission 05 · Teach It What Matters

**Date completed:** 12/17/26
**Checkpoint passed:** Yes

### Checkpoint Evidence
It is lower triangular. It does not look ahead at all.

https://gyazo.com/7751b5bace8451dfea0db9901a856a3b


### Experiment

**What I changed:**
I removed the mask by removing        
 self.register_buffer(
            "causal_mask",
            torch.tril(torch.ones(block_size, block_size)),
        )
and
        weights = weights.masked_fill(
            self.causal_mask[:time_steps, :time_steps] == 0,
            float("-inf"),
        )

**What I expected:**
I expected the triangle to go away and the graph to be lit up across the entire spectrum.
**What actually happened:**
What I expected happened. The code begain to look ahead instead of only looking behind
https://gyazo.com/947e63b2dbc19f820eec8bcacebd999f

**My interpretation:**
Because the model can look ahead without the mask, it will shown low loss but it is cheating not predicting.
It should make the output less accurate without the mask since it can look ahead and cheat.

### Comprehension Questions

**1. What are query, key, and value in one sentence each?**
Query: what this position is looking for
Key: what each position can match
Value: the information each position can pass forward

**2. Why do we scale the dot products by head_size ** -0.5?**
It keeps the scores in a more managable range

**3. Why must the mask be applied before softmax?**
After softmax, negative infinity becomes zero probability. Future tokens cannot contribute.

---

## Mission 06 · Assemble the Transformer

**Date completed:** 12/17/26
**Checkpoint passed:** Yes

### Checkpoint Evidence

torch.Size([64, 128, 65])
4.359933853149414
Parameters: 824,897


### Experiment

**What I changed:**

num_layers=x

1 Layer

torch.Size([64, 128, 65])
4.301176071166992
Parameters: 231,233

2 Layer

torch.Size([64, 128, 65])
4.334599018096924
Parameters: 429,121

4 Layer

torch.Size([64, 128, 65])
4.3287153244018555
Parameters: 824,897

**What I expected:**
I expected the logits to stay the same but the peramters to increase.

**What actually happened:**
1 layer 231,233
2 layer 429,121
4 layer 824,897

**My interpretation:**
because of the parameter increase due to multiple layers I belive that the the training time will increase the more layers there are.

### Comprehension Questions

**1. Why does one attention head need multiple heads (multi-head attention)?**
It technically does not need multiple heads. However multple heads allows the head to to predict several things at once, such as spelling, the start of a line and the like.

**2. What is the role of the feed-forward layer compared to attention?**
Attention lets each position gather information from earlier positions. 
The feed-forward layer lets each position process what it gathered on its own.

**3. What is the purpose of residual connections?**
A residual connection means each layer adds a note to what it was handed instead of rewriting it from scratch.

---

## Mission 07 · Bring It to Life

**Date completed:** 12/17/26
**Final checkpoint passed:** Yes

### Final Checkpoint Verification

- [X] Training and validation losses are finite
- [X] Both improve during at least part of training
- [X] The model generates without exceeding the context window
- [X] Low and high temperatures produce visibly different samples
- [X] The checkpoint saves successfully
- [X] I can explain why this is a base model, not a chatbot

### Checkpoint Evidence
0 {'train': 4.368464469909668, 'val': 4.361659049987793}
250 {'train': 2.4739112854003906, 'val': 2.490522861480713}
500 {'train': 2.330857276916504, 'val': 2.344613552093506}
750 {'train': 2.16020131111145, 'val': 2.1904783248901367}
1000 {'train': 2.022324323654175, 'val': 2.080929756164551}
1250 {'train': 1.9273567199707031, 'val': 2.0045926570892334}


TEMPERATURE 0.5

ROMEO:
Now and the still or sean the come the their will with shall ould ent
That surk the pritil the have the will of the would the hee,
This shat he son leave of a the ding the pleares of this in spill
in the the stire of the poses the stake
To the so this course frair and of thim by lise the sour love their and weare
And the mouse dent, spere of so las

TEMPERATURE 0.9

ROMEO:
Thad will a to greforne to such thall
To farms, all humbe pest it of tainsain?

Secour ERCANGIUS:
I loven is shill not thy rit loves clonurs;
And by wifill shall life vock blides weenct,
I and knoth cupess belive bothis stromed be thimbourble,
Come he pride hem for wirse. With which mith of is.

ESISBELY:
Lord! it swe uscought, hord coured have pav

TEMPERATURE 1.3

ROMEO:
So, And you mad! and lachuth te-rrowak letch?
And disge, youl ner your be-my caciom!

SINCESIO:
How al jessinear: my.
Usam, twenten't for my bour father of my bat;
And I bear unt lood upraceseseds
Roy, mawee, traive a peaty by prurst!
King RFurspuctAidainke bother? let, tI the wafter,
They wififoul, she my anick reave, ware if good:
Sokiver
sulds m



### Final Experiment

**What I did:**
I generated 300 characters from the same prompt, with the same seed and settings (temperature 1.0, top_k 30), from three models: an untrained Transformer, the trained bigram from Mission 03, and the trained Transformer.

**The three outputs:**

**1. Random Transformer weights:**

ROMEO:
?vXT?fSM&OodXkNyzu$dX' !tuo;IBf:'DOI
xDZH&yAhapNSdI!r::
,TSUXI-EYZTUsXnZk:yKVargvaf
;WdvE&SHK$Yv;g?qP-Qp?naQMWk:X e;,Nhgm bNWwt kJ?nhO$$WgBZNb t,t&bd'qBBWq:nU$lTY.TGhhgjPQ c!MWXIz!bw hmajB'Np.wq!NMgcXaj!k EbNjFhPMGyzTt.BIqjpO!&f$j$gFFZDc-;!NGnhjWZfmyf3Mi?nDt&!o3 'f WfNegZxX.tMqI tYs&oIqMZnEctHjPUug

**2. Trained bigram model:**

ROMEO:
H:
I myscer oucond andrinu, eromerint. wh byo: r t oncesed n amerd icknen. bonem,&$s, h tonghot nd, w, fieacou t mOLAUM--
CKIUCAn f ch by aCKINGLO! anfube s oumMut quo me omorn-s
O:
Cllotre,o F owind isorr hok isone  ce&je en, theld t ithomy stubad wie,
Tond pand Voree mir d had mys pumade,
amves th

**3. Trained Transformer:**

ROMEO:

For good Care show he: not nis but blood,
You which mand shall leck this ourmore ble of the fore
To kirs, o' be thing po coise and stray fall whath shing of Mone,
What pant his bumadk treate so to ind:
Hee jow bot dier-more mot'st you.

HERCK:
Whet where a not whot poan'd the kin the his wast,
He a


**My comparison:**

The random Transformer outputs pure gibberish. The bigram only remebers one character so it knows some spacing and short words,
but thats about it. The trained transfomer so it can finish words and keeps the formatting, but does not understand meaning
so it still does not make sense to read.

### Comprehension Questions

**1. What three questions must training answer? (What proves training worked?)**

Is training loss falling? Is validation loss also falling? Does sampled text become more structured?
They all have to be true because just one alone can be misleading.

**2. What does temperature change, and what does it not change?**
The temperature changes how random the model will sample. The higher the temperature the more "bold" the model will pick values.
Lower temperature will pick safe repetative characters, where as a higher temprature will pick riskier values.

**3. Why is this a base model, not a chatbot?**

This is only trained on Shakespere style text and not in conversation, so it can only try to mimic its training.

---

## Submission Checklist

Before submitting, confirm:

- [X] All seven mission sections complete
- [X] Every mission has checkpoint evidence
- [X] Every mission has a documented experiment with interpretation
- [X] Every mission has all three questions answered in my own words
- [X] This file is committed and pushed to GitHub
- [X] No secrets or tokens appear anywhere in this file

---

## Final Note

> "If you can only run the final cell, you ran a notebook. If you can explain those eight ideas, you built a language model."
>
> — lerabyte, llm-from-scratch


