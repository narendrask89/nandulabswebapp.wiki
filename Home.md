Welcome to the nandulabswebapp wiki!
Problem:
Caused by: org.springframework.context.ApplicationContextException: Unable to start EmbeddedWebApplicationContext due to missing EmbeddedServletContainerFactory bean.
Solution:
Add annotation @SpringBootApplication 

Problem:
Whitelabel Error Page
This application has no explicit mapping for /error, so you are seeing this as a fallback.
Sat Dec 16 00:29:49 IST 2017
There was an unexpected error (type=Not Found, status=404).
No message available.

Solution:
Add Dependency
                "<dependency>
			<groupId>org.apache.tomcat.embed</groupId>
			<artifactId>tomcat-embed-jasper</artifactId>
		</dependency>"
