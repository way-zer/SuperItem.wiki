### Most simple example
Save it as hello.superitem.kts in plugins/Superitem/items
```kotlin
require(ItemInfo(Material.NAME_TAG,"&cHello SuperItem", listOf(”&aWelcome to use SuperItem“,"&a欢迎使用Superitem","&c This Item doesn't have other effect")))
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
