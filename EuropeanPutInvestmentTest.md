package jicao.model;

import jicao.dao.StockDAO;
import org.junit.Assert;
import org.junit.Test;

import java.math.BigDecimal;


public class EuropeanPutInvestmentTest {

    @Test
    public void testGetNav() throws Exception {
        StockDAO.getInstance().load();
        EuropeanPutInvestment putInvestment = new EuropeanPutInvestment("IBM", 100, new BigDecimal(175), new BigDecimal("0.5"));

        Assert.assertEquals(new BigDecimal("941.02"),putInvestment.getNav().setScale(2, BigDecimal.ROUND_HALF_DOWN));
    }
}