There are several options when using .properties files in Spring.

## @Value annotation
You can use this annotation on an individual field in a class to automatically populate the field with the value from the properties file. For this to work properly, Spring must know about the properties file in the appropriate context.

For example, in an app-servlet.xml:
```
<context:annotation-config></context:annotation-config>
<util:properties id="urls" location="classpath:app.properties"/>
```
Note the first line enables values to be inserted into fields that are autodiscovered by Spring. Instead of the annotation-config, you can use `context:component-scan`. The component-scan will do everything that annotation-config does plus more.

Now that the properties file is included in the Spring context, you can use the values held within it. To do this, simply declare a String field in your class and use the `@Value("#{propFile.property}")` annotation.