package jicao.dao;

import jicao.model.Stock;
import org.h2.jdbcx.JdbcDataSource;

import java.nio.file.Paths;
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.HashMap;
import java.util.Map;

public class StockDAO {
    private final static StockDAO instance = new StockDAO();
    private StockDAO(){}

    private Map<String, Stock> map = new HashMap<String,Stock>();
    private final String QUERY = "select SYMBOL, MU, SIGMA from STOCK";

    public void load()throws SQLException {
        JdbcDataSource ds = new JdbcDataSource();
        ds.setURL("jdbc:h2:file:"+Paths.get("").toAbsolutePath().toString()+"\\portfolio");

        Connection con = ds.getConnection();

        Statement stmt = null;
        try {
            stmt = con.createStatement();
            ResultSet rs = stmt.executeQuery(QUERY);
            while (rs.next()) {
                String symbol = rs.getString("SYMBOL");
                double mu = rs.getDouble("MU");
                double sigma = rs.getDouble("SIGMA");
                Stock stock = new Stock(symbol,mu,sigma);
                map.put(symbol,stock);
            }
        } catch (SQLException e ) {
            e.printStackTrace();
        } finally {
            if (stmt != null) { stmt.close(); }
        }
    }

    public static StockDAO getInstance(){
        return instance;
    }

    public Map<String, Stock> getMap() {
        return map;
    }

    public Stock getStock(String symbol){
        return map.get(symbol);
    }
}
