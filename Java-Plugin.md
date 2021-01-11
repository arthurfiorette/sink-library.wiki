# JavaPlugin - Explicação inicial.

Ao criar um plugin com a biblioteca, é praticamente nescessário fazer a sua classe estender SinkPlugin em vez de JavaPlugin. Você não deve se preocupar em erros, uma vez que SinkPlugin extende JavaPlugin.
```java
package com.github.hazork.customplugin;

import com.github.hazork.sinkspigot.SinkPlugin;

public class CustomPlugin extends SinkPlugin {
    
    @Override
    public void onEnable() {}

    @Override
    public void onDisable() {}

}
```

Como a extenção foi feita, automaticamente surgirá novos métodos, como treatException, log, addRegistrables e etc.
***
Também não será mais nescessário salvar a instancia de seu plugin, uma vez que a classe Sinks ajuda nisto:
```java
    CustomPlugin customPlugin = Sinks.from(CustomPlugin.class);
```
Não precisa se preocupar com instancias repetidas, pois Sinks se encarrega de verificar que nenhuma classe SinkPlugin seja instanciada duas vezes. Mas cuidado para não tentar acessar antes do plugin ser carregado pelo Spigot.
***
Para ajudar nas suas classes, a implementação de SinkHelper fará a chamada de métodos do plugin reduzida. Veja um exemplo:
```java
package com.github.hazork.customplugin;

import java.util.concurrent.TimeUnit;
import java.util.logging.Level;

import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;

import com.github.hazork.sinkspigot.*;
import com.github.hazork.sinkspigot.services.utils.SpigotServices;

public class CustomHandler implements SinkHelper {

    public void giveItemsAfter5Min(Player sender, ItemStack... items) {
	try {
	    			// Inherited from SinkHelper
	    boolean condition = getYmlFile("tasks.yml").getConfig(true)
		    .getBoolean("custom.boolean");

	    if (condition) {
		Runnable task = () -> {
		    SpigotServices.giveItens(sender, items);
		};

		// Inherited from SinkHelper
		runAsyncTask(task, 
			SpigotServices.asTicks(TimeUnit.MINUTES, 5));
	    } else {
		// Inherited from SinkHelper
		log(Level.WARNING, 
			"O player %s não pode executar foo()", sender.getName());
	    }
	} catch (Exception ex) {
	    // Inherited from SinkHelper
	    treatException(getClass(), ex,
		    "O player %s não conseguiu executar foo()", sender.getName());
	}
    }

    @Override
    public SinkPlugin getPlugin() {
	return Sinks.from(CustomPlugin.class);
    }
}
```