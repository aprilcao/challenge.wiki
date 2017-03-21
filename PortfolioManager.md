package jicao;

import jicao.dao.StockDAO;
import jicao.model.Investment;
import jicao.model.Stock;
import jicao.util.PortfolioReader;
import jicao.util.StockTickGenerator;

import java.math.BigDecimal;
import java.sql.SQLException;
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

public class PortfolioManager implements StockPriceListener{
    private List<PortfolioListener> listeners ;
    private PortfolioReader portfolioReader;

    private List<Investment> portfolio;
    private Map<String,Stock> map = new ConcurrentHashMap<String,Stock>();


    public PortfolioManager(PortfolioReader portfolioReader) {
        this.portfolioReader = portfolioReader;
    }

    public void init(){
        portfolio = portfolioReader.read("portfolio.csv");
        StockDAO stockDAO = StockDAO.getInstance();
        try {
            stockDAO.load();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        map.putAll(stockDAO.getMap());

        Set<String> symbols = new HashSet<String>();
        for( Investment investment : portfolio){
            symbols.add(investment.getSymbol());
        }
        for( String symbol : symbols){
            Stock stock = map.get(symbol);
            if(stock != null){
                StockTickGenerator generator = new StockTickGenerator(stock.clone());
                generator.setStockPriceListener(this);
                generator.start();
            }
        }
    }

    public void setListeners(List<PortfolioListener> listeners) {
        this.listeners = listeners;
    }

    public void update(String symbol, BigDecimal price){
        //System.out.println("price update: "+symbol+" " + price) ;
        if(!map.containsKey(symbol)){
            System.out.println("Unrecongized symbol" + symbol);
            return;
        }
        map.get(symbol).setPrice(price);

        for(Investment investment:portfolio){
            if(investment.getSymbol().equals(symbol)) {
                investment.updateStockPrice(price);
            }
        }
        if(listeners!=null) {
            for (PortfolioListener listener : listeners) {
                listener.update(portfolio);
            }
        }
    }
    public List<Investment> getLatestInvestment(){
        return portfolio;
    }

}
