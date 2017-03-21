package jicao;

import java.math.BigDecimal;


public interface StockPriceListener {
    void update(String symbol, BigDecimal price);
}
