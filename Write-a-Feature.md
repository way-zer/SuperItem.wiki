## Overview
**Now superitem.kts has difficulty using custom feature**
**Now you can only use kotlin(or java)write a custom feature(not kts)**
## How to write a custom Feature
### What is a *Feature*
* Feature can use for a kind of feature.(custom Recipe,custom Durability or so on)
* Feature is a bridge of Item and configuration
* One *Item* can require a few feature
### Example
if it isn't *Item*,you should put it into Package *lib* 
```kotlin
package cf.wayzer.example.lib

class Durability(override val defaultData: Int) : Feature<Int>(), Feature.HasListener {
    override val listener: Listener
        get() = mListener //single-instance Listen(not bind to one Item)
        //get() = this //if you want bind to every single Item

    //Feature custom function(API)
    fun setDurability(item: ItemStack, now: Int = data) {}

    fun getDurability(item: ItemStack): Int {}

    companion object {
        private class MListener : Listener {
            @EventHandler(ignoreCancelled = true)
            fun onDurability(e: PlayerItemDamageEvent) {
                // ...
            }
        }

        private val mListener = MListener()
    }
}
```
#### About *defaultData*
you can use either primary type or custom class.
you can return it build by class parameters

#### Other
* If you need listen event,you can implement *HasListener*
* If you need other feature,you can implement *onPostLoad*
* If you need handle disableEvent(such as clearing potion effect),you can implement *OnDisable*
* You can use *item.require(xxx)* to dependon other *Feature*(maybe you should check item.has<xxx>()),and use it by *item.get<xxx>()*