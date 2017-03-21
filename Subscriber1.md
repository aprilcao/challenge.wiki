package jicao;

import jicao.model.Investment;
import org.springframework.context.support.ClassPathXmlApplicationContext;

import java.math.BigDecimal;
import java.util.List;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Subscriber1 implements PortfolioListener {

    //Single threaded. It is simplified to do the demo only, it needs more dedicate settings for production delivery.
    ExecutorService executorService = Executors.newFixedThreadPool(1);

    @Override
    public void update(final List<Investment> investments){

        executorService.submit(new Runnable() {
            @Override
            public void run() {
                double totalNav = 0d;
                for(Investment investment:investments){
                    totalNav += investment.getNav().doubleValue();
                    //System.out.println(investment.getSymbol()+" "+investment.getInstrument()+" "+ investment.getNav().setScale(2, BigDecimal.ROUND_HALF_DOWN));
                }
                System.out.println("Total NAV: " + new BigDecimal(totalNav).setScale(2, BigDecimal.ROUND_HALF_DOWN));
                System.out.println();
            }
        });
    }

    public static void main(String args[]){
        new ClassPathXmlApplicationContext("subscriber1.xml");
    }
}
