<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
	http://www.springframework.org/schema/beans/spring-beans-4.0.xsd">

    <bean id="portfolioManager" class="jicao.PortfolioManager"  init-method="init">
        <constructor-arg index="0">
            <bean class = "jicao.util.PortfolioReader"/>
        </constructor-arg>
        <property name="listeners">
            <bean class = "jicao.Subscriber1" />
        </property>
    </bean>
</beans>