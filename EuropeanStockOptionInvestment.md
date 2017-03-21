package jicao.model;

import jicao.util.MarketDataMock;

import java.math.BigDecimal;

public abstract class EuropeanStockOptionInvestment implements Investment {
    
    protected final String symbol;
    protected BigDecimal stockPrice;
    protected final BigDecimal strikePrice;
    protected BigDecimal timeToExpire;

    protected final int amount;
    //private final StockPricer pricer = StockPricer.getInstance();
    protected volatile BigDecimal nav;

    public EuropeanStockOptionInvestment(String symbol, int amount, BigDecimal strikePrice, BigDecimal timeToExpire) {
        this.symbol = symbol;
        this.strikePrice = strikePrice;
        this.amount = amount;
        this.timeToExpire = timeToExpire;
        this.stockPrice = MarketDataMock.getLatestPrice(symbol);
    }

    @Override
    public String getSymbol() {
        return symbol;
    }

    public BigDecimal getTimeToExpire() {
        return timeToExpire;
    }

    @Override
    public void updateStockPrice(BigDecimal stockPrice) {
        this.stockPrice = stockPrice;
    }

    public BigDecimal getStrikePrice() {
        return strikePrice;
    }

    @Override
    public int getAmount() {
        return amount;
    }
}
