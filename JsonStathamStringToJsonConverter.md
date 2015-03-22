##JsonStathamStringToJsonConverter for Spring MVC

**After setting this up, please check out [JSON Statham with the Spring MVC](JSON Statham with the Spring MVC) to get more details about how to use JSON Statham with the Spring MVC framework.**

* This `JsonStathamStringToJsonConverter` will be added to JSON Statham later.

```java
/**
 * This project is licensed under the Apache License, Version 2.0
 * if the following condition is met:
 * (otherwise it cannot be used by anyone but the author, Kevin, only)
 *
 * The original JSON Statham project is owned by Lee, Seong Hyun (Kevin).
 *
 * -What does it mean to you?
 * Nothing, unless you want to take the ownership of
 * "the original project" (not yours or forked & modified one).
 * You are free to use it for both non-commercial and commercial projects
 * and free to modify it as the Apache License allows.
 *
 * -So why is this condition necessary?
 * It is only to protect the original project (See the case of Java).
 *
 *
 * Copyright 2009 Lee, Seong Hyun (Kevin)
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package org.elixirian.jsonstatham.spring.core.convert.converter;

import static org.elixirian.kommonlee.util.Objects.*;
import static org.elixirian.kommonlee.util.Strings.*;
import static org.elixirian.kommonlee.util.collect.Sets.*;

import java.lang.reflect.Array;
import java.util.Set;

import org.elixirian.jsonstatham.annotation.Json;
import org.elixirian.jsonstatham.core.JsonStatham;
import org.elixirian.kommonlee.reflect.Classes;

import org.springframework.core.convert.TypeDescriptor;
import org.springframework.core.convert.converter.ConditionalGenericConverter;

/**
 *
 * @author Lee, SeongHyun (Kevin)
 * @version 0.0.1 (2011-09-20)
 */
public class JsonStathamStringToJsonConverter implements ConditionalGenericConverter
{
  private final JsonStatham jsonStatham;

  public JsonStathamStringToJsonConverter(final JsonStatham jsonStatham)
  {
    this.jsonStatham = jsonStatham;
  }

  protected JsonStatham getJsonStatham()
  {
    return jsonStatham;
  }

  @Override
  public Set<ConvertiblePair> getConvertibleTypes()
  {
    return newHashSet(new ConvertiblePair(String.class, Object.class),
        new ConvertiblePair(String.class, Object[].class));
  }

  @Override
  public Object convert(final Object source, final TypeDescriptor sourceType, final TypeDescriptor targetType)
  {
    final Class<?> targetTypeClass = targetType.getType();
    final String json = (String) source;
    if (targetTypeClass.isArray())
    {
      final Class<?> componentType = targetTypeClass.getComponentType();
      if (isNullOrEmptyString(json))
      {
        return Array.newInstance(componentType, 0);
      }
      if (nullSafeTrim(json).startsWith("{"))
      {
        final Object array = Array.newInstance(componentType, 1);
        final Object componentFromJson = jsonStatham.convertFromJson(componentType, json);
        Array.set(array, 0, componentFromJson);
        return array;
      }
    }

    return isNullOrEmptyString(json) ? null : jsonStatham.convertFromJson(targetTypeClass, json);
  }

  protected boolean isSupportedJsonArray(final Class<?> theClass)
  {
    if (theClass.isArray())
    {
      final Class<?> componentType = theClass.getComponentType();
      final boolean isJsonObject = isSupportedJson0(componentType);
      return isJsonObject;
    }
    return false;
  }

  protected boolean isSupportedJson(final Class<?> theClass)
  {
    return isSupportedJson0(theClass);
  }

  private boolean isSupportedJson0(final Class<?> theClass)
  {
    @SuppressWarnings("unchecked")
    final boolean isJsonObject = Classes.hasAnySuperClassAnnotatedWith(theClass, Object.class, true, Json.class);
    return isJsonObject;
  }

  @Override
  public boolean matches(final TypeDescriptor sourceType, final TypeDescriptor targetType)
  {
    if (notEqual(String.class,
                 sourceType.getType()))
    {
      return false;
    }

    final Class<?> targetTypeClass = targetType.getType();
    final boolean isJsonObject = isSupportedJson(targetTypeClass) ||
                                 isSupportedJsonArray(targetTypeClass);

    return isJsonObject;
  }

}
```

