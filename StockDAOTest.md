package jicao.dao;

import jicao.model.Stock;
import org.junit.Assert;
import org.junit.Test;

import java.util.Map;


public class StockDAOTest {

    @Test
    public void testGetMap() throws Exception {
        StockDAO.getInstance().load();
        Map<String, Stock> map = StockDAO.getInstance().getMap();
        Assert.assertEquals(3,map.size());
        Assert.assertEquals("IBM",map.get("IBM").getSymbol());
        Assert.assertEquals("APPL",map.get("APPL").getSymbol());
        Assert.assertEquals("MSFT",map.get("MSFT").getSymbol());
    }


}