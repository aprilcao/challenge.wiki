package jicao.util;

public class BlackScholes {

    // Black-Scholes formula
    public static double callPrice(double stockPrice, double strikePrice, double interestRate, double sigma, double time) {
        double d1 = getD1(stockPrice, strikePrice, interestRate, sigma, time);
        double d2 = getD2(sigma, time, d1);
        return stockPrice * Gaussian.cdf(d1) - strikePrice * Math.exp(-interestRate*time) * Gaussian.cdf(d2);
    }

    private static double getD2(double sigma, double time, double d1) {
        return d1 - sigma * Math.sqrt(time);
    }

    private static double getD1(double stockPrice, double strikePrice, double interestRate, double sigma, double time) {
        return (Math.log(stockPrice/strikePrice) + (interestRate + sigma * sigma/2) * time) / (sigma * Math.sqrt(time));
    }

    public static double putPrice(double stockPrice, double strikePrice, double interestRate, double sigma, double time) {
        double d1 = getD1(stockPrice, strikePrice, interestRate, sigma, time);
        double d2 = getD2(sigma, time, d1);
        return strikePrice * Math.exp(-interestRate*time) * Gaussian.cdf(-d2) - stockPrice * Gaussian.cdf(-d1);

    }

}