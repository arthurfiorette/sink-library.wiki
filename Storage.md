Para armazenar seus dados, esta biblioteca te oferece soluções bastantes práticas, com um pequeno sistema de caching, armazenamento em memória e auto-serialização via json. Siga o tutorial:

Como exemplo, usarei um simples objeto User para salvar, a classe UserDatabase para comunicar com o banco de dados e UserStorage para conectar qualquer request do plugin com o UserDatabase.

Veja as classes exemplos:

```java
public class User {

    public final UUID uuid;
    public int money;

    public User(UUID ownerId) {
	this.uuid = ownerId;
    }
}
```

```java
public class UserStorage extends Storage<User> {

    @Override
    public JsonObject serialize(User object) {
	return null;
    }

    @Override
    public User deserialize(JsonObject raw) {
	return null;
    }
    
}
```

```java
public class UserDatabase implements Database {

    @Override
    public void open() {}

    @Override
    public void close() {}

    @Override
    public void save(String key, JsonObject value) {}

    @Override
    public JsonObject get(String key) {
	return null;
    }

    @Override
    public List<JsonObject> getAll() {
	return null;
    }
}
```

Para a classe database, não iniciarei nenhuma conexão verdadeira, criarei um HashMap para exemplo.

```java
package com.github.hazork.customplugin.data;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import com.github.hazork.sinkspigot.data.Database;
import com.google.gson.JsonObject;

public class UserDatabase implements Database {

    private Map<String, JsonObject> database = new HashMap<>();

    @Override
    public void open() {
	// nothing because it's an map.
    }

    @Override
    public void close() {
	// nothing because it's an map.
    }

    @Override
    public void save(String key, JsonObject value) {
	database.put(key, value);
    }

    @Override
    public JsonObject get(String key) {
	return database.get(key);
    }

    @Override
    public List<JsonObject> getAll() {
	return new ArrayList<>(database.values());
    }
}
```

E na classe UserStorage é onde é criado as instruções para serialização e deserialização. Ultiliza o [Gson](https://github.com/google/gson#documentation) como biblioteca (Integrado no Spigot). 

```java
package com.github.hazork.customplugin.data;

import java.util.UUID;

import com.github.hazork.sinkspigot.data.Database;
import com.github.hazork.sinkspigot.data.storage.Storage;
import com.github.hazork.sinkspigot.uuid.FastUUID;
import com.google.gson.JsonObject;

public class UserStorage extends Storage<User> {

    public static final String UUID_NAME = "id";
    public static final String MONEY_NAME = "money";

    protected UserStorage(Database database) {
	super(database);
    }

    @Override
    public JsonObject serialize(User user) {
	JsonObject obj = new JsonObject();
	obj.addProperty(UUID_NAME, FastUUID.toString(user.uuid));
	obj.addProperty(MONEY_NAME, user.money);
	// Etc...
	return obj;
    }

    @Override
    public User deserialize(JsonObject json) {
	UUID uuid = FastUUID.parseUUID(json.get(UUID_NAME).getAsString());
	User user = new User(uuid);
	user.money = json.get(MONEY_NAME).getAsInt();
	return user;
    }
}
```
***
Mas ainda não acabou, para database, existe a MemoryDatabase, um simples armazenamento que normalmente é ultilizado para armazenamento em conjunto com um storage que não precisa ser persistido após o encerramento do plugin, como o armazenamento de inventários, eventos e etc. 
As unicas diferençãs são que o método open() cria um banco de dados limpo e o close esvazia.

```java
MemoryDatabase database = new MemoryDatabase();

database.open();
database.put(id, jsonObject);
database.close();
``` 
***
Se o caso do seu objeto para o Storage, for com objetos que o gson serializa automaticamente, seja ou não pela implementação do próprio gson usando  o método changeGson(Gson), você pode preferir pela Classe AutoStorage, em que não é nescessário extender nada:
```java 
AutoStorage<User> userStorage = new AutoStorage<>(database, User.class);

// Example of user:
class User {
  int money;
  String id;
  double xp;
}
```
***
Para um armazenamento efetivo (wait)