package jicao.model;

import jicao.util.MarketDataMock;

import java.math.BigDecimal;

public class Stock implements Cloneable{
    private final String symbol;
    private final BigDecimal mu;
    private final BigDecimal sigma;
    private volatile BigDecimal price;

    public Stock(String symbol, double mu, double sigma) {
        this.symbol = symbol;
        this.mu = new BigDecimal(mu);
        this.sigma = new BigDecimal(sigma);
    }

    public String getSymbol() {
        return symbol;
    }

    public BigDecimal getMu() {
        return mu;
    }

    public BigDecimal getSigma() {
        return sigma;
    }

    public void setPrice(BigDecimal price){
        this.price = price;
    }

    public BigDecimal getPrice(){
        if(price == null){
            return MarketDataMock.getLatestPrice(symbol);
        }else {
            return price;
        }
    }

    public Stock clone(){
        return new Stock(symbol,mu.doubleValue(),sigma.doubleValue());
    }


}
