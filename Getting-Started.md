# Getting Started with JSON Statham

## Get JSON Statham
### Maven Users

```xml
  <repositories>

    <repository>
      <id>kevin-public-snapshots</id>
      <name>Kevin's Public Snapshots</name>
      <url>http://nexus.lckymn.com/content/repositories/kevin-public-snapshots</url>
      <releases>
        <enabled>false</enabled>
      </releases>
      <snapshots>
        <enabled>true</enabled>
      </snapshots>
    </repository>
    <repository>
      <id>kevin-public-releases</id>
      <name>Kevin's Public Releases</name>
      <url>http://nexus.lckymn.com/content/repositories/kevin-public-releases</url>
      <releases>
        <enabled>true</enabled>
      </releases>
      <snapshots>
        <enabled>false</enabled>
      </snapshots>
    </repository>

  </repositories>
```

```xml
  <dependencies>

    <dependency>
      <groupId>org.elixirian</groupId>
      <artifactId>json-statham</artifactId>
      <version>0.2.54-SNAPSHOT</version>
    </dependency>

  </dependencies>
```
### Download
It will be added... 


## Create JSON Statham object
```java
import org.elixirian.jsonstatham.core.JsonStatham;
import org.elixirian.jsonstatham.core.reflect.ReflectionJsonStathams;

```
```java


final JsonStatham jsonStatham = ReflectionJsonStathams.newReflectionJsonStathamInAction();

```
## Converting Java object to JSON / JSON to Java object
 * Target object:

```java
import org.elixirian.jsonstatham.annotation.Json;
import org.elixirian.jsonstatham.annotation.JsonField;

@Json
public class Pojo
{
  @JsonField
  private final long id;

  @JsonField
  private final String name;

  @JsonField
  private final String address;

  public Pojo(long id, String name, String address)
  {
    this.id = id;
    this.name = name;
    this.address = address;
  }
}

```

 * Java to JSON

```java
final Pojo pojo = new Pojo(5, "Kevin Lee", "123 ABC Street");
final String result = jsonStatham.convertIntoJson(pojo);
System.out.println(result);

```
  * Result: (Indentation is not supported yet but will be soon)

```javascript
{"id":5,"name":"Kevin Lee","address":"123 ABC Street"}
```

 * JSON to Java

```java
final String json = "{\"id\":5,\"name\":\"Kevin Lee\",\"address\":\"123 ABC Street\"}";
final Pojo pojo = jsonStatham.convertFromJson(Pojo.class, json);
```


## JSON Statham with the Spring MVC

**For more details, please check out the [JSON Statham with the Spring MVC](JSON Statham with the Spring MVC) page.**


```java
import java.math.BigDecimal;
import java.math.BigInteger;

import org.elixirian.jsonstatham.annotation.Json;
import org.elixirian.jsonstatham.annotation.JsonField;

@Json
public class Product
{
  @JsonField
  private final Long id;

  @JsonField
  private final String name;

  @JsonField
  private final BigDecimal price;

  @JsonField
  private final BigInteger quantity;

  public Product(final Long id, final String name, final BigDecimal price, final BigInteger quantity)
  {
    this.id = id;
    this.name = name;
    this.price = price;
    this.quantity = quantity;
  }

  // remainder omitted...
}

```

* If the front-end sends the following JSON object as a request parameter, the controller can understand it (**No need** to do `request.getParameter("paramName")` anymore).

