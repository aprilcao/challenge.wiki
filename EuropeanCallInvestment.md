package jicao.model;

import jicao.dao.StockDAO;
import jicao.util.BlackScholes;
import jicao.util.MarketDataMock;

import java.math.BigDecimal;

public class EuropeanCallInvestment extends EuropeanStockOptionInvestment {

    public EuropeanCallInvestment(String symbol, int amount, BigDecimal strickPrice, BigDecimal timeToExpire) {
        super(symbol, amount, strickPrice,timeToExpire);
    }

    @Override
    public BigDecimal getNav(){
        BigDecimal sigma = StockDAO.getInstance().getStock(getSymbol()).getSigma();
        double navDouble = BlackScholes.callPrice(strikePrice.doubleValue(),stockPrice.doubleValue(),
                MarketDataMock.RISK_FREE_INTEREST_RATE,sigma.doubleValue(),timeToExpire.doubleValue());
        return new BigDecimal(navDouble*amount);
    }

    @Override
    public Instrument getInstrument() {
        return Instrument.Call;
    }
}
