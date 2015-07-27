JavaScript is a prototypal language, which means that when you ask for `myobject.foo`:

1. The JS engine asks if `myobject` has it's "own" `foo` property

2. If not, the engine looks at `myobject`'s *prototype* object to see if it has a `foo` property

3. And so on, next using the prototype's prototype, etc.

This is great for modelling unit stats: instance-specific stats like `hp`, `xp`, ad `moveLeft` exists as the unit's "own" properties, while type-specific properties like `maxHp`, `maxXp`, and `move` exist on the unit's prototype.

Even better, this allows for units that don't quite fit their type's stats. For example, units that have the *intelligent* property have a lower `maxXp`, etc. We can implement this by making an *instance* possess its own `maxXp` property. That way, when code asks for `instance.maxXp`, it will normally use the `maxXp` property on the instance's prototype, but for intelligent units (who have a `maxXp` set directly on the instance), the property lookup with terminate with the instance's own `maxXp` property and not propagate up to the instance's prototype.

Each unit type is represented by a separate prototype object, generated from the JSON files in `/static/data/units/`. Each of those prototype objects also has its *own* prototype: the master unit prototype (`unitLib.unitProto` in `/static/shared/unit.js`), which defines functions used universally by each and every unit, like `getCoverOnSpace` and `selectDefense`.


Consider a Grunt unit who has a *resilient* attribute that gives 4 bonus max HP:

```
----------------------------
|  Unit instance           |
|    hp: 7,                |
|    xp: 2,                |
|    moveLeft: 1,          |
|    maxHp: 28             |
|    type: "grunt"         |
|                          |
|    [[prototype]]:        |
|       Grunt prototype    |
--------------|-------------
              |
              |
              V
-------------------------------
| Grunt prototype object      |
|   maxHp: 24,                |
|   maxXp: 30,                |
|   move: 5                   |
|                             |
|   [[prototype]]:            |
|      Master Unit Prototype  |
--------------|----------------
              |
              V
--------------------------------
| Master unit prototype obj    |
|   selectDefense: function,   |
|   getCoverOnSpace: function, |
|   drawHpBar: function        |
|                              |
|   [[prototype]]:             |
|      Object prototype        |
--------------------------------
```

From this, you can see that `hp` comes from the instance, `maxXp` comes from the Grunt prototype, and `drawHpBar` comes from the master unit prototype. What makes this Grunt special is that the `maxHp` property comes from the instance directly, rather than the prototype, since this instance has a non-standard max HP.

One other noteworty use of prototyping is for unit attacks augmented by the *strong* or *dextrous* attribute, which increaces a unit's attack damage. A unit's attacks are represented as an array of objects. If we wanted to modify one of the attacks of a unit instance, we need to give that instance its own `attacks` property and fill it with an array of attacks. Instead of re-filling each attack object with its own properties, however, we have each `n`<sup>th</sup> attack object inherit from the `n`<sup>th</sup> attack object on the prototype `attacks` list.

```
+----------------------------------------+
| Unit instance                          |
|    attributes: ["strong"]              |
|                                        |
|    attacks:                            |
|           [{ damage: 9 },       { }]   |
|                 |                |     |
| [[prototype]]   |                |     |
+------|----------|----------------|-----+
       V          |                |
+-----------------|----------------|-------------+
\ Proto           |                |             |
|  attacks: [{    V             {  V             |
               damage: 8,         damage: 5      |
               number: 2,         number: 1,     |
               type: "melee"      type: "ranged" |
             },                 }]               |
|                                                |
+------------------------------------------------+
```

Here, the instance's `attacks[0]` inherits from the `attacks[0]` on the prototype, and the instance's `attacks[1]` inherits from the `attacks[1]` on the prototype. The instance's `attack[0]` specifies a different `damage` value, but gets all other property values from its prototype attack object.