package jicao.util;

import jicao.model.EuropeanCallInvestment;
import jicao.model.EuropeanPutInvestment;
import jicao.model.Investment;
import jicao.model.StockInvestment;

import java.io.*;
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;

public class PortfolioReader {

    public PortfolioReader(){}
    public  List<Investment> read(String filePath){
        String line;
        List<Investment> investments = new ArrayList<Investment>();
        try {
                InputStream fis = new FileInputStream(filePath);
                InputStreamReader isr = new InputStreamReader(fis);
                BufferedReader br = new BufferedReader(isr);

            while ((line = br.readLine()) != null) {
                String[] values  = line.split(",");
                if(values.length>=3) { // if there is empty lines.
                    investments.add(getInvestment(values));
                }
            }
        }catch (IOException e){
            e.printStackTrace();
        }
        return investments;
    }

    private  Investment getInvestment(String[] strInvestment){
        switch (strInvestment[0]){
            case "Stock": return new StockInvestment(strInvestment[1],Integer.valueOf(strInvestment[2]),MarketDataMock.getLatestPrice(strInvestment[1]));
            case "Put" :  return new EuropeanPutInvestment(strInvestment[1],Integer.valueOf(strInvestment[2]),new BigDecimal(strInvestment[3]),new BigDecimal(strInvestment[4]));
            case "Call" :  return new EuropeanCallInvestment(strInvestment[1],Integer.valueOf(strInvestment[2]),new BigDecimal(strInvestment[3]),new BigDecimal(strInvestment[4]));
            default: throw new IllegalArgumentException();
        }
    }

}
