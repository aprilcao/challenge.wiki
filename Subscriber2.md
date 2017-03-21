package jicao;

import jicao.model.Investment;
import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

import java.math.BigDecimal;

/**
 * This is only to get the latest price, no need to subscribe.
 */
public class Subscriber2 {


    public static void main(String args[]){

        ApplicationContext context = new ClassPathXmlApplicationContext("subscriber2.xml");
        PortfolioManager portfolioManager = (PortfolioManager) context.getBean("portfolioManager");

        System.out.println("Symbol\t Amount \t Instrument \t NAV");
        double totalNav = 0d;
        for(Investment investment:portfolioManager.getLatestInvestment()){

            totalNav += investment.getNav().doubleValue();
            System.out.printf("%-4s\t",investment.getSymbol());
            System.out.printf("%10d\t",investment.getAmount());
            System.out.printf("%-8s\t",investment.getInstrument());
            System.out.printf("%.2f\t",investment.getNav().doubleValue());
            System.out.println();
        }

        System.out.println("Total NAV: " + new BigDecimal(totalNav).setScale(2, BigDecimal.ROUND_HALF_DOWN));
        System.exit(0);

    }
}
