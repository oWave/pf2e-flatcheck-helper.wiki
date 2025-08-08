This module has its own documentation available in Foundry. Click the "Open Docs" button at the top of the module settings.

This wiki is just a place for info about the flat check rule elements.

# Rule Elements

> **Still in development!** No guarantees that the rule elements you write now will work later. If you notice a bug or just something unclear, now is the best time to report/complain about that.

If you have no idea what rule elements are, please check out the system's introduction: <https://github.com/foundryvtt/pf2e/wiki/Quickstart-guide-for-rule-elements#introduction>

## Limitations

These REs do not work with [ephemeral effects](https://github.com/foundryvtt/pf2e/wiki/Quickstart-guide-for-rule-elements#ephemeral-effect). Instead, you can set `affects` to `origin` on the individual rule elements to have them trigger when that actor is targeted.

## Priorities

Rule elements with higher priorities override those that run earlier.
The default order is copied from the system's ActiveEffectLike
- add (20)
- downgrade (30)
- upgrade (40)
- override (50)

Quick example: If you have a RE that adds 1 to a flat DC, and another one that sets the DC (with downgrade, upgrade or override), the +1 will not work. If you are sure you it to stack, you can increase the priority to have the addition happen after the other RE.

## Shared properties.
All the custom REs have the following options:
- `affects`: Set to `origin` to have this rule element apply when the actor is the target of an action/roll
- `label`: If not set, this uses the item's (effect, feat, etc) name. You should set this to something short on items with long name to not break the UI.
- `predicate`: Works just like other [predicates](https://github.com/foundryvtt/pf2e/wiki/Quickstart-guide-for-rule-elements#predicates), but please check the Predicates (TODO) section to see how roll options work for these custom REs.
- `ignored`, `requiresEquipped` and `requiredInvestment` work just like any other RE

## Modify Flat DC
- `key`: `fc-ModifyFlatDC`
- `type`: `concealed` or `hidden` (TODO: Add the rest)
- `mode`: "add", "downgrade", "upgrade", or "override"
- `value`: If mode is add, the value is added to the DC. Multiple adds will stack. Use negative numbers to decrease the DC. For any other mode, the DC is set to the value. "downgrade" only applies when the DC was higher than the value, "upgrade" only applies when the DC was lower. "override" always set the DC to the value no matter what.

Example: Reduce the Hidden flat check DC by 2
```json
{
  "key": "fc-ModifyFlatDC",
  "type": "hidden",
  "mode": "add",
  "value": -2
}
```

## Treat Condition As
- `key`: `fc-TreatAs`
- `condition`: "observed", "concealed" or "hidden"
- `treatAs`: "observed", "concealed" or "hidden"
- `mode`: "downgrade", "upgrade", or "override"
Predicates are extra important here.

Example: Treat Invisible as Concealed instead of Hidden:
```json
{
  "key": "fc-TreatAs",
  "condition": "hidden",
  "mode": "downgrade",
  "treatAs": "concealed"
  "predicate": ["fc:origin:invisible"]
}
```

## Add Custom Flat Check
- `key`: `fc-AddCheck`
- `source`: The condition/trait that causes the check. You can set this to whatever you want, but any Modify DC rules will only apply if this value matches the modify rules `type`
- `baseDC`: The base DC of this check
- `slot`: Can be omitted. Defaults to the same as `source`. Every flat check has a slot, and only the highest DC in every slot will be displayed. You can set this to whatever you want, but if you want to avoid duplicate, the built-in slots are "grabbed", "deafened", "stupefied" and "target".
  - `target` is special. The flat check of this slot is displayed on the canvas when targeting a token.

Example: Synesthesia's DC 5 flat check on concentrate actions
```json
{
  "key": "fc-AddCheck",
  "baseDC": 5,
  "source": "concentrate",
  "predicate": [
    "item:trait:concentrate"
  ],
  "label": "Synesthesia"
}
```
