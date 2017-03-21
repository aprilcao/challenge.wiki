package jicao.model;

import java.math.BigDecimal;

public interface Investment {

    String getSymbol();
    BigDecimal getNav();
    void updateStockPrice(BigDecimal stockPrice);
    Instrument getInstrument();
    int getAmount();
}