##Spring Configuration
###Spring 3.0.x

```java
/**
 *
 */
package com.your.project.package.config;

import javax.inject.Inject;

import org.elixirian.jsonstatham.core.JsonStatham;
import org.elixirian.jsonstatham.core.convertible.JsonArrayCreator;
import org.elixirian.jsonstatham.core.convertible.JsonArrayWithOrderedJsonObjectCreator;
import org.elixirian.jsonstatham.core.convertible.JsonObjectCreator;
import org.elixirian.jsonstatham.core.convertible.OrderedJsonObjectCreator;
import org.elixirian.jsonstatham.core.reflect.ReflectionJsonStathams;
import org.elixirian.jsonstatham.core.reflect.json2java.DefaultJsonToJavaConfig;

import org.elixirian.jsonstatham.spring.core.convert.converter.JsonStathamStringToJsonConverter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.convert.support.GenericConversionService;
import org.springframework.web.bind.support.ConfigurableWebBindingInitializer;
import org.springframework.web.servlet.mvc.annotation.AnnotationMethodHandlerAdapter;
import org.springframework.web.servlet.mvc.annotation.DefaultAnnotationHandlerMapping;

/**
 * @author Lee, SeongHyun (Kevin)
 * @version 0.0.1 (2010-08-06)
 */
@Configuration
public class DispatcherServletConfiguration
{
//  @Inject
//  private JsonStatham jsonStatham;
//  Another configuration object should create it
//  OR have @Bean public JsonStatham jsonStatham() here.
//  Check out the following method.
  
  @Bean
  public JsonStatham jsonStatham()
  {
    final JsonObjectCreator orderedJsonObjectCreator = new OrderedJsonObjectCreator();
    final JsonArrayCreator orgJsonJsonArrayConvertibleCreator = new JsonArrayWithOrderedJsonObjectCreator();
    return ReflectionJsonStathams.newReflectionJsonStathamInAction(DefaultJsonToJavaConfig.builder(
        orderedJsonObjectCreator, orgJsonJsonArrayConvertibleCreator)
        .build());
  }

  @Bean
  public DefaultAnnotationHandlerMapping defaultAnnotationHandlerMapping()
  {
    final DefaultAnnotationHandlerMapping defaultAnnotationHandlerMapping = new DefaultAnnotationHandlerMapping();
    defaultAnnotationHandlerMapping.setOrder(0);
    return defaultAnnotationHandlerMapping;
  }

  @Bean
  public JsonStathamStringToJsonConverter jsonStathamStringToJsonConverter()
  {
    return new JsonStathamStringToJsonConverter(jsonStatham);
  }

  @Bean
  public GenericConversionService conversionService()
  {
    final GenericConversionService genericConversionService = new GenericConversionService();
    genericConversionService.addConverter(jsonStathamStringToJsonConverter());
    return genericConversionService;
  }

  @Bean
  public ConfigurableWebBindingInitializer webBindingInitializer()
  {
    final ConfigurableWebBindingInitializer configurableWebBindingInitializer = new ConfigurableWebBindingInitializer();
    configurableWebBindingInitializer.setConversionService(conversionService());
    return configurableWebBindingInitializer;
  }

  @Bean
  public AnnotationMethodHandlerAdapter annotationMethodHandlerAdapter()
  {
    final AnnotationMethodHandlerAdapter annotationMethodHandlerAdapter = new AnnotationMethodHandlerAdapter();
    final ConfigurableWebBindingInitializer webBindingInitializer = webBindingInitializer();
    annotationMethodHandlerAdapter.setWebBindingInitializer(webBindingInitializer);

    return annotationMethodHandlerAdapter;
  }
}
```


###Spring 3.2.x

