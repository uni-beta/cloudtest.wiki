1. Download cloudtest release from:https://sourceforge.net/projects/cloudtest/ or https://github.com/uni-beta/cloudtest/tree/master/build/
2. Download dependent third party libraries
a)	vRules4j
b)	Bsh
c)	XStream
3. Set cloudtest core jar to classpath, if using container, you can copy all of them to 'WEB-INF/lib/' directly would be fine.
4. Copy cloudtest root folder to you local, e.g 'd:\cloud_test\cloudtest\'
5. Configure CLOUDTEST_HOME environment variable as 'd:\cloud_test'. You can also set the home path via -Dcloudtest.home = "d:\cloud_test" in runtime.
  <servlet>
        <servlet-name>CloudTestServlet</servlet-name>
        <servlet-class>com.unibeta.cloudtest.servlet.CloudTestServlet</servlet-class>
        <init-param>
            <param-name>CLOUDTEST_HOME$PathProvider</param-name>
            <param-value>com.unibeta.cloudtest.config.impl.CLOUDTEST_HOME$PathProviderImpl</param-value>
        </init-param>
        <init-param>
            <param-name>ROOT_FOLDER_NAME</param-name>
            <param-value>cloudtest</param-value>
        </init-param>
        <load-on-startup>2</load-on-startup>
    </servlet>
    <servlet>
        <servlet-name>vRules4jServlet</servlet-name>
        <servlet-class>com.unibeta.vrules.servlets.VRules4jServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
6. Configure servlet in web.xml as below, it will help deploy cloudtest webservice automatically.
7. Enable web service engine in your container, for example CXF or axis2. Make sure the web service engine is available after startup the container.
8. Start the web contain with web service engine enabled, 
9. Input http://localhost:8080/website/services in URL, if you get below web service deployed.
10. Conglutination! Enjoy your cloud test journey, where make your testing much more easy/efficient and enjoyable. 
