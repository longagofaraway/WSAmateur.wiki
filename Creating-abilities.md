## About abilities in WSAmateur

Abilities are described in Ability Syntax Notation (ASN). Full reference can be found in docs/languageSpecification folder. An ability can be represented as a json document, but are kept in a game database in binary form. A couple of tools exist that can help in creating or editing an ability.

## Ability Maker

AbilityMaker is a UI tool for creating abilities. It is installed alongside the game. It is just a visual representation of a json document. When adding ability to the db, the database %AppData%/WSAmateur/development/cards.db is used (~/.local/share/WSAmateur/development folder on Linux). It won't be updated when the game updates.

An example of creating an ability with Ability Maker can be found here https://www.youtube.com/watch?v=NoodtvlMT7I

## jsonParser

jsonParser is a tool, that allows you to add abilities to the database in json format. It also allows you print existing abilities and edit them. Adding abilities using json format takes a lot of time, so AbilityMaker was created. jsonParser also works with the database in your %AppData%/WSAmateur/development folder (~/.local/share/WSAmateur/development on Linux).


## Ability Syntax Notation

The process of creating an ability is a process of filling certain fields in structures, defined in docs/languageSpecification folder, starting with the first structure 'Ability'. Examples of abilities can be found in docs/exampleJsonAbilities folder. You can also examine abilities that are already in the database using Ability Maker or jsonParser.

For example, let's create the following ability using json format:

`"[AUTO] When this card is placed from hand to the stage, look at up to 3 cards from the top of your deck, choose up to 1 character, show it to your opponent, put it into your hand and put the rest into your waiting room."`

First we'll look at how ability is defined in language specification. It's in docs/languageSpecification/ability.txt:

```
Ability {
  type AbilityType,
  ability Choice {
    AutoAbility,
    ContAbility,
    ActAbility,
    EventAbility
  }
}
```

Our ability's type is auto, so the json will look like this:

```
{
  "type": 2,
  "ability": {
    ...
  }
}
```

Next we have to fill the 'ability' field, and since its type will be AutoAbility, we'll look at its definition:

```
AutoAbility {
  activatesUpTo Uint8,
  keywords Array of Keyword,
  cost Choice {
    Cost,
    Nothing
  },
  trigger Trigger,
  effects Array of Effect
}
```

We'll write the following json:

```
{
  "type": 2,
  "ability": {
    "activatesUpTo": 0, // not setting the limit
    "keywords": [], // not using keywords
                    // skipping the cost field
    "trigger": {
      ...
    },
    "effects": {
      ...
    }
  }
}
```

### Filling the trigger

Now we need to describe the Trigger object and fill the array of Effect objects. Trigger is defined in trigger.txt as:

```
Trigger {
  type TriggerType
  trigger Choice {
    ZoneChangeTrigger,
    PhaseTrigger,
    StateChangeTrigger,
    TriggerRevealTrigger,
    OnPlayTrigger,
    OnAttackTrigger,
    OtherTrigger, 
    Nothing
  }
}
```

Our trigger's type is ZoneChangeTrigger, so we'll look at its definition and write the following:

```
... // describing only the trigger
{
  "type": 1,
  "trigger": {
    "target": [{
      "type": 1
    }],
    "from": 5,
    "to": 1
  }
}
```

The field 'from' is of type Zone. It can be found in basicTypes.txt. It is an enumeration, 5 is value for Hand, 1 for Stage. In the field 'target' we specify, to zone change of what cards should we react.

```
Target {
  type TargetType,
  targetSpecification Choice {
    TargetSpecificCards,
    Nothing
  }
}
```

In this case our target's type is 'thisCard' and we don't need to fill additional field TargetSpecificCards.

### Filling effects

Let's fill our first effect - "look at up to 3 cards from the top of your deck". Effects are described in effect.txt. The type of this effect is Look, and we are filling the structure 'Look'

```
"effects": [{
  "type": 12,
  "effect": {
    "number": {
      "mod": 2, // up to
      "value": 3
    },
    "place": {
      "pos": 1, // from the top
      "zone": 3, // deck
      "owner": 1 // player's deck
    },
    "valueType": 1 // not 'Look at X cards'
  }
}]
```

This is pretty straightforward. Now let's describe the second effect - 'choose up to 1 character'

```
{
  "type": 2,
  "effect": {
    "executor": 1,
    "targets": [{
      "target": {
        "type": 3, // specificCards
        "targetSpecification": {
          "mode": 0, // not relevant here
          "number": { // specifying number of cards to choose
            "mod": 2 // up to
            "value": 1
          },
          "card": { // it's a card filter
            "cardSpecifiers": [{
              "type": 1, // type of card
              "specifier": 1 // character
            }]
          }
        }
      },
      "placeType": 1 // choosing from cards we are looking at
                     // do not specify Place here, because placeType told us where to choose
    }],
    "excluding": [] // not used here
}
```

Now we'll make the next effect - 'show it to your opponent'. It's a RevealCard effect.

```
{
  "type": 3,
  "effect": {
    "type": 2, // cards that we have chosen
    "number": { // number is not relevant here, we'll reveal all of the chosen cards
      "mod": 1,
      "value": 1
    },
             // card filter is omitted in case of reveal type 'chosenCards'
  }
}
```

The next effect is 'put it into your hand'. It is a MoveCard effect.

```
{
  "type": 4,
  "effect": {
    "executor": 1, // the player
    "target": {
      "type": 2 // chosen cards
    },
    "from": {
      "mod": 0, // not relevant here
      "zone": 3, // deck
      "owner": 1 // player
    },
    "to": [{
      "mod": 0, // not relevant here
      "zone": 5, // hand
      "owner": 1 // player
    }],
    "order": 0 // if the card doesn't say anything about the order, set notSpecified here
  }
}
```

The final effect is 'put the rest into your waiting room'. It's also a MoveCard effect, just set the target type to 'restOfTheCards'.
You can now insert this effect to jsonParser and press 'Parse'. If the correct translation is printed, everything is fine and you can add the ability to the card you want