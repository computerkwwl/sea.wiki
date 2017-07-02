### Tomcat 7:
1. 删除含有ecj、el、jasper和jsp-api字样的jar；
2. 去除server.xml中`<Listener className="org.apache.catalina.core.JasperListener"/>`的配置语句；
3. 去除web.xml中jsp的servlet配置。

${CATALINA_HOME}/conf/web.xml中去除jsp的servlet配置如下：

    <servlet>
        <servlet-name>jsp</servlet-name>
        <servlet-class>org.apache.jasper.servlet.JspServlet</servlet-class>
        <init-param>
            <param-name>fork</param-name>
            <param-value>false</param-value>
        </init-param>
        <init-param>
            <param-name>xpoweredBy</param-name>
            <param-value>false</param-value>
        </init-param>
        <load-on-startup>3</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>jsp</servlet-name>
        <url-pattern>*.jsp</url-pattern>
        <url-pattern>*.jspx</url-pattern>
    </servlet-mapping>



### Tomcat 8:
1. 删除含有ecj、el、jasper和jsp-api字样的jar；
2. 去除web.xml中jsp的servlet配置。
