
package jicao.util;

import java.math.BigDecimal;
import java.util.HashMap;
import java.util.Map;

public class MarketDataMock {
    public static double RISK_FREE_INTEREST_RATE = 0.01;
    private static Map<String,BigDecimal> INITIAL_STOCK_PRICE_MAP ;
    static {
        INITIAL_STOCK_PRICE_MAP = new HashMap<String , BigDecimal>();
        INITIAL_STOCK_PRICE_MAP.put("APPL",new BigDecimal(140));
        INITIAL_STOCK_PRICE_MAP.put("IBM",new BigDecimal(175));
        INITIAL_STOCK_PRICE_MAP.put("MSFT",new BigDecimal(65));
    }
    public static BigDecimal getLatestPrice(String symbol){
        return INITIAL_STOCK_PRICE_MAP.get(symbol);
    }
}
