docker run -it \
    -p 8443:8443 \
    -v $(pwd)/target/reality-check-3.3.9.war:/usr/local/tomcat/webapps/ROOT.war \
    tomcat:8.5.16-jre8-alpine