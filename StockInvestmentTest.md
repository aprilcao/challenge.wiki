package jicao.model;

import org.junit.Assert;
import org.junit.Test;

import java.math.BigDecimal;


public class StockInvestmentTest {

    @Test
    public void testGetNav() throws Exception {
        StockInvestment stockInvestment = new StockInvestment("IBM", 100, new BigDecimal("175"));
        Assert.assertEquals(new BigDecimal(17500),stockInvestment.getNav());
    }
}