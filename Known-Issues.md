# Known issues

## Deployment

### Glassfish
- Version 4.1.0 should be compatible
- Version 4.1.1 has errors in the implementation which causes errors during web service calls such as "javax.servlet.ServletException: org.glassfish.jersey.server.ContainerException: java.lang.NoClassDefFoundError: javax/xml/parsers/ParserConfigurationException". Follow http://stackoverflow.com/a/35925641/7030619 to solve (for reference: https://bugs.eclipse.org/bugs/show_bug.cgi?id=463169)