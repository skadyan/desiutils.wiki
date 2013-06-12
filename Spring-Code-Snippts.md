### How to set the system properties from your configuration file 
`<bean id="sysProperties" class="org.springframework.beans.factory.config.MethodInvokingFactoryBean">
        <property name="targetObject" value="#{@systemProperties}"/>
        <property name="targetMethod" value="putAll"/>
        <property name="arguments">
            <util:properties>
                <prop key="someKey">${key.value}</prop>
            </util:properties>
        </property>
</bean>
`
### JAXB Properties
com.sun.xml.internal.ws.transport.http.client.HttpTransportPipe.dump=true