```
http://app-url.com/product-management/add/product?product={
  "id":null,
  "name":"Product A",
  "price":100.50,
  "quantity":100
}
```
* Notice that using the URL with the query String above is the same as using `GET` method, yet the following Spring controller code allows only `POST` method so in your app, you need to use `POST` method (it's recommended for saving data) to make it work or you can add `RequestMethod.GET` to the controller method (not recommended).

* Controller example:

```java
@Controller
@RequestMapping("/product-management")
public class ProductController
{
  @RequestMapping(method = { RequestMethod.POST }, value = "/add/product")
  public ModelAndView addProduct(@RequestParam final Product product)
  {
    // your code here...
  }

  @RequestMapping(method = { RequestMethod.POST }, value = "/add/products")
  public ModelAndView addProducts(@RequestParam final Product[] products)
  {
    // your code here...
  }
}
```

**For more details, please check out the [JSON Statham with the Spring MVC](JSON Statham with the Spring MVC) page.**




## JSON Statham with Hibernate
Since the entity objects are proxied by Hibernate (internally by Javassist), getting the object fields directly from the object won't work.  In this case, using ```@ValueAccessor``` (```org.elixirian.jsonstatham.annotation.ValueAccessor```) can easily solve the issue.
```java
import java.math.BigDecimal;
import java.math.BigInteger;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;

import org.elixirian.jsonstatham.annotation.Json;
import org.elixirian.jsonstatham.annotation.JsonField;
import org.elixirian.jsonstatham.annotation.ValueAccessor;

@Json
@Entity
public class Product
{
  @ValueAccessor
  @JsonField
  @Id
  @GeneratedValue(strategy = GenerationType.IDENTITY)
  @Column(name = "product_id")
  private Long id;

  @ValueAccessor
  @JsonField
  @Column(name = "product_name")
  private String name;

  @ValueAccessor
  @JsonField
  @Column(name = "price")
  private BigDecimal price;

  @ValueAccessor
  @JsonField
  @Column(name = "quantity")
  private BigInteger quantity;

  public Product(final Long id, final String name, final BigDecimal price, final BigInteger quantity)
  {
    this.id = id;
    this.name = name;
    this.price = price;
    this.quantity = quantity;
  }

  public Long getId()
  {
    return id;
  }

  public String getName()
  {
    return name;
  }

  public BigDecimal getPrice()
  {
    return price;
  }

  public BigInteger getQuantity()
  {
    return quantity;
  }

  // remainder omitted...
}
```


## Use Low-Level API
* Currently JSON Statham doesn't work on Android since it uses [ASM](http://asm.ow2.org), a bytecode manipulation libarary. Supporting Android will be done in the future.  Until then, you can still use JSON Statham by using low-level API. It is just like using [org.json](http://www.json.org/java/index.htm) library (yet JSON Statham's low-level API is supposed to work faster than org.json). It is certainly not convenient to use but can be an workaround for now.

### JsonObject

```java
import org.elixirian.jsonstatham.core.convertible.JsonObject;
import org.elixirian.jsonstatham.core.convertible.OrderedJsonObjectCreator;

//...

  final String jsonString = "{\"id\":1,\"name\":\"Kevin\"}";
  final OrderedJsonObjectCreator orderedJsonObjectCreator = new OrderedJsonObjectCreator();
  final JsonObject jsonObject = orderedJsonObjectCreator.newJsonObjectConvertible(jsonString);

  System.out.println("JsonObject test");
  final Integer id = jsonObject.get("id");
  final String name = jsonObject.get("name");
  System.out.println("id: " + id);
  System.out.println("name: " + name);
```

Result:
```
JsonObject test
id: 1
name: Kevin
```


### JsonArray
```java
import org.elixirian.jsonstatham.core.convertible.JsonArray;
import org.elixirian.jsonstatham.core.convertible.JsonArrayWithOrderedJsonObject;
import org.elixirian.jsonstatham.core.convertible.JsonArrayWithOrderedJsonObjectCreator;
import org.elixirian.jsonstatham.core.convertible.JsonObject;

//...

  System.out.println("JsonArray test");
  final String jsonArrayString =
    "[" + "{\"id\":1,\"name\":\"Kevin\"},{\"id\":2,\"name\":\"John\"},{\"id\":3,\"name\":\"Tom\"}" + "]";
  final JsonArrayWithOrderedJsonObjectCreator jsonArrayWithOrderedJsonObjectCreator =
    new JsonArrayWithOrderedJsonObjectCreator();
  final JsonArray jsonArray = jsonArrayWithOrderedJsonObjectCreator.newJsonArrayConvertible(jsonArrayString);

  for (int i = 0, length = jsonArray.length(); i < length; i++)
  {
    final JsonObject json = jsonArray.get(i);
    final Integer id = json.get("id");
    final String name = json.get("name");
    System.out.println("id: " + id);
    System.out.println("name: " + name);
    System.out.println();
  }

  // OR
  for (final Object element : jsonArray)
  {
    final JsonObject json = (JsonObject) element;
    final Integer id = json.get("id");
    final String name = json.get("name");
    System.out.println("id: " + id);
    System.out.println("name: " + name);
    System.out.println();
  }
```

Result:
```
JsonArray test
id: 1
name: Kevin

id: 2
name: John

id: 3
name: Tom
```