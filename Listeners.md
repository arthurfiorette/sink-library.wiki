Com a sink library, a criação de listeners é muito mais simples. Veja uma implementação:
```java
package com.github.hazork.customplugin;

import java.util.logging.Level;

import org.bukkit.event.EventHandler;
import org.bukkit.event.block.BlockPlaceEvent;

import com.github.hazork.sinkspigot.SinkPlugin;
import com.github.hazork.sinkspigot.listener.SinkListener;

public class CustomListener extends SinkListener {

    public CustomListener(SinkPlugin owner) {
	super(owner);
    }

    @Override
    @EventHandler // Não esqueça desta anotação importante.
    public void onBlockPlace(BlockPlaceEvent event) {
	// Inherited from SinkHelper
	log(Level.INFO, "Bloco colocado: " + event.getBlock().getType().toString());
    }

}

```
Esta classe tem a maioria dos eventos do spigot para simples auto-complete de sua IDE e padronização dos nomes de métodos, além de um simples registro:
```java
package com.github.hazork.customplugin;

import com.github.hazork.sinkspigot.SinkPlugin;
import com.github.hazork.sinkspigot.Sinks;

public class CustomPlugin extends SinkPlugin {

    private CustomListener listener = new CustomListener(this);
    
    @Override
    public void onEnable() {
	listener.register();
	// or
	addRegistrables(listener);
    }

    @Override
    public void onDisable() {}
}
```