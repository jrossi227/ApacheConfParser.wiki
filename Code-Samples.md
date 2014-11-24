####Search for all "Listen" directives

```java
/* Code to search for the Directive "Listen" and print the results */

String rootConfFile = "/usr/local/apache2/conf/httpd.conf";
String serverRoot = "/usr/local/apache2";
String binFile = "/usr/local/apache2/bin/apachectl";

StaticModuleParser staticParser = new StaticModuleParser(new File(binFile));
SharedModuleParser sharedParser = new SharedModuleParser(new File(binFile));

DirectiveParser parser = new DirectiveParser(rootConfFile, serverRoot, staticParser.getStaticModules(), sharedParser.getSharedModules());

String directiveName = "Listen";
Directive directives[] = parser.getDirective(directiveName, true);
for(int i=0; i<directives.length; i++) {
   System.out.println(directives[i].toString());
}
```

####Search for all VirtualHost Enclosures

```java

String rootConfFile = "/usr/local/apache2/conf/httpd.conf";
String serverRoot = "/usr/local/apache2";
String binFile = "/usr/local/apache2/bin/apachectl";

StaticModuleParser staticParser = new StaticModuleParser(new File(binFile));
SharedModuleParser sharedParser = new SharedModuleParser(new File(binFile));

EnclosureParser parser = new EnclosureParser(rootConfFile, serverRoot, staticParser.getStaticModules(), sharedParser.getSharedModules());

String enclosureName = "VirtualHost";
Enclosure enclosures[] = parser.getEnclosure(enclosureName, true);
for(int i=0; i<enclosures.length; i++) {
    System.out.println(enclosures[i].toString());
}
```

####Search for all ServerName directives inside of VirtualHost enclosures

```java

String rootConfFile = "/usr/local/apache2/conf/httpd.conf";
String serverRoot = "/usr/local/apache2";
String binFile = "/usr/local/apache2/bin/apachectl";

StaticModuleParser staticParser = new StaticModuleParser(new File(binFile));
SharedModuleParser sharedParser = new SharedModuleParser(new File(binFile));

EnclosureParser parser = new EnclosureParser(rootConfFile, serverRoot, staticParser.getStaticModules(), sharedParser.getSharedModules());

String enclosureName = "VirtualHost";
String directiveName = "ServerName";
Enclosure enclosures[] = parser.getEnclosure(enclosureName,true);
for(int i=0; i<enclosures.length; i++) {
    Directive directives[] = enclosures[i].getDirectives();
    for(int j=0; j<directives.length; j++){           
        if(directives[j].getType().toLowerCase().equals(directiveName.toLowerCase())) {
            System.out.println(enclosures[i].toString());
        }
    }
}

```

####Grab the active file list

```java

String rootConfFile = "/usr/local/apache2/conf/httpd.conf";
String serverRoot = "/usr/local/apache2";
String binFile = "/usr/local/apache2/bin/apachectl";

StaticModuleParser staticParser = new StaticModuleParser(new File(binFile));
SharedModuleParser sharedParser = new SharedModuleParser(new File(binFile));
    
Parser parser = new Parser(rootConfFile, serverRoot, staticParser.getStaticModules(), sharedParser.getSharedModules());
    
String files[] = parser.getActiveConfFileList();
for(int i=0; i<files.length; i++) {
    System.out.println(files[i]);
}
