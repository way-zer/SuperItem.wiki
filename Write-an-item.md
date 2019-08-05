## Create with superitem.kts
### Most simple example
Save it as hello.superitem.kts in plugins/Superitem/items
```kotlin
require(ItemInfo(Material.NAME_TAG,
    "&cHello SuperItem", 
    listOf("&aWelcome to use SuperItem",
        "&a欢迎使用Superitem",
        "&c This Item doesn't have other effect")))
```
### More function
```kotlin
//Import some Class(see Bukkit Javadoc)
import org.bukkit.enchantments.Enchantment
import org.bukkit.entity.Player
import org.bukkit.event.EventHandler
import org.bukkit.event.EventPriority
import org.bukkit.event.entity.EntityDamageByEntityEvent

//Require Featues
require(ItemInfo(Material.IRON_AXE, "§4FLAMES AXE", listOf("§3 Use wisely")) { im, _ ->
    im.addEnchant(Enchantment.FIRE_ASPECT, 2, false)
    im.addEnchant(Enchantment.DAMAGE_ALL, 4, false)
})
require(CoolDown(600))
require(Recipe("2@0;377;399;377;258;377;399;377;0"))

//Listen to Event
listen<EntityDamageByEntityEvent>(priority = EventPriority.HIGHEST){e->
    if (e.damager is Player) {
        val p = e.damager as Player
        if (isItem(p.inventory.itemInMainHand)) {
            if (get<Permission>().hasPermission(p) && get<CoolDown>().isCoolDownOK(p)) {
                get<CoolDown>().add(p)
            } else
                e.damage = 1.0
        }
    }
}
```
### @file:ImportClass("SOME_CLASS")
* you can use it to add other plugin to *compile classpath*
* In default,the *compile classpath* only has [SuperItem.jar,Bukkit.jar]
* For one jar,you only need import once
* See [Mythicmobs_Support.superitem.kts](https://github.com/way-zer/SuperItem/wiki/_new#mythicmobs_supportsuperitemkts) for example
## Create with Kotlin (Tradition)
```kotlin
    package cf.wayzer.example
    
    //for full see items/src/main/kotin/Damascus_knife
    class Damascus_knife : Item() {
        lateinit var effect: Effect
    
        override fun loadFeatures() {
            require(ItemInfo(Material.IRON_SWORD, "§3大马士革刀",
                    listOf("§b§o特殊的冶炼方式", "§b§o让大马士革刀的纹路中", "§b§o含有一种奇特的化学物质", "§b§o小小的砍伤足以致人死地")))
            require(Recipe("2@0;0;265;0;265;265;280;42;0"))
            require(Effect(
                    Effect.EffectData(PotionEffectType.POISON, 300)
            ))
        }
    
        @EventHandler(priority = EventPriority.LOWEST)
        fun onAttack(e: EntityDamageByEntityEvent) {
            if (e.isCancelled) return
            if (e.damager is Player) {
                val p = e.damager as Player
                if (isItem(p.inventory.itemInMainHand) && get<Permission>().hasPermission(p)) {
                    if (!e.entity.isDead) {
                        get<Effect>().setEffect(e.entity as LivingEntity)
                    }
                }
            }
        }
    }

```
1. create an class extends *Item*
2. override function loadFeatures():  
    in this function,you should require features you need(Permission and Texture is default required)
3. Item is *Listener*,which means you can write your eventHandler
## Create with Kotlin DSL(you can use it by your own plugin)
```kotlin
//Import some Class(see Bukkit Javadoc)
import org.bukkit.enchantments.Enchantment
import org.bukkit.entity.Player
import org.bukkit.event.EventHandler
import org.bukkit.event.EventPriority
import org.bukkit.event.entity.EntityDamageByEntityEvent
//This don't have defaultImports
import cf.wayzer.SuperItem.ItemManager
import cf.wayzer.SuperItem.Item
import cf.wayzer.SuperItem.features.*

ItemManager.register("PACKAGE_NAME","ITEM_ID"){
    //The Content is similar to *superitem.kts*
    //Require Featues
    require(ItemInfo(Material.IRON_AXE, "§4FLAMES AXE", listOf("§3 Use wisely")) { im, _ ->
        im.addEnchant(Enchantment.FIRE_ASPECT, 2, false)
        im.addEnchant(Enchantment.DAMAGE_ALL, 4, false)
    })
    require(CoolDown(600))
    require(Recipe("2@0;377;399;377;258;377;399;377;0"))
    
    //Listen to Event
    listen<EntityDamageByEntityEvent>(priority = EventPriority.HIGHEST){e->
        if (e.damager is Player) {
            val p = e.damager as Player
            if (isItem(p.inventory.itemInMainHand)) {
                if (get<Permission>().hasPermission(p) && get<CoolDown>().isCoolDownOK(p)) {
                    get<CoolDown>().add(p)
                } else
                    e.damage = 1.0
            }
        }
    }
}
```