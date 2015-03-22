
#JSON Statham with the Spring MVC
##JsonStathamStringToJsonConverter
* To use JSON Statham with Spring MVC, [JsonStathamStringToJsonConverter](JsonStathamStringToJsonConverter) should be used.
* [JsonStathamStringToJsonConverter](JsonStathamStringToJsonConverter) will be added to JSON Statham, but it's not available yet so for now, please use the code provided [>>here<<](JsonStathamStringToJsonConverter). It has how to set be up with Spring configuration.

##Usage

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

* If the front-end sends the following JSON object as a request parameter, the controller can understand it (**No need** to do `request.getParameter("paramName")` anymore).

```
http://app-url.com/product-management/add/product?product={
  "id":null,
  "name":"Product A",
  "price":100.50,
  "quantity":100
}
```

OR to invoke `addProducts`,

```
http://app-url.com/product-management/add/product?products={
  "id":null,
  "name":"Product A",
  "price":100.50,
  "quantity":100
}&products={
  "id":null,
  "name":"Product B",
  "price":55.00,
  "quantity":500
}&products={
  "id":null,
  "name":"Product C",
  "price":12.30,
  "quantity":1000
}
```

* Notice that using the URL with the query String above is the same as using `GET` method, yet the Spring controller code given here allows only `POST` method so in your app, you need to use `POST` method (it's recommended for saving data) to send the request in order to make the example code work or you can add `RequestMethod.GET` to the controller method (not recommended).


###With jQuery
* For more convenient use of JSON Statham with jQuery, I tweaked jquery-serialize-object. So it works well with JSON Statham.
Please visit [jquery-serialize-object (forked)](/Kevin-Lee/jquery-serialize-object) to find more about tweaked jquery-serialize-object.

**More explanation will be added later.**