```java
/**
 *
 */
package com.your.project.package.config;

import javax.inject.Inject;

import org.elixirian.jsonstatham.core.JsonStatham;
import org.elixirian.jsonstatham.core.convertible.JsonArrayCreator;
import org.elixirian.jsonstatham.core.convertible.JsonArrayWithOrderedJsonObjectCreator;
import org.elixirian.jsonstatham.core.convertible.JsonObjectCreator;
import org.elixirian.jsonstatham.core.convertible.OrderedJsonObjectCreator;
import org.elixirian.jsonstatham.core.reflect.ReflectionJsonStathams;
import org.elixirian.jsonstatham.core.reflect.json2java.DefaultJsonToJavaConfig;

import org.elixirian.jsonstatham.spring.core.convert.converter.JsonStathamStringToJsonConverter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.convert.support.GenericConversionService;
import org.springframework.web.bind.support.ConfigurableWebBindingInitializer;
import org.springframework.web.servlet.mvc.annotation.ResponseStatusExceptionResolver;
import org.springframework.web.servlet.mvc.method.annotation.ExceptionHandlerExceptionResolver;
import org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter;
import org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerMapping;
import org.springframework.web.servlet.mvc.support.DefaultHandlerExceptionResolver;

/**
 * @author Lee, SeongHyun (Kevin)
 * @version 0.0.1 (2010-08-06)
 */
@Configuration
public class DispatcherServletConfiguration
{
//  @Inject
//  private JsonStatham jsonStatham;
//  Another configuration object should create it
//  OR have @Bean public JsonStatham jsonStatham() here.
//  Check out the following method.
  
  @Bean
  public JsonStatham jsonStatham()
  {
    final JsonObjectCreator orderedJsonObjectCreator = new OrderedJsonObjectCreator();
    final JsonArrayCreator orgJsonJsonArrayConvertibleCreator = new JsonArrayWithOrderedJsonObjectCreator();
    return ReflectionJsonStathams.newReflectionJsonStathamInAction(DefaultJsonToJavaConfig.builder(
        orderedJsonObjectCreator, orgJsonJsonArrayConvertibleCreator)
        .build());
  }

  @Bean
  public RequestMappingHandlerMapping defaultAnnotationHandlerMapping()
  {
    final RequestMappingHandlerMapping defaultAnnotationHandlerMapping = new RequestMappingHandlerMapping();
    defaultAnnotationHandlerMapping.setOrder(0);
    return defaultAnnotationHandlerMapping;
  }

  @Bean
  public JsonStathamStringToJsonConverter jsonStathamStringToJsonConverter()
  {
    return new JsonStathamStringToJsonConverter(jsonStatham());
  }

  @Bean
  public GenericConversionService conversionService()
  {
    final GenericConversionService genericConversionService = new GenericConversionService();
    genericConversionService.addConverter(jsonStathamStringToJsonConverter());
    return genericConversionService;
  }

  @Bean
  public ConfigurableWebBindingInitializer webBindingInitializer()
  {
    final ConfigurableWebBindingInitializer configurableWebBindingInitializer = new ConfigurableWebBindingInitializer();
    configurableWebBindingInitializer.setConversionService(conversionService());
    return configurableWebBindingInitializer;
  }

  @Bean
  public RequestMappingHandlerAdapter annotationMethodHandlerAdapter()
  {
    final RequestMappingHandlerAdapter annotationMethodHandlerAdapter = new RequestMappingHandlerAdapter();

    final ConfigurableWebBindingInitializer webBindingInitializer = webBindingInitializer();
    annotationMethodHandlerAdapter.setWebBindingInitializer(webBindingInitializer);

    return annotationMethodHandlerAdapter;
  }

  // If you use Spring 3.2 and it doesn't handle the exception thrown by JSON Statham
  // when mapping @RequestParam, add the following three methods.

  @Bean
  public ExceptionHandlerExceptionResolver exceptionHandlerExceptionResolver()
  {
    final ExceptionHandlerExceptionResolver exceptionHandlerExceptionResolver = new ExceptionHandlerExceptionResolver();
    exceptionHandlerExceptionResolver.setOrder(1);
    return exceptionHandlerExceptionResolver;
  }

  @Bean
  public ResponseStatusExceptionResolver responseStatusExceptionResolver()
  {
    final ResponseStatusExceptionResolver responseStatusExceptionResolver = new ResponseStatusExceptionResolver();
    responseStatusExceptionResolver.setOrder(2);
    return responseStatusExceptionResolver;
  }

  @Bean
  public DefaultHandlerExceptionResolver defaultHandlerExceptionResolver()
  {
    final DefaultHandlerExceptionResolver defaultHandlerExceptionResolver = new DefaultHandlerExceptionResolver();
    defaultHandlerExceptionResolver.setOrder(3);
    return defaultHandlerExceptionResolver;
  }

}
```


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

Now the front-end can send a JSON object as a request parameter and the controller can understand it.

e.g)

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