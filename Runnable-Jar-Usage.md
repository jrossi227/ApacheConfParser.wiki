Usage: 

```sh
java -jar ApacheConfParser.jar [-c ConfFile] [-s ServerRoot] [-b ApacheBinary] [args...]
```

where args include:  

-h : help (This page)  
-a : View all currently included configuration files.  
-d *DirectiveName* : Search for a directive by name.   
-e *EnclosureName* : Search for an enclosure by name.  
-ed *EnclosureName* *DirectiveName* : Search for a directive inside an enclosure.  


Example searching for the "Listen" directive:  

Linux / Mac OSX  

```sh
java -jar ApacheConfParser.jar -c /usr/local/apache/conf/httpd.conf -s /usr/local/apache -b /usr/local/apache/bin/apachectl -d Listen
```

Windows  
```sh
java -jar ApacheConfParser.jar -c "C:\Program Files (x86)\Apache Software Foundation\Apache2.2\conf\httpd.conf" -s "C:\Program Files (x86)\Apache Software Foundation\Apache2.2" -b "C:\Program Files (x86)\Apache Software Foundation\Apache2.2\bin\httpd.exe" -d Listen 