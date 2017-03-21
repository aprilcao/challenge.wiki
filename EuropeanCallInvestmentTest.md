package jicao.model;

import jicao.dao.StockDAO;
import org.junit.Assert;
import org.junit.Test;

import java.math.BigDecimal;


public class EuropeanCallInvestmentTest {

    @Test
    public void testGetNav() throws Exception {
        StockDAO.getInstance().load();
        EuropeanCallInvestment callInvestment = new EuropeanCallInvestment("IBM", 100, new BigDecimal(175), new BigDecimal("0.5"));
        Assert.assertEquals(new BigDecimal("1028.30"),callInvestment.getNav().setScale(2, BigDecimal.ROUND_HALF_DOWN));
    }

}