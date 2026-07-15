This module has its own documentation available in Foundry. Click the "Open Docs" button at the top of the module settings.

This wiki is just a place for info about the flat check rule elements.

# Rule Elements

If you have no idea what rule elements are, please check out the system's introduction: <https://github.com/foundryvtt/pf2e/wiki/Quickstart-guide-for-rule-elements#introduction>

## Important stuff

### Limitations

These REs do not work with [ephemeral effects](https://github.com/foundryvtt/pf2e/wiki/Quickstart-guide-for-rule-elements#ephemeral-effect). Instead, you can set `affects` to `origin` on the individual rule elements to have them trigger when that actor is targeted.

### Priorities

Rule elements with higher priorities override those that run earlier.
The default order is copied from the system's ActiveEffectLike
- add (20)
- downgrade (30)
- upgrade (40)
- override (50)

Quick example: If you have a RE that adds 1 to a flat DC, and another one that sets the DC (with downgrade, upgrade or override), the +1 will not work. If you are sure you it to stack, you can increase the priority to have the addition happen after the other RE.

### Shared properties
All the custom REs have the following options:
- `affects`: Set to `origin` to have this rule element apply when the actor is the target of an action/roll
- `label`: If not set, this uses the item's (effect, feat, etc) name. You should set this to something short on items with long name to not break the UI.
- `predicate`: Works just like other [predicates](https://github.com/foundryvtt/pf2e/wiki/Quickstart-guide-for-rule-elements#predicates), but please check the Predicates section below.
- `ignored`, `requiresEquipped` and `requiredInvestment` work just like any other RE

### Predicates and RollOptions
TreatAs and ModifyDC have three custom roll options available in predicates:
| RollOption | Description |
| --- | --- |
| `fc:type:<type>` | Type of flat check, like `hidden`, `concealed`, `grabbed`, `deafened` or `stupefied` |
| `fc:base-dc:<dc>`| Base DC of the check, before REs modify it |
| `fc:origin:<origin>`| What's causing the check, like `hidden`, `concealed`, `darkness`, `dim-light`, `invisble` or `magical-darkness` |
| `self:fc-light:<light>` & `target:fc-light:<light>`| Light level of the rollers and origins token. `bright`, `dim` or `dark` |

> [!NOTE]
> The rolloptions are only avaible in TreatAs and ModifyDC, not in any other rule elements.

The custom roll options will not show in the system's roll inspector. Instead, you can enable extra logging in your browser console:
```js
game.modules.get("pf2e-flatcheck-helper").debug.re = true
```

Keep in mind that flat checks may also be shown for messages that do not contain a roll (like posting an action or spell to chat).

## Modify Flat DC
- `key`: `fc-ModifyFlatDC`
- `type`: The flat check this RE applies to. Can be any string, like `concealed`, `hidden` or `grabbed`
- `mode`: `add`, `downgrade`, `upgrade`, or `override`
- `value`: If mode is add, the value is added to the DC. Multiple adds will stack. Use negative numbers to decrease the DC. For any other mode, the DC is set to the value. `downgrade` only applies when the DC was higher than the value, `upgrade` only applies when the DC was lower. `override` always set the DC to the value no matter what.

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
- `condition`: `observed`, `concealed`, `hidden`, or `all`
- `treatAs`: `observed`, `concealed` or `hidden`
- `slug`: Required on this RE
- `mode`: `downgrade`, `upgrade`, or `override`

Example: Revealing Light - Treat Invisble as Concealed instead of Hidden. This RE would go on an effect put on the affected creature
```json
{
  "key": "fc-TreatAs",
  "affects": "origin",
  "condition": "hidden",
  "mode": "downgrade",
  "treatAs": "concealed",
  "predicate": [
    "fc:origin:invisible"
  ],
  "slug": "revealing-light"
}
```

Example: Remove the Concealed flat check.  
Any check downgraded to observed will no longer show. If you still want to see it, use ModifyDC and set the DC to 0 instead.
```json
{
  "key": "fc-TreatAs",
  "condition": "concealed",
  "mode": "downgrade",
  "treatAs": "observed",
  "slug": "blind-fight"
}
```

## Add Custom Flat Check
- `key`: `fc-AddCheck`
- `type`: The condition/trait that causes the check. You can set this to whatever you want, but any Modify DC rules will only apply if this value matches the modify REs `type`
- `slug`: Required on this RE to identify the origin of this check
- `baseDC`: The base DC of this check
- `slot`: Can be omitted. Defaults to the same as `type`. Every flat check has a slot, and only the highest DC in every slot will be displayed. You can set this to whatever you want, but if you want to avoid duplicate, the built-in slots are `grabbed`, `deafened`, `stupefied` and `target`.
  - `target` is special. The flat check of this slot is displayed on the canvas when targeting a token.

Example: Synesthesia's DC 5 flat check on concentrate actions
```json
{
  "key": "fc-AddCheck",
  "type": "concentrate",
  "baseDC": 5,
  "predicate": [
    "item:trait:concentrate"
  ],
  "label": "Synesthesia",
  "slug": "synesthesia"
}
```
