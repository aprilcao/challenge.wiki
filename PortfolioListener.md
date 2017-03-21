package jicao;

import jicao.model.Investment;

import java.util.List;

public interface PortfolioListener {
    void update(List<Investment> investments);
}
