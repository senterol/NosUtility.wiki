# Original structure:

### VNUM 0

### NAME ztsXe

### GROUP 0 0

### STYLE 0 0 0 0 0

### EFFECT 0 0

### TIME 0 0

### 1ST 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0

### 2ST 0 0 0 0 0 0 0 0 0 0 0 0

### LAST 0 0

### DESC ztsXe

***

# Structure analyzed:

### VNUM -> CardId / Buff VNum

### NAME Card/Buff Name

### GROUP BuffGroup Level

### STYLE BuffEffectType BuffType 0* SendBuffEffect Rank**

### EFFECT GraphicEffect IconId

### TIME Duration Delay

### 1ST CardType BCardSubType 0* ThirdData FirstData SecondData CardType BCardSubType 0* ThirdData FirstData SecondData CardType BCardSubType 0* ThirdData FirstData SecondData

### 2ST BCardType BCardSubType 0* ThirdData FirstData SecondData BCardType BCardSubType 0* ThirdData FirstData SecondData

### LAST TimeoutBuff TimeoutBuffChance

### DESC Card/Buff Description

***

## * -> This value is always 0

## ** -> This value is used for Buff that have different level. F, E, D, C ~

***

# More Detail:

## In 1ST and 2ST, the FirstData and the SecondData (values) must be multiplied by 4. Therefore, if we want to say "20" in the description, 80 must be entered here

## IsLevelDivided = FirstData value +2

## IsLevelScaled = FirstData value +1