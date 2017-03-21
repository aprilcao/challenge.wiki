package jicao.model;

        import java.math.BigDecimal;

public class StockInvestment implements Investment{
    private final String symbol;
    private BigDecimal price;
    private final int amount;
    private volatile BigDecimal nav;


    public StockInvestment( String symbol, int amount,BigDecimal price) {
        this.symbol = symbol;
        this.amount = amount;
        setPrice(price);

    }

    public void setPrice(BigDecimal price){
        this.price = price;
        nav = price.multiply(new BigDecimal(amount));
    }
    @Override
    public BigDecimal getNav(){
        return nav;
    }

    @Override
    public String getSymbol() {
        return symbol;
    }

    @Override
    public void updateStockPrice(BigDecimal stockPrice) {

        setPrice(stockPrice);
    }

    @Override
    public Instrument getInstrument() {
        return Instrument.Stock;
    }

    @Override
    public int getAmount() {
        return amount;
    }

}
