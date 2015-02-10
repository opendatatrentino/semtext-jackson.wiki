Welcome to the semtext-jackson wiki!

Currently, in the module [semtext-nltext]() we support the following conversions:

  * NLText to SemText 
  * SemText to SemanticString  
  * SemanticString to SemText


### Usage

TODO Update 

<!-- SemText is available on Maven Central. To use it, put this in the dependencies section of your _pom.xml_: -->

Put this in the dependencies section of your _pom.xml_:

```
<dependency>
  <groupId>eu.trentorise.opendata.semtext</groupId>
  <artifactId>semtext-jackson</artifactId>
  <version>0.27.0-SNAPSHOT</version>            
</dependency>
```

In case updates are available, version numbers follows [semantic versioning](http://semver.org/) rules.


#### Using Jackson Module

You can register SemTextModule in your own Jackson ObjectMapper:
```
        ObjectMapper om = new ObjectMapper();
        om.registerModule(new GuavaModule());
        om.registerModule(new OdtCommonsModule());
        om.registerModule(new SemTextModule());

        String json = om.writeValueAsString(SemText.of("ciao", Locale.ITALIAN));
        SemText reconstructedSemText = om.readValue(json, SemText.class);
```

Notice we are also registered the necessary Guava and Odt Commons modules. To register everything in one command just write
```
        ObjectMapper om = new ObjectMapper();
        SemTextModule.registerAll(om);   

        String json = om.writeValueAsString(SemText.of("ciao", Locale.ITALIAN));
        SemText reconstructedSemText = om.readValue(json, SemText.class);
  
```