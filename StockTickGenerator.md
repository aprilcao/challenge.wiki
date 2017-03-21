package jicao.util;

import jicao.model.Stock;
import jicao.StockPriceListener;

import java.math.BigDecimal;
import java.math.RoundingMode;


public class StockTickGenerator {
    private Stock stock;
    private StockPriceListener listener;
    private final int TIME = 7257600;

    public StockTickGenerator(Stock stock){
        this.stock = stock;
        this.stock.setPrice(MarketDataMock.getLatestPrice(stock.getSymbol()));
    }

    private BigDecimal nextTick(double deltaT){

        double epsilon = StdRandom.gaussian();
        double increamment =stock.getMu().doubleValue()*(deltaT/TIME)+stock.getSigma().doubleValue()*epsilon* Math.sqrt(deltaT/TIME);
        BigDecimal newRatio = BigDecimal.valueOf(1+increamment);
        return newRatio.multiply(stock.getPrice()).setScale(3, RoundingMode.HALF_UP) ;
    }

    public void setStockPriceListener(StockPriceListener listener){
        this.listener = listener;
    }

    public void start(){
        new Thread(new Runnable(){
            @Override
            public void run() {
                while(true){
                    double deltaT = StdRandom.uniform(0.5,2);
                    listener.update(stock.getSymbol(),nextTick(deltaT));
                    try {
                        Thread.sleep((long)(deltaT * 1000));
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }

            }
        }).start();
    }
}
