# KubeJs
Currently, only item creation in KubeJs is supported.

## Custom tools
When creating custom items with KubeJs, like in this tutorial: [Item Registry Tutorial](https://kubejs.com/wiki/tutorials/item-registry) there is one critical piece to know when creating an item. It must have a tag! I'm not sure why they don't add it automatically, but that isn't the case. Always be sure to use _tag(resourceLocation)_

### Example
**items.js:**
```
StartupEvents.registry('item', event => {
    event.create('thing', 'axe').tier('diamond').attackDamageBaseline(100.0).texture('layer0', 'survivalistessentials:item/crude_hatchet').tag("minecraft:axes") // <-- This works!
    event.create('thing', 'axe').tier('diamond').attackDamageBaseline(100.0).texture('layer0', 'survivalistessentials:item/crude_hatchet') // <-- This doesn't work!!!
}